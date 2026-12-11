## 1. Objective

Today Categra tells a seller **what** their Buy Box state is (WINNING / AT_RISK / NOT_WINNING / INELIGIBLE / UNAVAILABLE) and raises `BUY_BOX_NOT_WINNING`, `BUY_BOX_AT_RISK`, `BUY_BOX_INELIGIBLE` tickets. It does not tell them **what it costs**. This plan adds Buy Box impact:

1. **How often** a listing lost the Buy Box (loss count, time lost) per variant × marketplace, over 7 / 30 / 90 days and longer.
2. **How much revenue it cost**: estimated lost units and lost revenue, both **historical** (closed episodes, daily totals) and **live** (open tickets: "losing ~$X/day, $Y since it was lost").
3. **Revenue at risk** for AT_RISK listings: what is exposed if the Buy Box flips.

These numbers show up on the product overview, Action Center tickets, Command Center (Business Pulse plus a "top losers" list) and Catalog activity episodes.

> Amazon has no "lost Buy Box revenue" figure. Every money number here is an **estimate**, labelled as one in the UI, built from Categra's status history, Categra's orders and Amazon's Sales & Traffic data.
>
> Lost revenue is presented as a **missed opportunity**: sales the listing would likely have made while holding the Buy Box. There is no margin or profit calculation.

---

## 2. High-level flow

```
                    ┌────────────────────────────── realtime ──────────────────────────────┐
ANY_OFFER_CHANGED / PRICING_HEALTH / scheduled poll
        └─► buy-box-refresh → evaluator → tbl_product_buy_box_history (status changes)
                                                      │
tbl_orders + tbl_order_items (Orders sync) ───────────┤
                                                      ▼
                                   BuyBoxImpactService.live()   ──► ticket extras (est. lost so far, $/day)
                                                      │                 └─► AC card chip / dialog, overview panel
                    └──────────────────────────────────────────────────────────────────────┘

                    ┌───────────────────────────── daily (T+1..T+3) ────────────────────────┐
AMAZON_SALES_TRAFFIC queue (shared ingest, per seller_partner_id × marketplace, nightly)
   1. request GET_SALES_AND_TRAFFIC_REPORT for D-1..D-3 (one report per day, once per seller)
   2. parse salesAndTrafficByAsin → fan out to every Categra channel on that seller
        whose listing matches → tbl_amazon_sales_traffic_daily (matched rows only)
   3. emit "day ingested" to registered consumers
BUY_BOX_IMPACT queue (consumer)
   4. rebuild tbl_buy_box_impact_daily for those channels × days
        (Amazon-confirmed figures win over the realtime estimate once present)
                    └──────────────────────────────────────────────────────────────────────┘
                                                      ▼
                     Command Center pulse tile + top-losers list, overview 30/90d figures,
                     Catalog activity episode totals
```

There are two layers on purpose:

- **Realtime layer** (Categra data only): available right away and on every account, but it can miss losses shorter than the gap between observations.
- **Daily layer** (Amazon Sales & Traffic): Amazon's own Buy Box share per ASIN per day, so it catches short losses too. It arrives 1 to 3 days late. When it exists it replaces the realtime estimate for that day.

---

## 3. Sources

### 3.1 Already in Categra (no new Amazon calls)

| Source | What we use | Notes |
|---|---|---|
| `tbl_product_buy_box_history` | Status step series per (account, product, variant, channel, amazon_marketplace): `status`, `our_landed_price`, `featured_landed_price`, `observed_at` | Written in `buy-box-store.service.ts` on evaluation. **Purged after 90 days** (`HISTORY_RETENTION_DAYS: 90`, `buy-box-schedule.service.ts`). `buy-box-history.ts` already has `timeByStatus`, `winRatePercent`, `windowWinRate`. |
| `tbl_orders` / `tbl_order_items` | `purchase_date`, `order_status`, `channel_id`, `amazon_channel_marketplace_id` / `item_sku`, `amazon_asin`, `quantity_ordered`, `unit_price_amount` | Source of the normal sales rate while winning, and of units sold while lost. |
| `tbl_issue_tickets` / items / events | Open BB tickets, `opened_at`, episodes | Where live figures are attached and shown. |
| `tbl_catalog_events` | Buy Box episodes (opened / resolved) | Closed episodes get a final lost-revenue figure. |

### 3.2 New Amazon sources

| Source | Fields | Use | Constraints |
|---|---|---|---|
| **Reports API: `GET_SALES_AND_TRAFFIC_REPORT`** (preferred: the createReport / getReportDocument pipeline already exists in `amazon.service.ts`) | Read now: `childAsin`, `sku` (matching only), `salesByAsin.unitsOrdered`, `orderedProductSales`, `trafficByAsin.pageViews`, `buyBoxPercentage`. The report also has sessions, conversion, B2B and parent/date breakdowns. These aren't stored now (§6.9) | Daily Buy Box share and units per child ASIN | `salesAndTrafficByAsin` is **aggregated over the whole requested range**, so request **one day per report** (`dataStartTime = dataEndTime` day, `reportOptions: { dateGranularity: 'DAY', asinGranularity: 'CHILD' }`), once per **seller partner id × marketplace**, shared by every Categra account/channel on that seller (§6.2). Data lands ~T+1 to T+3 and can change for a few days. About 2 years of history are available. |

**Access:** confirmed working for Categra's app (2026-12-09). The plan assumes the report is always available for every Amazon channel. There is no access flag and no "traffic unavailable" path. A failed report is retried like any other transient failure (§5.3).

### 3.3 What no source gives

- Which seller won each page view, or competitors' sales.
- Hourly Buy Box share (Sales & Traffic is daily at best).
- An Amazon-calculated "lost sales" number.

---

## 4. Metric definitions

All metrics are keyed by **(account, channel, amazon_marketplace, product, variant)**, the same key as `tbl_product_buy_box_history`. Totals roll up to product, channel, marketplace and account. **Money is never summed across currencies** (§8.3).

### 4.1 Loss events (count)

- **Loss event**: a change in the history series from a *won* status (`WINNING`, `AT_RISK`) to `NOT_WINNING`.
- **Ineligible event** (counted separately): a change from a won status to `INELIGIBLE`.
- Changes to or from `UNAVAILABLE` / `UNKNOWN` are not losses: no offer, so no Buy Box to lose. A `WON → UNAVAILABLE → NOT_WINNING` path counts as **one** loss when `NOT_WINNING` starts, because the last *known* state before it was won (follow the existing `last_known_status` idea).
- Repeated `NOT_WINNING` points without a won point in between are one event.
- **Time lost** = `timeByStatus(...).get(NOT_WINNING)`. **Time ineligible** likewise.

### 4.2 Normal sales rate (velocity while winning)

```
won_hours_28d       = hours in WINNING ∪ AT_RISK over the last 28 days (from history)
won_units_28d       = Σ quantity_ordered of order items whose purchase_date falls in a won interval
won_velocity        = won_units_28d / won_hours_28d                        (units per hour)
avg_selling_price   = Σ(unit_price × qty) / Σ qty over the same won items (fallback: our_landed_price)
```

- Order-item matching: `item_sku` = the variant's marketplace SKU, plus the `channel_id` / `amazon_channel_marketplace_id` of the order. Exclude `Canceled` orders. Include `Pending`, because those are real demand.
- **Minimum sample** (`IMPACT.MIN_WON_UNITS = 5` and `IMPACT.MIN_WON_HOURS = 72`): below either, the rate is `null` and the UI says "Not enough sales history".
- When 28 days of won time aren't available, use whatever won time exists inside the 90-day history, as long as it meets the minimum.

### 4.3 Estimated lost units / revenue, realtime layer

For an interval `[a, b)` spent in `NOT_WINNING` (or `INELIGIBLE`):

```
expected_units  = won_velocity × hours(a, b)
actual_units    = Σ qty of matching order items with purchase_date in [a, b)
lost_units      = max(0, expected_units − actual_units)
lost_revenue    = lost_units × avg_selling_price
```

- `actual_units` is subtracted because sellers still sell through "Other sellers on Amazon" while not featured.
- **Live run rate** for an open episode: `daily_loss_rate = won_velocity × 24 × avg_selling_price`.
- **Since lost**: the formula above over `[status_since, now)`.

### 4.4 Estimated lost units / revenue, daily layer (Amazon-confirmed)

From one `tbl_amazon_sales_traffic_daily` row (`bb` = `buyBoxPercentage / 100`):

```
if page_views = 0:
    lost_units = 0                                -- nobody looked, so nothing was lost
elif bb ≥ IMPACT.MIN_BB_SHARE (0.10) and units > 0:
    lost_units = units × (1 − bb) / bb            -- assumes the same conversion on featured page views
elif won_velocity available:
    lost_units = max(0, won_velocity × 24 × (1 − bb) − units)   -- fall back to the velocity model, scaled by share lost
else:
    lost_units = null
asp           = orderedProductSales / units  (fallback: avg_selling_price from §4.2)
lost_revenue  = lost_units × asp
```

- `bb = 1` gives `lost_units = 0`.
- `units = 0` with `bb < 1` and page views > 0 uses the velocity fallback.
- **Why `page_views` is stored:** it doesn't appear in the main formula (it cancels out: `pageViews × (1 − bb) × units / (pageViews × bb)`), but it's needed to tell "no traffic" (no loss) apart from "lost the Buy Box all day".
- Cap: `lost_units ≤ IMPACT.MAX_LOSS_MULTIPLIER (5) × max(units, won_velocity × 24)` so a tiny `bb` can't produce absurd numbers.
- Sales & Traffic is per **seller × ASIN**. Channels with different seller ids get separate reports and separate figures. Channels (in any Categra account) that share one seller id share one offer, so each gets a copy of the same row.

### 4.5 Which number wins for a day

Per key per day:
1. A row from the daily layer (§4.4) with non-null `lost_units` → `method = 'TRAFFIC'`.
2. Otherwise the realtime layer (§4.3), summed over that day's lost intervals → `method = 'VELOCITY'`.
3. Otherwise `method = 'INSUFFICIENT'` and money columns are null. Counts and time are still filled.

Loss **counts** and **time lost** always come from the history series. Sales & Traffic doesn't give events.

### 4.6 Revenue at risk (AT_RISK)

`at_risk_daily_revenue = won_velocity × 24 × avg_selling_price` for listings currently in `AT_RISK`. This is shown as "at risk", never added into "lost".

---

## 5. Data model (`db-migrations/` + `api/src/entities/`)

Create migrations with `npm run migrate:create -- --name <description>`. Never hand-name them.

### 5.1 `tbl_amazon_sales_traffic_daily`: Sales & Traffic per Categra listing per day

The name is neutral (not buy-box specific) because the scheduled traffic / conversion task will add its own columns to this table (§6.9). It holds **only matched listings** and **only the columns Buy Box impact needs today**.

| Column | Type | Notes |
|---|---|---|
| `id` | bigserial PK | |
| `account_id` | bigint FK | Fan-out target (§6.3) |
| `channel_id` | int FK | |
| `amazon_marketplace_id` | int FK | |
| `product_id` | int FK | Matched listing. Rows without a match are not stored. |
| `variant_id` | int FK, nullable | Null for simple products |
| `date` | date | Marketplace-local date of the report |
| `buy_box_percentage` | numeric(5,2), nullable | §4.4 `bb` |
| `page_views` | int | §4.4 "no traffic" check |
| `units_ordered` | int | §4.4 units |
| `ordered_product_sales` | numeric(14,2) | §4.4 ASP |
| `currency_code` | char(3) | |
| `fetched_at` | timestamptz | |

- Unique `(channel_id, amazon_marketplace_id, product_id, variant_id, date)` with `NULLS NOT DISTINCT` (same as §5.2). The upsert overwrites, because Amazon revises recent days.
- Index `(account_id, date)`.
- Not stored: `sessions`, `unitSessionPercentage`, B2B fields, `parentAsin`, `childAsin`, `sku`, `salesAndTrafficByDate`. Nothing reads them today.
- Retention: `CONSTANTS.AMAZON_SALES_TRAFFIC.RETENTION_DAYS = 400`, owned by the ingest, not by Buy Box impact.

### 5.2 `tbl_buy_box_impact_daily`: the rollup the UI reads

| Column | Type | Notes |
|---|---|---|
| `id` | bigserial PK | |
| `account_id`, `channel_id`, `amazon_marketplace_id`, `product_id`, `variant_id` | | Same key as BB history. `variant_id` is nullable for simple products. |
| `date` | date | Marketplace-local |
| `loss_events` | int | §4.1 |
| `ineligible_events` | int | |
| `minutes_won` / `minutes_lost` / `minutes_ineligible` | int | |
| `expected_units` | numeric(12,2), nullable | |
| `actual_units` | int | |
| `lost_units` | numeric(12,2), nullable | |
| `lost_revenue` | numeric(14,2), nullable | |
| `currency_code` | char(3) | |
| `method` | varchar(16) | `TRAFFIC` / `VELOCITY` / `INSUFFICIENT` (`GlobalEnums.BUY_BOX_IMPACT_METHODS`) |
| `computed_at` | timestamptz | |

- Unique `(channel_id, amazon_marketplace_id, product_id, variant_id, date)` with `NULLS NOT DISTINCT` (or a coalesced unique index, matching how other variant-nullable tables do it).
- Index `(account_id, date)`.
- Retention: `IMPACT.ROLLUP_RETENTION_DAYS = 730`. This is what makes "lost N times this year" possible after BB history is purged at 90 days.

### 5.3 `tbl_amazon_sales_traffic_runs`: report bookkeeping (per seller, not per channel)

| Column | Notes |
|---|---|
| `seller_partner_id`, `amazon_marketplace_id`, `date` | Unique. One report per seller × marketplace × day, whatever the number of Categra accounts on that seller. |
| `report_id`, `status` (`REQUESTED` / `DONE` / `FAILED`), `attempts`, `last_error`, `requested_at`, `finished_at` | |

This lets the nightly job re-request only missing or failed days. After `AMAZON_SALES_TRAFFIC.MAX_ATTEMPTS` (5) failures a day is left to the velocity estimate and logged.

### 5.4 Ticket extras (no schema change)

`tbl_issue_tickets.extras` / item extras for BB types gain:

```json
{
	"impact": {
		"currency": "USD",
		"dailyLossRate": 142.5,
		"lostSinceOpened": 318.2,
		"lostUnitsSinceOpened": 11.4,
		"atRiskDailyRevenue": null,
		"method": "VELOCITY",
		"computedAt": "2026-12-09T10:00:00Z"
	}
}
```

---

## 6. Backend (`api/`)

### 6.1 New module: `modules/app/catalog/products/listings/buy-box/impact/`

| File | Responsibility |
|---|---|
| `buy-box-impact.module.ts` | Wires the services, the queue and the controller. Imported by `buy-box-status.module.ts`. |
| `buy-box-impact.calc.ts` | Pure functions: `lossEvents(points)`, `wonIntervals(points, start, end)`, `wonVelocity(points, orderItems, now)`, `lostInInterval(...)`, `trafficLostUnits(row, velocity)`, `pickDailyMethod(...)`. Extends `buy-box-history.ts` style. No DB access. |
| `buy-box-impact.sql.ts` | Raw SQL: history points per key set, order items per key set and window (joined to `tbl_orders` for channel / marketplace / status), traffic rows per key set. |
| `buy-box-impact.service.ts` | `live(keys)` → realtime figures for open tickets and the overview. `rebuildDaily(channelId, marketplaceId, dates)` → upserts `tbl_buy_box_impact_daily`. |
| `buy-box-impact-queue.service.ts` + processor | Queue `BUY_BOX_IMPACT` (job types in §6.2). Registers itself as a Sales & Traffic consumer (§6.3). |
| `buy-box-impact-read.service.ts` | Reads for the endpoints in §6.5. |
| `buy-box-impact.controller.ts` | Routes, registered in `routes.ts` under the existing buy-box route. |

Every function gets one-line JSDoc with `@param {type}` / `@returns {type}`, per `api/` lint rules.

### 6.1.1 New shared module: `modules/app/platforms/amazon/sales-traffic/`

The report ingest lives outside Buy Box, next to the other Amazon platform code. Buy Box impact is its first consumer, and the scheduled traffic / conversion task will be the second.

| File | Responsibility |
|---|---|
| `amazon-sales-traffic.module.ts` | Exports the ingest service and the consumer registry. |
| `amazon-sales-traffic.service.ts` | `request(sellerPartnerId, marketplaceId, date)`, `fetch(reportId)`. Downloads and parses the report, fans out (§6.3), upserts `tbl_amazon_sales_traffic_daily`, maintains `tbl_amazon_sales_traffic_runs`. |
| `amazon-sales-traffic.parser.ts` | Pure: report JSON → `SalesTrafficAsinRow[]` with only the fields in §5.1. One field map, so adding a field later is a one-line change plus a column. |
| `amazon-sales-traffic.sql.ts` | Seller → channels → listings lookup for the fan-out. Bulk upsert. |
| `amazon-sales-traffic-queue.service.ts` + processor | Queue `AMAZON_SALES_TRAFFIC`. |
| `amazon-sales-traffic.consumers.ts` | Registry: `register(name, handler)`. After a seller × marketplace × day is stored, every handler gets `{ sellerPartnerId, amazonMarketplaceId, date, channelIds }`. |

### 6.2 Queues (BullMQ)

**Work key for the ingest = `(seller_partner_id, amazon_marketplace_id)`**, the same key `buy-box-refresh` already uses. The seller id comes from `tbl_amazon_channels.seller_partner_id`. The access token is taken from any active channel on that seller, as `buy-box-refresh` does.

**`AMAZON_SALES_TRAFFIC`** (`CONSTANTS.QUEUES.AMAZON_SALES_TRAFFIC`, shared ingest):

| Job | Trigger | Work |
|---|---|---|
| `REQUEST` | Nightly cron over **distinct** seller × marketplace pairs that have at least one active Amazon channel (staggered, `AMAZON_SALES_TRAFFIC.NIGHTLY_HOUR_UTC`) | For each date in `D-1..D-3` without a `DONE` run (and under `MAX_ATTEMPTS`), `createReport` one day per report. Store `report_id` on the run. |
| `FETCH` | `REPORT_PROCESSING_FINISHED` notification for that report id (existing report event handling), with a polling fallback after 30 min | `getReportDocument`, parse, fan out (§6.3), upsert, mark run `DONE`, call registered consumers. |
| `BACKFILL` | A channel × marketplace is connected / enabled (even if its seller is already ingested for another account) | Re-request the last `AMAZON_SALES_TRAFFIC.BACKFILL_DAYS = 60` days for that seller × marketplace (throttled, one report at a time per seller). Re-fetched days fan out to **all** channels on the seller, so the new channel gets history. Upserts make this safe for channels that already had rows. |

**`BUY_BOX_IMPACT`** (`CONSTANTS.QUEUES.BUY_BOX_IMPACT`, alongside `BUY_BOX_REFRESH`):

| Job | Trigger | Work |
|---|---|---|
| `ROLLUP` | Sales & Traffic consumer callback (per channel × date); also nightly for every channel × marketplace for `D-1` (covers keys with no traffic row yet) | `rebuildDaily(channel, marketplace, [date])`. On a backfill only the days that still have BB history (≤ 90) are rolled up. |
| `LIVE_REFRESH` | BB status change into or out of NOT_WINNING / INELIGIBLE / AT_RISK (hook in `buy-box-status-lifecycle.service.ts`); hourly sweep of open BB tickets | `live(keys)` → write `extras.impact` on ticket + items, emit socket (§7.4). |

Rate limits: `createReport` is about 0.0167 rps with a burst of 15 per seller. Three reports a night per seller × marketplace fits, and sharing one report across accounts keeps the call count independent of how many Categra accounts use a seller. Backfill is serialised per seller with jitter. Use the existing Amazon transport retry / backoff.

### 6.3 Report parsing and fan-out

- The document is gzipped JSON: `{ reportSpecification, salesAndTrafficByDate[], salesAndTrafficByAsin[] }`. Only `salesAndTrafficByAsin` is read today.
- Money: `orderedProductSales: { amount, currencyCode }`. B2B fields are ignored.
- **Fan-out:** load every channel on the report's seller partner id that is active in that marketplace, across **all Categra accounts**. For each parsed row and each such channel, match the listing: `sku` first (seller SKU on PCM / VM for that channel + marketplace), then `childAsin` against the stored ASIN. Each match gives one row keyed by that channel's `account_id` / `channel_id` / `product_id` / `variant_id`.
- **Rows with no match in any channel are dropped.** A listing added to Categra later only picks up the days still in the nightly `D-1..D-3` window, or a later backfill.
- `date` = the requested day in the marketplace time zone. Set `dataStartTime` / `dataEndTime` at local midnight boundaries for the marketplace.

### 6.4 Rollup algorithm (`rebuildDaily`)

For each key in the channel × marketplace with BB history or traffic rows for the date:
1. Load history points from the 28 days before the date through the end of the date. Include the last point *before* the window so the step series has a known starting state.
2. Day bounds `[dayStart, dayEnd)` in marketplace local time. Compute minutes per status, `loss_events`, `ineligible_events`.
3. Compute `won_velocity` from the 28 days **before** `dayStart`, so the day being judged isn't part of its own normal rate.
4. Realtime estimate: §4.3 over the day's NOT_WINNING + INELIGIBLE intervals.
5. If a traffic row exists, use §4.4. Choose with §4.5.
6. Upsert one row.

All keys for one channel × marketplace × date go in one transaction using bulk `unnest` upserts (same style as `buy-box-store.service.ts`).

### 6.5 Endpoints (add URL builders to `webapp/src/lib/api.ts`)

| Method + path | Returns | Used by |
|---|---|---|
| `GET /buy-box/impact/listing?productId&variantId&channelId&marketplaceId&days=30` | `{ lossEvents, ineligibleEvents, minutesLost, lostUnits, lostRevenue, currency, method, daily: [{date, lossEvents, lostRevenue, buyBoxPercentage, method}], live: {...} \| null }` | Product overview BB panel + trend dialog |
| `GET /buy-box/impact/summary?channelIds&marketplaceIds&from&to` | `{ byCurrency: [{currency, lostRevenue, lostUnits, lossEvents, listingsAffected}], previousPeriod: {...}, coverage: {trafficDays, velocityDays, insufficientDays} }` | CC Business Pulse tile |
| `GET /buy-box/impact/top?channelIds&marketplaceIds&from&to&limit=10` | Rows: product / variant / SKU / ASIN / image / lostRevenue / lossEvents / minutesLost / current status / open ticket id | CC "Revenue lost to Buy Box" list |

All endpoints filter by the account scope (`JwtAuthGuard` + account guard) and follow the CC page filters (channel / marketplace / date), per the CC filter rules.

### 6.6 Issue ticket integration

- `extras.impact` (§5.4) is written by `LIVE_REFRESH` for open `BUY_BOX_NOT_WINNING` / `BUY_BOX_INELIGIBLE` (lost) and `BUY_BOX_AT_RISK` (at risk).
- On ticket **resolve**, freeze the final `lostSinceOpened` into the resolution event (`tbl_issue_ticket_events` payload), so Catalog activity can show "cost ~$X over 2d 4h".
- **Severity and ordering do not change.** Impact is shown only. It never raises a ticket's severity and never re-orders the AC board (§10).

### 6.7 Constants (in `CONSTANTS`, `core/constants/constants.ts`)

```ts
BUY_BOX_IMPACT: {
	VELOCITY_WINDOW_DAYS: 28,
	MIN_WON_UNITS: 5,
	MIN_WON_HOURS: 72,
	MIN_BB_SHARE: 0.1,
	MAX_LOSS_MULTIPLIER: 5,
	ROLLUP_RETENTION_DAYS: 730,
	LIVE_SWEEP_MINUTES: 60,
},
AMAZON_SALES_TRAFFIC: {
	LOOKBACK_DAYS: 3,
	BACKFILL_DAYS: 60,
	RETENTION_DAYS: 400,
	MAX_ATTEMPTS: 5,
	NIGHTLY_HOUR_UTC: 3,
	FETCH_POLL_FALLBACK_MINUTES: 30,
},
```

Enums in `GlobalEnums`: `BUY_BOX_IMPACT_METHODS`, `AMAZON_SALES_TRAFFIC_RUN_STATUSES`, plus job names for both queues and log event names (`AMAZON_SALES_TRAFFIC_*` next to the existing `BUY_BOX_*` log events).

### 6.8 Purge

- `buy-box-schedule.service.ts` purge: batched deletes for the impact rollup (730 d).
- The Sales & Traffic module has its own nightly purge for traffic rows and runs (`AMAZON_SALES_TRAFFIC.RETENTION_DAYS`), so the future task can change retention without touching Buy Box.

### 6.9 Extension points for the scheduled traffic / conversion task

That task (declining traffic, conversion, product performance) uses the same report. This plan stores nothing for it, but avoids blocking it:

| Need of the future task | How this plan leaves room |
|---|---|
| More metrics (sessions, conversion, B2B, ...) | Neutral table name `tbl_amazon_sales_traffic_daily` and one field map in `amazon-sales-traffic.parser.ts`. Adding a metric = a migration adding a nullable column + one mapping line. Buy Box code is untouched. |
| Its own processing after each ingest | Consumer registry (§6.1.1). The task registers a handler next to Buy Box impact's. |
| Past data for new columns | Not prepared now (decided). The task writes its own backfill, re-requesting days through `AMAZON_SALES_TRAFFIC` `BACKFILL` (Amazon keeps ~2 years). Runs are per seller × marketplace × day, so resetting them is enough to re-fetch. |
| Longer history | Retention is the ingest's own constant (§6.8), not tied to Buy Box. |
| Parent-level or date-level figures | Not parsed now. The same report document already contains them, so the parser can add them without a new Amazon call. |
| Listings not matched today | Dropped now. They come back on any re-fetch once matched. |

---

## 7. Webapp (`webapp/`)

### 7.1 Product overview: Buy Box panel

- New row under the BB status: **"Lost 4× · 1d 6h lost · ~$312 est. (30d)"**. The window follows the existing 7 / 30 / 90 selector. `i` tooltip explains the method and shows "Amazon traffic data" or "Categra estimate".
- If the listing is lost right now: a red line **"Losing ~$142/day · ~$318 since 08 Dec 14:20"**.
- If AT_RISK: an amber line **"~$142/day at risk"**.
- Trend dialog: add a "Lost revenue" bar series by day under the existing status band. Days with `method = TRAFFIC` show Amazon BB %.
- "Not enough sales history" replaces the money parts when the rate is null.
- Typography follows the overview rules (11px labels / xs body, secondary/80).

### 7.2 Action Center

- **Card**: chip `~$142/day` (lost) or `~$142/day at risk` next to the existing BB price chips. Hidden when null.
- **Ticket dialog → summary card**: "Estimated impact" block: daily rate, lost since opened, lost units, method, loss count in the last 30 days.
- Live: updates on the ticket socket event (§7.4).

### 7.3 Command Center

- **Business Pulse tile: "Revenue lost to Buy Box"** (subtitle "Missed sales opportunity"): total for the CC period with a comparison to the previous period, split by currency (one line per currency, never summed). Sub-line: "N listings · M losses". Coverage note when part of the period is velocity-only.
- **"Top Buy Box losses" list**: top 10 by lost revenue, with thumbnail, name, SKU / ASIN, losses, time lost, current status pill and a deep link to the AC ticket (existing deep-link rules).
- **Catalog activity**: closed BB episode rows show "cost ~$X". Open ones show "losing ~$X/day".

### 7.4 Live updates

- Emit `buyBoxImpactUpdated { productId, variantId, channelId, marketplaceId }` to the account room after `LIVE_REFRESH` and `ROLLUP`.
- Overview, AC board / dialog and CC sections refetch their own slice (same pattern as the existing overview BB live updates).

### 7.5 Copy (translation service, English)

- "Estimated: Amazon doesn't report lost sales. Based on your sales while winning the Buy Box{method == TRAFFIC ? ' and Amazon's daily Buy Box share' : ''}."
- "Not enough sales history to estimate"
- "Missed sales opportunity: sales you'd likely have made while holding the Buy Box."

---

## 8. Edge cases & correctness

### 8.1 Observation gaps
History only changes when Categra observes a change. Losses shorter than the gap between observations are invisible to the realtime layer. The daily layer catches them through `buyBoxPercentage`. This is documented in the tooltip.

### 8.2 Variation families
Velocity and losses are per **variant** (child ASIN). Parent rows aren't scored. Product-level totals are the sum of variants.

### 8.3 Currency
Each marketplace has one currency. Account totals are grouped by currency. No conversion into one currency (§10).

### 8.4 Promotions / seasonality / stock-outs
- The normal rate is a plain **mean** over the 28-day won time (§10). A deal inside that window can inflate it. This is accepted and the figure stays labelled as an estimate.
- Days where the listing is `UNAVAILABLE` (out of stock) are excluded from both won time and lost time, so stock-outs aren't counted as Buy Box losses.

### 8.5 Late / revised Amazon data
Traffic for `D-1..D-3` is re-requested every night (once per seller × marketplace) and upserted for every fanned-out channel. The rollup is rebuilt for those channels and days.

### 8.6 Multiple own channels on one ASIN
Channels on **different** seller ids are separate keys with separate reports. Channels in different Categra accounts on the **same** seller id share one offer and one report (copied rows, §6.3). Losing to your own other seller still counts as a loss for that channel (matches the competitor rule: any seller id other than the listing channel's). In the CC, mark rows where the winner is an own seller with "won by your other account" and **exclude them from account totals** so the same sale isn't counted as lost revenue (§10).

### 8.7 Simulation data
The BB simulation (`buy-box-simulation-snapshot.service.ts`) writes synthetic history. The rollup must skip keys or windows flagged by the simulation, or the simulation restore must also delete the matching `tbl_buy_box_impact_daily` rows.

### 8.8 Idempotency
Every write is an upsert on a natural key. Ingest jobs carry `(seller_partner_id, marketplace, date)` job ids and rollup jobs carry `(channel, marketplace, date)`, so duplicates collapse.

---

## 9. Phases

| Phase | Scope | Depends on |
|---|---|---|
| **P1: realtime layer (API)** | `buy-box-impact.calc.ts`, `.sql.ts`, `.service.ts live()`. `LIVE_REFRESH` job + lifecycle hook + hourly sweep. Ticket `extras.impact`. Listing endpoint (live part + 90-day counts from history). | — |
| **P2: rollup (API + migration)** | `tbl_buy_box_impact_daily` migration + entity. `ROLLUP` nightly (velocity-only). Summary + top endpoints. Purge. | P1 |
| **P3: Sales & Traffic ingest + daily layer (API + migration)** | `platforms/amazon/sales-traffic/` module, `tbl_amazon_sales_traffic_daily`, `tbl_amazon_sales_traffic_runs`, `AMAZON_SALES_TRAFFIC` queue (`REQUEST` / `FETCH` / `BACKFILL`), consumer registry. Buy Box impact registers as consumer. Method preference in the rollup. | P2 |
| **P4: webapp** | Overview row + trend series, AC chip + dialog block, CC tile + top list, Catalog activity cost, socket refetch, copy. | P1 for live bits, P2 for totals |

---

## 10. Decisions (2026-12-09)

1. **Lost revenue only.** No margin or profit calculation. Lost revenue is framed as a missed sales opportunity.
2. **No severity escalation** by impact. Ticket severity rules stay as they are.
3. **No AC re-ordering** by daily loss. The board stays severity-first with no secondary sort.
4. **Own-account wins are excluded** from account totals and marked "won by your other account" (§8.6).
5. **No single-currency total.** Figures stay grouped per currency.
6. **Mean** over the 28-day won time for the normal sales rate.
7. **Backfill 60 days** of Sales & Traffic on channel connect / first enable.
8. **The Sales & Traffic report is always available.** Access was confirmed working for Categra's app, so there's no access check phase, no access flag and no fallback path.
9. **One report per seller partner id × marketplace**, not per Categra account. Results fan out to every channel on that seller, and only rows matching a Categra product / variant are stored.
10. **Store only what Buy Box impact needs** (`buy_box_percentage`, `page_views`, `units_ordered`, `ordered_product_sales`, `currency_code`). The scheduled traffic / conversion task extends the shared ingest later (§6.9).
11. **No re-ingest versioning now.** The future task handles its own backfill of past days.

---

## Appendix A: Worked examples

**Realtime.** Variant sold 42 units in 168 won hours over the last 28 days → `won_velocity = 0.25 u/h`. ASP $28.50. It lost the Buy Box at 14:20 yesterday. 20 hours later it has sold 1 unit via "Other sellers".
`expected = 0.25 × 20 = 5`, `lost_units = 5 − 1 = 4`, `lost_revenue = 4 × 28.50 = $114`, `dailyLossRate = 0.25 × 24 × 28.50 = $171/day`.

**Daily (traffic).** A day with `buyBoxPercentage = 62`, `unitsOrdered = 31`, `orderedProductSales = $883.50`.
`lost_units = 31 × 0.38 / 0.62 ≈ 19.0`, `asp = 28.50`, `lost_revenue ≈ $541.50`.

## Appendix B: Files touched

- `db-migrations/src/database/migrations/`: 3 new migrations (§5.1 to 5.3).
- `api/apps/api-main/src/entities/`: `amazonSalesTrafficDaily.entity.ts`, `amazonSalesTrafficRun.entity.ts`, `buyBoxImpactDaily.entity.ts`.
- `api/apps/api-main/src/modules/app/platforms/amazon/sales-traffic/*` (new, shared ingest).
- `api/apps/api-main/src/modules/app/catalog/products/listings/buy-box/impact/*` (new).
- `buy-box-status-lifecycle.service.ts` (live hook), `buy-box-schedule.service.ts` (purge), `buy-box-status.module.ts` (import).
- Amazon report notification handler: route `GET_SALES_AND_TRAFFIC_REPORT` completions to `AMAZON_SALES_TRAFFIC` `FETCH`.
- `core/constants/constants.ts`, `core/constants/global-enums.ts`, `core/types/buy-box.type.ts`.
- `routes.ts`.
- `webapp/src/lib/api.ts`, product overview BB panel, AC card + ticket dialog, CC pulse + new top-losses section, Catalog activity row, translations.
