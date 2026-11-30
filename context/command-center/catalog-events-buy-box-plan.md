## 1. Core objective

Two layers in one plan:

1. **Catalog events foundation.** A **Catalog activity** section in Command Center, directly below *Next best actions*, backed by one table (`tbl_catalog_events`). It answers the seller's question: **"What happened to my business in this period, and what is it still costing me?"**
   - **Action Center** stays the *present tense*: the issues that exist right now and the work to fix them.
   - **Catalog activity** is the *past tense*: when things broke, how long they stayed broken, how they were fixed, and what happened meanwhile.
   - **The bridge:** every issue row knows its Action Center ticket. While that ticket is open, the row carries an action button that opens Action Center. Once the issue is fixed, the row becomes an audit row, and the fix is attached to it.
2. **Buy Box and listing protection plan** (§7) for CAT-3346, CAT-3345, CAT-3347, CAT-3348 and CAT-3355, built on that foundation: the three Buy Box tickets record their competition story as events, show competition, reasons and actions in the ticket, keep a 90-day market history, and a new hijack ticket protects listings the seller marked as protected.

The pricing tickets (CAT-3363 to 3366) later add event types to the same table instead of building parallel logs (§7.9).

### 1.1 Decisions (user answers, 2026-11-26 / 27 / 28)

| # | Topic | Decision |
|---|---|---|
| D1 | Action button | Shown only while the linked Action Center ticket is open, whatever the event's age. Otherwise the row is an audit row. |
| D2 | Good news | No separate "recovered" rows. A fix is attached to the issue row it fixed (direction, time, duration, cause). |
| D3 | V1 categories | Issue transitions (including the competition developments bound to Buy Box tickets, D19) + price changed outside Categra. Sales signals and operations outcomes are out of scope. |
| D4 | Storage | One new table, `tbl_catalog_events`. `tbl_product_buy_box_status_events` and `tbl_channel_status_events` are **dropped**. `tbl_issue_ticket_events` stays, as the ticket workflow audit. |
| D5 | Period | The section has its own period selector (presets + custom range). The page-level CC channel / marketplace filters also apply. |
| D6 | Grouping | The same event type on 2+ SKUs in the period becomes one cumulative row, which expands into per-SKU rows. Account and marketplace events are always single rows. |
| D7 | Product filter | Parent/variant tree with smart search (§5.3). |
| D8 | Retention | 1 year. |
| D9 | Undercut threshold | Stays the constant `BUY_BOX_THRESHOLDS.AT_RISK_UNDERCUT_PCT` (1%), not an account setting (user answer 2026-11-30). Used by the Buy Box status evaluator and the fix state. |
| D10 | Competition noise | Every development worth showing (§7.3) is kept, inside the Buy Box episode it belongs to. The feed shows it in that episode's timeline. |
| D11 | Order | Open rows first, then severity (Critical → High → Medium), then newest first. |
| D12 | Issue vs insight | Exactly two classes of rows, `ISSUE` and `INSIGHT`, with **no `kind` column**: a row with a `ticket_key` is an issue, a row without one is an insight (§3.1). |
| D13 | Shown rows only | Every row in the table is shown in the UI. Nothing is stored as a hidden row (no raw status logs, no snapshots, no "operation succeeded" rows). |
| D14 | Literal change | A row is inserted only when the writer sees a **literal change it has not already recorded in that scope** (§4.2). Repeats of the same state or value write nothing. |
| D15 | Launch history | The dropped logs' rows are converted into shown `ISSUE` rows; other issue types are rebuilt at ticket level from `tbl_issue_ticket_events` (§9, step 7). |
| D16 | Health "recovering" | Dropped, together with the unused channel-health status-events endpoint (§4.5). |
| D17 | Market time series | Not in `tbl_catalog_events` (D13). A separate market history table holds it, kept **90 days** (§7.6). |
| D18 | Buy Box tickets | Stay exactly three: `BUY_BOX_AT_RISK`, `BUY_BOX_NOT_WINNING`, `BUY_BOX_INELIGIBLE`. Every Buy Box or competition event points to the one of them that is open. Hijacking is a separate, new issue type (`UNAUTHORIZED_SELLER`). |
| D19 | Competition events | Bound to the open Buy Box ticket only: they are `CHANGED` rows of that ticket's episode and carry its `ticket_key`. Nothing is stored while no Buy Box ticket is open. A move that opens a ticket is the cause stored on its `OPENED` row. |
| D20 | Unauthorized offer | Any offer of a third-party seller id that is not ours, in any condition. Amazon's own retail offer is ignored. |
| D21 | Protection switch | The existing `tbl_product_channels.is_listing_protected` (product + channel, every marketplace of that channel) and its Details tab toggle. Switching it off clears the hijack ticket. |
| D22 | Corrective actions | Guidance + deep links in the ticket. No one-click apply (that stays with CAT-3366). |
| D23 | Notifications | Seller notifications (in-app / email) of the tickets are not part of this plan. |

### 1.2 Choices this doc makes (confirm before building)

| # | Choice | Why |
|---|---|---|
| C1 | An issue row is in the period when it **started, changed or was fixed** inside the period. An outage that started yesterday and was fixed today shows under *Today*, tagged "Started yesterday". | Otherwise *Today* hides today's fixes, because fixes have no rows of their own (D2). |
| C2 | Rows with a `ticket_key` are written **only by the issue-ticket evaluator** (also the competition developments, §7.3). Insight rows are written by insight detectors (§6.2). | One source for "an issue exists" that follows the ticket scope rules (published + active) exactly, so the CC history and AC can never disagree. |
| C4 | Period boundaries follow the Business Pulse date helper (same presets, same timezone handling). | The two sections on the same page then agree. |
| C5 | An insight row counts as "open" when the same sellable has an open ticket of a **related issue type** (set per event type). | Insights have no ticket of their own. |
| C6 | "Estimated impact" (lost sales during an outage) is a **phase 2** proposal (§10). It is not in V1. | It needs order-history modelling and confirmation of the formula. |
| C7 | **Data gaps hold tickets.** While a sellable's Buy Box status is `UNKNOWN` for a data reason (`FETCH_PENDING`, `FETCH_FAILED`, `DATA_STALE`, `DATA_INCOMPLETE`), its open Buy Box or hijack ticket is neither cleared nor changed, and no new one opens (§7.2). | Today a stale fetch clears the ticket and the next fresh fetch reopens it: a false "fixed" event and a reopening for nothing. |
| C8 | The sub type of all three Buy Box tickets becomes the **status reason** (today only Ineligible uses it; At risk and Not winning use the status). | The reason (above expected price vs undercut, another offer featured vs no featured offer) is what the seller acts on, and its change is a real `CHANGED` event. |
| C9 | **One development row per evaluation per episode**, and a price only counts as moved when it differs from the **last recorded** value by at least `CONSTANTS.CATALOG_EVENTS.MIN_PRICE_MOVE_PCT` (proposed 1%) (§7.3). | Several facts from one market update are one story ("new competitor, now lowest"); comparing with the last recorded value lets small creeping moves add up instead of firing on every poll. |
| C10 | `UNAUTHORIZED_SELLER` sits in the `FIX_LISTINGS` group, Critical, ranked right after `MAIN_IMAGE`; no primary action button (fixed through Amazon Brand Registry). | Same group as the other listing problems; same no-action rule as the Buy Box tickets. |
| C11 | "Ours" = the seller ids of **all the account's Amazon channels**. | An account can sell through more than one seller account; its own offers must never be reported as a hijack. |
| C12 | Win rate (Categra-observed) = time `WINNING` + `AT_RISK` ÷ time `WINNING` + `AT_RISK` + `NOT_WINNING`, over the window. `UNKNOWN` time is left out; `INELIGIBLE` time is left out of the rate and shown as the eligibility timeline. Shown once the window has ≥ 7 days of history (§7.6). | Amazon's own Featured Offer % is not available through the APIs we use; a time-weighted observed rate is honest about gaps. |
| C13 | Price rank = position of our landed price among the **Buy Box-eligible** offers of our condition (1 = cheapest, ties share a rank), from `top_offers` (max 20 offers). | It is the competition that matters for the Buy Box; the 20-offer limit is Amazon's. |
| C14 | Offer counts shown (competition card, history, overview card) are **our condition's** counts (all fulfillment types). Amazon's total spans all conditions; that total is used only by the hijack check (§7.7). This changes the overview card, which shows the all-condition total today (§8.1). | The competitor list holds our condition only; Used offers in a New listing's count mislead. |

---

## 2. High-level flow

```
 Detection (already exists)                       Write (new)                              Read (new)
 ──────────────────────────────                   ──────────────────────────────           ─────────────────────────────
 Issue-ticket evaluator (item diff ─────────► ISSUE rows ─────────────┐
   + Buy Box position diff + hijack            OPENED / CHANGED /     │
   seller diff)                                RESOLVED (episodes)    ▼
                                                              tbl_catalog_events ──► Feed API ──► CC "Catalog activity"
                                                              (shown rows only,       (episodes →    │  action while ticket open
                                                               literal change,         groups)       ▼
 Price outside Categra detector ──────────► INSIGHT rows ────────────┘ 1 year)                      Action Center
                                               POINT                                                (?ticket= / ?ticketKeys=)

 Buy Box status evaluation (evaluateAndStore) ─► tbl_product_buy_box_history (90 days) ─► trend chart, win rate, rank
```

1. Existing detectors keep doing their job. Only the issue-ticket evaluator and the insight detectors write to the events table, and only rows the seller will see.
2. The issue-ticket evaluator already diffs ticket items per run. It now also writes one `ISSUE` row per **sellable** (or channel / marketplace) that enters, changes inside, or leaves a ticket. For Buy Box and hijack tickets it also compares the current market position with the one recorded on the episode's latest row and writes a `CHANGED` row when something worth showing moved (§7.3, §7.7).
3. Insight detectors write an `INSIGHT` row when a change is worth showing, no related ticket owns it, and it differs from the last recorded insight of that type and scope.
4. The feed API reads one period of rows, pairs issue rows into **episodes** (opened → changed → resolved), joins live ticket state, then groups everything into display rows.
5. The Buy Box status evaluation, the single place a status is computed, also appends a market history row whenever our status or the tracked market values change (§7.6).

---

## 3. Concepts

| Concept | Meaning |
|---|---|
| **Event** | One immutable row in `tbl_catalog_events`: a fact that happened at `occurred_at`, always shown in the UI (D13). |
| **Class** | `ISSUE` (row has a `ticket_key`) or `INSIGHT` (no `ticket_key`), §3.1. Not stored: derived from `ticket_key`. Decides the open rule, the action rule and which summary counter a row feeds. |
| **Phase** | `OPENED`, `CHANGED`, `RESOLVED` for stateful events (every `ISSUE`, and `INSIGHT` trends that last); `POINT` for one-off events. |
| **Episode** | Every row from one occurrence, from `OPENED` to `RESOLVED`. Linked by `episode_id` (= id of the `OPENED` row). |
| **Development** | A `CHANGED` row of an episode: its sub type changed, or (Buy Box / hijack) the competition around it moved in a way that matters for that ticket (§7.3). |
| **Subject** | What the event is about: an account (channel), a marketplace (channel + marketplace) or a sellable (product / variant + channel + marketplace). |
| **Scope key** | Subject + `event_type` (+ `reason` where the event type says so). The unit of the literal-change rule (§4.2). |
| **Display row** | What the seller sees: a single episode or insight, or a cumulative group of one type. |
| **Fix** | The `RESOLVED` row of an episode: direction, cause, duration, all stored on that row. |
| **Open** | `ISSUE`: no `RESOLVED` row **and** its ticket is still in `tbl_issue_tickets`. `INSIGHT`: a related ticket is open (C5). Drives the action button (D1). |

### 3.1 Issues and insights

`ISSUE` and `INSIGHT` are the names of the two row classes. They are not stored values: the class is read from `ticket_key` (D12).

| Class | Description | `ticket_key` | Phases | In the feed |
|---|---|---|---|---|
| `ISSUE` | **A problem on the seller's catalog or account that Action Center tracks as a ticket**, with everything that happened to it. It has a lifecycle (started → changed → fixed), and the fix is attached to the same row. Failed operations are issues too, as their own ticket types (publish failed, stock push failing, feed stuck). | Always set | `OPENED` / `CHANGED` / `RESOLVED` | Same type on 2+ SKUs → cumulative row; a single episode expands into its developments. Action button while the ticket is open. Counted as new / fixed / still open. |
| `INSIGHT` | **Something worth knowing that no ticket owns.** A development around the seller's listings or business: what changed outside Categra (by Amazon or the seller), and later how the seller's own numbers move (sales, health score, demand). Mostly one-off; a trend can last ("sales below baseline → back to normal"), and its return to normal attaches to the row. | Always null. It borrows a related open ticket for the button at read time (C5). | `POINT`, or `OPENED` / `RESOLVED` for lasting trends | Per-type group. Audit-only unless a related ticket is open. Counted as insights. |

Rules:

- **Ticket type decides.** If Action Center has a ticket type for it, it is an `ISSUE`; otherwise it is an `INSIGHT`. When a ticket type is added later, that event type's new rows carry a `ticket_key` and become issues; its older rows stay insights.
- **A ticket owns its topic.** When a ticket of the same or a related topic is open for the subject, the fact is recorded on that ticket's episode (a development) or not at all, never as an independent insight. Example: our price changed outside Categra while a Buy Box ticket is open → a "your price changed" development on the Buy Box episode, no `PRICE_CHANGED_OUTSIDE_CATEGRA` insight.
- **`ticket_key` is the class.** Every `ISSUE` row carries it, also resolved and migrated rows: the key is deterministic (`buildIssueTicketKey`: product, channel, marketplace, issue type), so it is built from the row's own columns even when the ticket no longer exists. `INSIGHT` rows never carry it. Every class check (summary counters, open rule, action rule) is `ticket_key IS [NOT] NULL`.
- **Event types don't overlap.** An insight `event_type` never reuses an `IssueType` name, so the `event_type` alone also tells the class.
- **Causes are stored on the issue.** The facts that opened an issue (the undercutting offer, the winner, the expected price) are stored in `metadata.cause` of its `OPENED` row.
- **Not recorded:** successful operations (publish done, price / stock pushed), raw status transitions and snapshots, individual orders, and market moves no open ticket cares about (§7.3). Only aggregates of orders can arrive, as `INSIGHT` trends.
- **Classes are fixed; event types grow.** New features add `event_type` values under one of the two classes.

Where the future signals from *Amazon Signals & Opportunities* land:

| Class | V1 event types | Future event types (workbook row) |
|---|---|---|
| `ISSUE` | The 18 current issue types + `UNAUTHORIZED_SELLER` (14) (§6.1), with the Buy Box competition developments (§7.3) | Suppressed / stranded / not discoverable listings (8), product type definition changes (10, 11), category / attribute changes needing follow-up (12), content drift beyond tolerance (15), stockout forecast below lead time (18), stranded / lost / damaged FBA units (20), price anomaly and below cost (24), low / negative margin (25), ship-by deadline / late shipment (29), listing deleted on Amazon (36), compliance deadline (37), failed / stuck feeds and publishes (38), fix not confirmed on Amazon (45) |
| `INSIGHT` | Price changed outside Categra (§6.2) | Category / attribute values changed by Amazon (12), slow-moving / excess stock (19), lost sales estimate (22), fee change / fee promotion (25, 36), margin drop of X points (25), sales velocity drop (30), traffic / conversion drop (31), growing demand (32), AHR score / metric reaching 80% of Amazon's limit (35), return spike (36) |

---

## 4. Table: `tbl_catalog_events`

### 4.1 Columns

| Column | Type | Notes |
|---|---|---|
| `id` | BIGINT PK | |
| `account_id` | BIGINT | Tenant. |
| `event_type` | VARCHAR(64) | Record type key (§6), e.g. `OUT_OF_STOCK`, `PRICE_CHANGED_OUTSIDE_CATEGRA`. For `ISSUE` rows it holds the `IssueType` value itself (no separate issue type column). |
| `phase` | VARCHAR(16) | `OPENED` / `CHANGED` / `RESOLVED` / `POINT`. |
| `episode_id` | BIGINT NULL | Id of the episode's `OPENED` row (self-reference, set on every later row; no FK, see §4.4). |
| `channel_id` | INT NULL | |
| `amazon_marketplace_id` | INT NULL | |
| `product_id` | INT NULL | Parent product (standalone = itself). |
| `variant_id` | INT NULL | Sellable variant, null for a standalone product. |
| `sku` / `asin` | VARCHAR NULL | Snapshot at write time, so old rows show the SKU / ASIN as it was then, after renames. |
| `ticket_key` | VARCHAR NULL | Set = `ISSUE` row, null = `INSIGHT` row (D12). The Action Center ticket key (`buildIssueTicketKey`), set on every row of an issue episode even after the ticket is gone. |
| `severity` | VARCHAR(16) NULL | `CRITICAL` / `HIGH` / `MEDIUM` (shared `IssueSeverity`). `ISSUE`: from `ISSUE_SEVERITY`; `INSIGHT`: from the insight severity map (§6.2). Copied onto every row of an episode, so ordering needs no join. |
| `from_value` / `to_value` | VARCHAR NULL | State or value before / after (e.g. `WINNING` → `NOT_WINNING`, stock `0` → `25`, price `€31.90` → `€29.90`). On `RESOLVED` rows this is the fix direction, captured at write time. |
| `reason` | VARCHAR NULL | Sub type / status reason (`COMPETITOR_UNDERCUT`, a metric key, a listing bucket…), or on a competition development its leading development code (§7.3). |
| `resolution_cause` | VARCHAR(32) NULL | Only on `RESOLVED` rows (§5.5). |
| `metadata` | JSONB NULL | Event-type payload shown in the row: `cause` (on `OPENED`), `position` (Buy Box rows, §7.3), `developments`, `sellers` (hijack, §7.7), metric value / limit, `migrated`. |
| `occurred_at` | TIMESTAMPTZ | When it happened at the source, when known (Buy Box `status_since`, notification time). Otherwise the detection time. |
| `created_at` | TIMESTAMPTZ | |

### 4.2 Literal-change rule (D14)

A writer inserts a row only when what it sees differs from the **latest row already recorded for the same scope key** (subject + `event_type`, + `reason` where set per event type).

| Class / phase | Inserted when | Skipped when |
|---|---|---|
| `ISSUE OPENED` | No open episode exists for the scope key | An open episode already exists (re-detection, sweep, repeated notification) |
| `ISSUE CHANGED` (sub type) | Sub type differs from the episode's latest row | Same sub type as the latest row |
| `ISSUE CHANGED` (development) | At least one development is detected against the `position` / `sellers` recorded on the episode's latest row (§7.3, §7.7) | Nothing that matters for this ticket moved since the last recorded row |
| `ISSUE RESOLVED` | An open episode exists and the subject left the ticket | No open episode |
| `INSIGHT POINT` | The new value differs from the last recorded insight's `to_value` for the scope key | Same value again (re-poll, re-delivered notification) |
| `INSIGHT OPENED` / `RESOLVED` | Same as `ISSUE` episodes | Same as `ISSUE` episodes |

- The check runs in the same transaction as the insert, against the `(account_id, event_type, …subject…, occurred_at DESC)` index (§4.3).
- Comparing with the **last recorded** row (not the previous poll) is what prevents duplicates: the same market state seen by a poll, a notification and a manual refresh writes one row at most.
- This is a state rule, not notification dedup. Deduplicating Amazon / Shopify deliveries before they reach detectors has its own plan, discussed separately.

### 4.3 Indexes and size

- `(account_id, occurred_at DESC)`: the period scan.
- `(account_id, product_id, occurred_at DESC)`: the product filter and the per-product history.
- `(account_id, episode_id)`: episode assembly.
- `(account_id, ticket_key) WHERE ticket_key IS NOT NULL`: the AC bridge (ticket → history) and the latest-row lookup of developments.
- `(account_id, event_type, channel_id, amazon_marketplace_id, product_id, variant_id, occurred_at DESC)`: the latest-row lookup of the literal-change rule.
- `(product_id)`, `(variant_id)`, `(channel_id)`: single-column indexes for the cascading deletes (§4.4).
- **Monthly range partitions on `occurred_at`.** A 1-year retention (D8) becomes a cheap `DROP PARTITION` instead of a large `DELETE`. Retention is one constant, `CONSTANTS.CATALOG_EVENTS.RETENTION_DAYS = 365`.

### 4.4 Foreign keys and cascading

Every row belongs to an account, and a sellable row also belongs to its channel, product and variant. Deleting any of these removes its history (user answers 2026-11-26).

| Column | References | ON DELETE | Effect |
|---|---|---|---|
| `account_id` | `tbl_accounts.id` | CASCADE | Account deletion removes all its events. |
| `channel_id` | `tbl_channels.id` | CASCADE | A removed channel's history goes with it (it can't be selected in the channel filter any more). |
| `amazon_marketplace_id` | `tbl_amazon_marketplaces.id` | CASCADE | Reference data. |
| `product_id` | `tbl_products.id` | CASCADE | Deleting a product removes its history, including its variants' rows. |
| `variant_id` | `tbl_product_variants.id` | CASCADE | Deleting a variant removes its rows. Parent-level rows of the same product stay. |
| `episode_id` | none (self) | none | An FK on a partitioned table would need the partition key (`id, occurred_at`) as its target. An episode can also cross a partition that retention drops. The read side treats a row whose `OPENED` row is missing as "started before the available history". |
| `ticket_key` | none | none | Tickets are deleted when they clear, but their history must stay. Open = the key still exists in `tbl_issue_tickets` (§5.4). Null only on insight rows. |

Rules that come with this:

- **Product merge** (`product-structure-management.service.ts`) must re-point `product_id` / `variant_id` on the source product's rows (events and market history, §7.6) to the target, and rebuild the events' `ticket_key` (it contains the product id), **before** the source is deleted. Otherwise the cascade wipes the merged history.
- **Cascade cost:** a delete on a parent table scans the referencing column, so `product_id`, `variant_id` and `channel_id` each get their own index (the composite indexes in §4.3 lead with `account_id` and don't serve the cascade lookup).
- **Partitioned table:** the FKs are declared on the partitioned parent and inherited by every monthly partition (PostgreSQL 12+). Dropping a partition for retention never touches the referenced tables.

### 4.5 Tables dropped (D4)

| Table | Dropped | Current readers / writers affected |
|---|---|---|
| `tbl_product_buy_box_status_events` | Yes | Insert in `buy-box-store.service.ts`; purge in `buy-box-schedule.service.ts`; product merge `UPDATE` in `product-structure-management.service.ts`. All removed; rows converted at launch into events (D15) and market history (§7.6). The purge slot is reused for the market history retention. |
| `tbl_channel_status_events` | Yes | Writer `channel-status-event.service.ts` (called from the account status handler, seller performance, Shopify store status / webhook, connection); readers `channel-health.service.ts#getStatusEvents` (+ controller route `channel-health/:channelId/status-events`, its permission entry and the unused `GET_STATUS_EVENTS` URL in `webapp/src/lib/api.ts`) and the "recovering" lateral in `issue-tickets.sql.ts` / `issue-tickets.service.ts`. All removed (D16). Rows converted at launch (D15). |
| `tbl_issue_ticket_events` | **Kept.** Workflow audit (status, assignee, snooze). | none |

---

## 5. The section

### 5.1 Layout

```
┌ Catalog activity ───────────────────────────────── [Last 7 days ▾] [Products: All ▾] ┐
│  12 new issues · 7 fixed (avg 1d 3h) · 5 still open · 2 insights                         │
├────────────────────────────────────────────────────────────────────────────────────────┤
│ ● CRITICAL  Amazon DE moved to At risk                 Tue 14:02   [Open in Action Center]│
│             Account health · Order defect rate 1.2% (limit 1%)                         │
│ ● CRITICAL  [img] Blue Mug 350ml · MUG-BL-350 · DE · Unauthorized seller on your       │
│             protected listing (FBM, €19.90)              Tue 11:20  [Open in Action Center]│
│ ● CRITICAL  5 SKUs went out of stock · 2 still open            ▸   [Open 2 in Action Center]│
│ ● CRITICAL  [img] Red Kettle · KET-R-1 · DE · Lost the Buy Box  Mon 09:10  [Open in AC]  │
│             Likely: price €1.50 above the winner (FBA, Prime) · 3 updates            ▸   │
│ ● HIGH      3 SKUs at risk of losing the Buy Box · 1 open      ▸   [Open 1 in Action Center]│
│ ✓ CRITICAL  [img] Green Pot · POT-G-2 · Not eligible for the Buy Box   Sun 10:02        │
│             Fixed Sun 18:40 · after 8h 38m · Price lowered in Categra €31.90 → €27.90 │
│ ○ HIGH      [img] Tea Cup · CUP-1 · Price changed outside Categra €25.90 → €22.00     │
│                                                     [Load more]                         │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

- **Summary strip:** new issues, fixed (with average time to fix), still open, insights. Counts are in sellables / subjects, computed for the same period and filters.
- **Open rows** use the severity colour (Critical red, High amber, Medium slate, as elsewhere in CC). **Resolved issue rows** are muted, with a green ✓ and a fix line underneath. **Audit insight rows** use a neutral marker (○).
- **Single rows** show the timestamp. An episode with developments expands (▸) into its timeline (§7.3). **Cumulative rows** show no timestamp, only counts, and expand into their per-SKU single rows, each with timestamp and fix.
- Empty state: "Nothing happened in this period", with the period name.

### 5.2 Period selector (D5)

- Presets: Today, Yesterday, Last 7 days (default), Last 30 days, This month, Last month, plus **Custom range** (date range picker). The earliest date allowed is today − 365 days (D8).
- Its value is not shared with Business Pulse. It is saved per user like the other CC filters (`tbl_user_saved_states`, new key).
- The page-level channel / marketplace filter also narrows the section. Account-level events (no marketplace) show when their channel is in scope.

### 5.3 Product smart filter (D7)

A searchable, multi-select tree of the products in the CC channel scope. Each row shows image, name and SKU (+ ASIN for Amazon).

| Search result | Shown as | Selecting it means |
|---|---|---|
| Parent matched (name / SKU / ASIN) | Parent with **all** its variants underneath | Parent = every variant; variants can be ticked one by one. |
| Only some variants matched | Parent wrapper with **only the matched variants** | Only the ticked variants. The wrapper is a group header ("select all shown"). |
| Result has exactly **1 variant** (either case above) | **Flat variant row**, no parent row | Only that variant. The parent itself is not considered. |
| Standalone product | Flat row | That product. |

- No search: products list paged, with parents collapsed.
- The selection is a set of sellables (standalone product ids + variant ids). Account and marketplace events are hidden while a product selection is active, since they have no product.
- Chips under the selector show the selection, with "Clear".

### 5.4 Display row building (read side)

1. **Scan** the rows whose episode or point event touches the period (C1), within the channel / marketplace / product scope and the user's accessible channels. Every row is a candidate (D13).
2. **Assemble episodes** by `episode_id`: first `OPENED`, any `CHANGED` (developments, oldest first), last `RESOLVED`. Count reopenings (episodes of the same scope key inside the period).
3. **Join live state:** `ISSUE` open = no `RESOLVED` row and `ticket_key` present in `tbl_issue_tickets`. `INSIGHT` open = a related ticket open for the same sellable (C5).
4. **Group** (D6): 2+ distinct sellables of the same `event_type` → one cumulative row; 1 → a single row (an episode with its developments). Account / marketplace events: always single rows.
5. **Order** (D11): open rows first, then severity, then newest `occurred_at`. A cumulative row is open when any of its members is open. It takes the latest time and highest severity among its members.
6. **Page** by display row (cursor), with expansion loaded on demand.

### 5.5 Fix attachment (D2)

On every resolved episode (single row, or child row in a cumulative group). Everything comes from the `RESOLVED` row itself, because nothing else is stored (D13):

| Piece | Content | From |
|---|---|---|
| When | "Fixed Mon 16:40" | `RESOLVED.occurred_at` |
| Duration | "after 7h 30m". Open ones show "open for 2d 4h". | `RESOLVED − OPENED` |
| Direction | "Out of stock → 25 in stock", "Not winning → Winning", "At risk → Normal", "Price €31.90 → €29.90" | `from_value` / `to_value` (+ `metadata`) of the `RESOLVED` row, captured by the evaluator when it writes the row |
| Cause | One of the resolution causes below | `resolution_cause` |
| Repeat | "3rd time in this period" when the same scope key reopened | episode count |

| `resolution_cause` | Seller-facing text | Rule (high level), decided at write time from the trigger of the evaluation run; the trigger itself is not stored |
|---|---|---|
| `CATEGRA_ACTION` | "Fixed in Categra" + what (price / stock / listing publish, primary action) | The evaluation that cleared the item came from `PRICE_PUBLISH`, `STOCK_PUBLISH`, `PRIMARY_ACTION`, `PUBLISH_STARTED` / `FS_RESULT` after a user publish, or a user mutation. |
| `CHANNEL_CHANGE` | "Changed on Amazon / Shopify (outside Categra)" | Cleared by `BS_IMPORT`, `AMAZON_NOTIFICATION`, `SHOPIFY_WEBHOOK`, `CHANNEL_HEALTH`, `DATA_SYNC`, with no Categra publish in between. |
| `MARKET_CHANGE` | "Competitor raised price / left", "Expected price moved", "Unauthorized offers gone" | Buy Box or hijack issues cleared by `BUY_BOX_REFRESH` while our landed price did not change, and the market values moved. |
| `ESCALATED` | "Moved to *Lost the Buy Box*" (link to that episode) | At resolve time the same subject has an open episode of a superseding type (§7.2: At risk → Not winning / Ineligible, Not winning → Ineligible, any Buy Box ticket → Missing price / Out of stock, Low stock → Out of stock). |
| `NO_LONGER_TRACKED` | "No longer tracked (listing disabled / deleted / unpublished / protection switched off)" | `SCOPE_REMOVED`, `LISTING_PROTECTION` off, or the ticket was cleared by scope rules. Not counted as "fixed" in the summary. |

A cumulative row summarises its children: "5 SKUs went out of stock · 3 fixed (avg 1d 2h) · 2 still open".

### 5.6 Actions and the Action Center bridge (D1)

| Row | Button (only while open) | Navigation |
|---|---|---|
| Single issue row (also each development row) | "Open in Action Center" | `/action-center?ticket=<ticket_key>`: opens the ticket dialog (already supported). |
| Cumulative issue row | "Open N in Action Center" | `/action-center?issueTypes=<type>&channelId&marketplaceId&ticketKeys=<k1,k2…>`: **new `ticketKeys` filter** that narrows the board to exactly these tickets and highlights them. |
| Insight row | "Open in Action Center" when a related ticket is open (C5) | the related ticket |
| Resolved / nothing related open | none: an audit row | none |

Issue types with no primary action in AC (`BUY_BOX_*`, `UNAUTHORIZED_SELLER`, health, permission, data trust) still get this button, because it only navigates (same as CC's existing CTAs).

**Recommended follow-up (not V1):** a "History" strip in the AC ticket dialog, read from the same table by `ticket_key` ("4th time in 30 days · last fixed by price change"). This makes the bridge two-way.

### 5.7 Live updates

The section refetches in the background (no skeletons) on `ISSUE_TICKETS_UPDATED`, and on a new `CATALOG_EVENTS_CREATED` socket emit (account room, debounced) sent after insight rows are written. This follows the CC live-update pattern.

---

## 6. Record types

"Grouped" = cumulative when it affects 2+ sellables (D6).

### 6.1 Issues (rows with `ticket_key`): one per `IssueType`

Severity = the existing `ISSUE_SEVERITY` map, so CC history and AC always agree. All are written by the issue-ticket evaluator from its item diff: `OPENED` when a sellable (or channel / marketplace) enters a ticket, `CHANGED` when its sub type changes (and, for Buy Box and hijack, when a development is detected), `RESOLVED` when it leaves, each only under the literal-change rule (§4.2). The table names the data each existing detector relies on.

| Record type | Seller text (single / cumulative) | Sev. | Level | Detected from (high level) | Fixed when / fix direction shown |
|---|---|---|---|---|---|
| `CONNECTION` | "Amazon EU disconnected" | Critical | Account | Token / connection failure on the channel | Reconnected · "Reconnected" |
| `ACCOUNT_HEALTH` | "Amazon account moved to At risk" / "…Deactivated", "Shopify store paused" | Critical | Account | Amazon account status (ACCOUNT_STATUS_CHANGED notification) / Shopify store status (webhook / poll) | Status back to normal · "At risk → Normal" |
| `MARKETPLACE_HEALTH` | "Amazon DE moved to At risk" + worst metric ("Order defect rate 1.2%, limit 1%") | Critical | Marketplace | Seller performance report: account status, AHR, metric / policy statuses | All failing signals recovered · per-metric direction |
| `PERMISSION_REQUIRED` | "Categra lost permission for Orders on Amazon EU" | High | Account | SP-API role / scope errors on channel fetches | Permission granted again |
| `DATA_TRUST` | "Order sync failing on Amazon DE" | Critical | Account / marketplace | Channel sync failure rows + order-sync columns | Next successful sync |
| `MISSING_PRICE` | "Price missing" / "4 SKUs have no price" | Critical | Sellable | Published sellable with no effective price for the marketplace | A price is set and published · "— → €24.90" |
| `OUT_OF_STOCK` | "Went out of stock" / "5 SKUs went out of stock" | Critical | Sellable | Channel stock (external / FBA) = 0 on a published, active listing | Stock above 0 · "0 → 25" |
| `LOW_STOCK` | "Low stock (3 left)" / "10 SKUs became low stock" | High | Sellable | Stock ≤ `low_stock_threshold` (and > 0) | Above threshold, or escalated to Out of stock |
| `STOCK_SYNC` | "Stock not published / push failing" | Critical | Sellable | `QUANTITY_MISMATCH` / `PUSH_FAILING` sub types (stock publish results) | Quantities match / push succeeds |
| `AMAZON_LISTING_BLOCKER` | "Listing blocked: <bucket>" / "3 SKUs blocked on Amazon" | Critical | Sellable | Amazon listing issues (`LISTINGS_ITEM_ISSUES_CHANGE`, getListingsItem), error severity by bucket | Issue gone in the next listing fetch · bucket shown |
| `AMAZON_LISTING_WARNING` | "Listing warning: <bucket>" | High | Sellable | The same source, warning severity | Warning gone |
| `AMAZON_NOT_SEARCHABLE` | "Not searchable on Amazon" | Critical | Sellable | Listing status not discoverable (getListingsItem summaries) | Searchable again |
| `SHOPIFY_NOT_ACTIVE` | "Not active on Shopify" | Critical | Product | Shopify product status ≠ active (webhook / BS) | Active again |
| `MAIN_IMAGE` | "Main image missing / unsupported" | Critical | Sellable | Media state of the published listing | Valid main image published |
| `PRODUCT_TYPE_CHANGED` | "Amazon changed the product type" | Medium | Product | Product type change detection | Product type accepted / re-mapped |
| `BUY_BOX_NOT_WINNING` | "You lost the Buy Box" / "3 SKUs lost the Buy Box" + likely reason | Critical | Sellable | §7.2 | Winning again · "Not winning → Winning" + cause |
| `BUY_BOX_AT_RISK` | "Your Buy Box is at risk" + reason (above expected price / undercut) | High | Sellable | §7.2 | Back to safe winning, or moved to Not winning / Ineligible |
| `BUY_BOX_INELIGIBLE` | "Your offer became ineligible for the Buy Box" + reason | Critical | Sellable | §7.2 | Eligible again |
| `UNAUTHORIZED_SELLER` (new) | "Unauthorized seller on your protected listing" / "3 protected listings have unauthorized sellers" | Critical | Sellable | §7.7 | No unauthorized offer left · "2 sellers → none" |

New issue types added later (for example the pricing tickets' `PRICE_ANOMALY` and `LOW_MARGIN`, or failed publishes / feeds) appear here automatically, because they go through the same evaluator path.

### 6.2 Insights (rows without `ticket_key`): V1 event types

Written only when no ticket of a related type is open for the sellable (§3.1 "a ticket owns its topic"), and only under the literal-change rule (§4.2). Severity comes from a new `INSIGHT_SEVERITY` map in `CONSTANTS.CATALOG_EVENTS`.

| Record type | Seller text | Sev. | Related tickets (C5) | Rule (high level) | Data |
|---|---|---|---|---|---|
| `PRICE_CHANGED_OUTSIDE_CATEGRA` | "Your price changed outside Categra €25.90 → €22.00" | High | `BUY_BOX_*`, `MISSING_PRICE` | Our listing price on Amazon differs from the last price Categra published (price sync baseline), no Categra publish is in flight, and no related ticket is open (otherwise it is a `YOUR_PRICE_CHANGED` development, §7.3) | `tbl_amazon_seller_offers.listing_price` vs price sync baseline |

The competitor and market moves that the first version of this doc listed as insights (undercut, new lowest offer, new competitor, Buy Box price moved, expected price moved) are now Buy Box developments (D19, §7.3).

---

## 7. Buy Box and listing protection plan

### 7.1 Ticket by ticket

| Ticket | What it gets | Where |
|---|---|---|
| CAT-3346 Featured Offer lost / at risk / not won | Every Buy Box event (opened, reason changed, competition development, fixed) is a row bound to the open Buy Box ticket (§7.2, §7.3). The AC ticket view shows the competition: offer list + number of competitors (§7.4). Data gaps no longer clear tickets (C7). | CC Catalog activity, AC ticket dialog |
| CAT-3345 Reasons + corrective actions | Ranked likely reasons per Buy Box ticket, each with one concrete action and a deep link (§7.5). The top reason is also stored in `metadata.cause` of the `OPENED` row, so history keeps "why it happened" after the market moves. | AC ticket dialog, CC row ("Likely: …") |
| CAT-3347 Competitor price changes | The competitor moves worth showing are the developments of §7.3, linked to the open Buy Box ticket. The trend chart (our price vs lowest vs Buy Box price) reads the market history (§7.6). The undercut threshold stays the constant (D9). | CC, AC, View competitors dialog |
| CAT-3348 Eligibility + competitive position | Win rate 7 / 30 days, eligibility timeline, price rank and eligible competitor count from the market history (§7.6). Events: rank and competitor count travel inside every Buy Box development (`position`); a win rate change is **not** an event (§7.6). | Product overview market pricing card, CC pricing pulse card |
| CAT-3355 Unauthorized seller (hijack) | New `UNAUTHORIZED_SELLER` ticket on protected listings, opened / changed / cleared from the market data and the protection switch (§7.7). | AC, CC attention card + Catalog activity, product overview competitor list |

### 7.2 Buy Box tickets: opening, changes and clearance

The three tickets are classified from the stored Buy Box status (`tbl_product_buy_box_statuses`), so a sellable has **at most one** Buy Box ticket at a time. Changes to today's behaviour: the sub type is the status reason for all three (C8), and data gaps hold (C7).

| Status change (per sellable + marketplace) | Ticket effect | Events |
|---|---|---|
| `WINNING` → `AT_RISK` | Open At risk (sub type = reason) | `OPENED` (`metadata.cause`: expected price, or the undercutting offer) |
| `WINNING` / `AT_RISK` → `NOT_WINNING` | Open Not winning (At risk cleared) | At risk `RESOLVED` `ESCALATED` + Not winning `OPENED` (`metadata.cause`: the winner and the gap) |
| any → `INELIGIBLE` | Open Ineligible (other Buy Box ticket cleared) | Previous `RESOLVED` `ESCALATED` + Ineligible `OPENED` (`metadata.cause`: reason, threshold) |
| `NOT_WINNING` → `AT_RISK` | Not winning cleared, At risk opened | Not winning `RESOLVED` (cause from the trigger) + At risk `OPENED` |
| `INELIGIBLE` → `NOT_WINNING` / `AT_RISK` | Ineligible cleared, the new one opened | Ineligible `RESOLVED` + new `OPENED` |
| Reason changes inside the same status | Sub type change | `CHANGED` (`reason` = new reason) |
| Competition moves while a ticket is open | none | `CHANGED` development (§7.3) |
| `AT_RISK` / `NOT_WINNING` / `INELIGIBLE` → `WINNING` | Cleared | `RESOLVED` with cause (`CATEGRA_ACTION` when our price publish did it, `MARKET_CHANGE` when the market moved, `CHANNEL_CHANGE` for a price change outside Categra) |
| → `UNKNOWN` for a data reason (pending, failed, stale, incomplete) | **Held** (C7): stays open, no new ticket, no developments | none |
| → `UNKNOWN` / `NOT_PUBLISHED`, listing inactive or deleted | Cleared (scope) | `RESOLVED` `NO_LONGER_TRACKED` |
| → `UNAVAILABLE` (`NO_PRICE` / `NOT_BUYABLE`) | Cleared | `RESOLVED` `ESCALATED` when Missing price / Out of stock is open for the sellable, otherwise `NO_LONGER_TRACKED` |

**Hold mechanics (C7).** The Buy Box status row gets `last_known_status` / `last_known_reason`, written whenever the evaluation is not a data `UNKNOWN`. The ticket classifier uses them while the current status is a data `UNKNOWN`, so the ticket item stays as it was. A hold ends with the next confirmed status, or with scope removal.

### 7.3 Competition developments (CAT-3346 / CAT-3347)

Every Buy Box episode row stores `metadata.position`: our listing and landed price, the featured offer (seller id, landed price, fulfillment, Prime, shipping time, feedback), the lowest competing landed price, the Buy Box-eligible competitor seller ids and count, the total offer count, our price rank (C13), the Featured Offer expected price and the competitive price threshold.

On each evaluation of an open episode with fresh data (status not a data `UNKNOWN`), the evaluator compares the current position with the `position` of the episode's **latest row** and keeps only the developments that matter **for that ticket's state**. If at least one is left, it writes one `CHANGED` row (C9): `reason` = the leading development (table order), `metadata.developments` = all of them, `metadata.position` = the new position. Same position again → nothing (D14).

| Development | Seller text | At risk | Not winning | Ineligible | Detected when (vs the last recorded position) |
|---|---|---|---|---|---|
| `WINNER_CHANGED` | "Buy Box now held by another seller (FBA, Prime, €24.40)" | – | ✓ | – | Featured seller id changed and it is not ours. Marked "unauthorized" when the listing is protected and the seller is unauthorized (§7.7). |
| `NEW_COMPETITOR` | "New competitor at €23.99 (FBA, Prime)" | ✓ only if priced at or below our price + undercut threshold, same or better Prime tier | ✓ | – | A Buy Box-eligible competitor seller id not in the recorded set |
| `NEW_LOWEST_OFFER` | "New lowest price €23.99 (was €24.50)" | ✓ (undercut deepens) | ✓ | – | Lowest competing landed price dropped by ≥ `MIN_PRICE_MOVE_PCT` and it is not our offer |
| `EXPECTED_PRICE_MOVED` | "Amazon's expected price moved €25.20 → €24.80" | ✓ only for reason `ABOVE_EXPECTED_PRICE` | ✓ | – | Valid Featured Offer expected price moved by ≥ `MIN_PRICE_MOVE_PCT` |
| `FEATURED_PRICE_MOVED` | "Buy Box price moved €26.90 → €25.40" | – (it is our price) | ✓ | – | Featured landed price moved by ≥ `MIN_PRICE_MOVE_PCT` with the same winner |
| `THRESHOLD_MOVED` | "Amazon's competitive price limit moved to €26.00 (you €27.90)" | – | – | ✓ only for reason `PRICE_TOO_HIGH` | Competitive price threshold moved by ≥ `MIN_PRICE_MOVE_PCT` |
| `YOUR_PRICE_CHANGED` | "You lowered your price to €25.40 (in Categra) · still not winning" / "Your price changed outside Categra" | ✓ | ✓ | ✓ only for reason `PRICE_TOO_HIGH` | Our landed price changed by more than `PRICE_EPSILON` without clearing the ticket; `metadata.byCategra` from the price sync baseline |
| `COMPETITOR_LEFT` | "A competitor left (4 eligible offers remain)" | ✓ only if it was the undercutting offer | ✓ | – | A recorded Buy Box-eligible competitor seller id is gone |

Every development row also shows the position line ("Buy Box €24.40 · lowest €23.99 · you €25.40 · rank 3 of 6"), so rank and competitor count changes are visible without rows of their own.

**Not stored, because they mean nothing to the seller at that moment:**

- Any market move while no Buy Box ticket is open (safely winning, unknown, unavailable) (D19). The move that opens a ticket is in `metadata.cause` of its `OPENED` row.
- Competition moves while ineligible, except the competitive price limit and our own price for `PRICE_TOO_HIGH` (the example in the task: a cheaper competitor is no news while our offer cannot compete).
- Offers that are not Buy Box-eligible, competitor price moves that change neither the lowest nor the featured price, rank-only changes, and moves smaller than `MIN_PRICE_MOVE_PCT` against the last recorded value.
- Anything seen while the data is a data `UNKNOWN` (C7).

**Display.** A Buy Box episode in the feed reads: headline (opened text + likely reason), "N updates ▸" expanding into the developments (time + text + position line), and the fix line once resolved. Each row is part of the episode, so the action button opens the one open Buy Box ticket (D18).

### 7.4 Competition in the ticket view (CAT-3346)

- The AC ticket dialog of the three Buy Box tickets gets a **Competition** card per ticket item (variant + marketplace): number of offers (total and Buy Box-eligible), the featured offer, our position (price, rank), and the competitor offer list (seller, Buy Box holder, landed / listing / shipping price, fulfillment, Prime), the same content as the product overview *View competitors* dialog.
- The table is moved out of `viewCompetitorsDialog.tsx` into a shared component (`components/buy-box/competitor-offers-table.tsx`), used by the dialog, the ticket card and the hijack ticket (§7.7).
- Data: a new read in `buy-box-read.service.ts` by ticket item (product, variant, channel, marketplace) that returns the same `competitors` / market shape as the overview's `buyBoxDetails`, exposed as `GET issue-tickets/:ticketKey/competition`. Live data ("as of" time shown; stale data shows the stale note).
- The ticket has no primary action button (unchanged no-action rule for `BUY_BOX_*`).

### 7.5 Likely reasons and corrective actions (CAT-3345)

A pure function `buy-box-reasons.ts` ranks the likely reasons for one ticket item from: our offer, the featured offer (the primary winner in `top_offers`, §8.3), the expected price, the competitive price threshold, our channel stock, and open tickets of the same sellable (listing, stock, marketplace health). Amazon does not publish the Featured Offer algorithm, so every reason is labelled **"likely"**. The dialog shows the top 3; the first is stored in `metadata.cause` of the `OPENED` row.

| Ticket | Reason (rank order) | Detected when | Action text | Deep link |
|---|---|---|---|---|
| Not winning | `PRICE_GAP` | Our landed price > winner's landed price + `PRICE_EPSILON` | "Lower your price to €X to match the Buy Box" (X = winner landed − our shipping) | Simulate price, pre-filled with X |
| | `ABOVE_EXPECTED_PRICE` | Valid expected price < our listing price | "Lower your price to €X (Amazon's expected price)" | Simulate price, pre-filled |
| | `FULFILLMENT_GAP` | Winner FBA and we FBM | "The winner ships with FBA; FBA offers win more often" | none (guidance) |
| | `PRIME_GAP` | Winner's Prime tier higher than ours | "The winner has Prime (you don't)" | none (guidance) |
| | `SHIPPING_TIME_GAP` | Winner's max shipping time shorter than ours by ≥ 24 h | "The winner delivers in X days, you in Y days: shorten your handling time" | Product details (Amazon tab) |
| | `SELLER_RATING_GAP` | Winner's feedback rating higher than ours by ≥ 2 points, or 10× our feedback count | "The winner has a stronger seller rating (98% vs 91%)" | none (guidance) |
| | `STOCK` | Out of stock / Low stock ticket open, or channel stock ≤ low stock threshold | "Restock: Amazon prefers offers that can ship" | The stock ticket, or the Stock tab |
| | `LISTING_ISSUE` | A listing blocker / warning / not-searchable ticket open | "Fix the listing issue first" | That ticket |
| | `NO_FEATURED_OFFER` | Reason `NO_FEATURED_OFFER` (nobody holds it) | "No one holds the Buy Box: price at or below €X (competitive price) to qualify" | Simulate price, pre-filled |
| At risk | `ABOVE_EXPECTED_PRICE` | Reason `ABOVE_EXPECTED_PRICE` | "Lower your price to €X to keep the Buy Box" | Simulate price, pre-filled |
| | `COMPETITOR_UNDERCUT` | Reason `COMPETITOR_UNDERCUT` | "A competitor is X% cheaper: lower to €Y to stay within your threshold" (Y = their landed × (1 + threshold) − our shipping) | Simulate price, pre-filled |
| | `FULFILLMENT_GAP` / `PRIME_GAP` / `SHIPPING_TIME_GAP` | Same tests, against the undercutting offer | as above | as above |
| | `STOCK` | as above | as above | as above |
| Ineligible | `PRICE_TOO_HIGH` | Reason `PRICE_TOO_HIGH` | "Your price is above Amazon's competitive limit €X: lower to €X or less" | Simulate price, pre-filled |
| | `ACCOUNT_HEALTH` | Reason `OFFER_NOT_ELIGIBLE` / `NOT_FEATURED_MERCHANT` with an open Marketplace health ticket | "Your account health limits Buy Box eligibility" | The Marketplace health ticket |
| | `STOCK` / `LISTING_ISSUE` | Reason `OFFER_NOT_ELIGIBLE` with those tickets open | as above | as above |
| | `OFFER_NOT_ELIGIBLE` | Reason `OFFER_NOT_ELIGIBLE` with nothing above | "Amazon doesn't let this offer compete (condition, new seller, performance)" | none (guidance) |
| | `NOT_FEATURED_MERCHANT` | Reason `NOT_FEATURED_MERCHANT` | "Your seller account is not a Featured Merchant yet (performance and sales history)" | none (guidance) |
| | `ASIN_NOT_ELIGIBLE` | Reason `ASIN_NOT_ELIGIBLE` | "Amazon shows no Buy Box for this product; nothing to fix in Categra" | none |

- The ladder replaces the current single guidance key (`buy-box-guidance.ts`) in the ticket dialog; the product overview card keeps its guidance and gains the top reason.
- Exact action texts, with params, go into i18n (5 languages). The thresholds (24 h, 2 points, 10×) go on `CONSTANTS.BUY_BOX_REASONS`.

### 7.6 Market history (CAT-3347 / CAT-3348)

New table `tbl_product_buy_box_history`, per account sellable + marketplace (like the status table), kept **90 days** (D17).

| Column | Notes |
|---|---|
| `id`, `account_id`, `product_id`, `variant_id`, `channel_id`, `amazon_marketplace_id` | FKs with ON DELETE CASCADE, like §4.4 |
| `status`, `status_reason` | Our Buy Box status |
| `our_landed_price`, `featured_landed_price`, `lowest_landed_price`, `foep_expected_price` | Prices for the trend chart: ours, the primary winner's and the lowest **competing** price (all from `top_offers`, §8.3), and the expected price. No currency column: it is fixed per marketplace (§8.1). |
| `eligible_offer_count`, `total_offer_count`, `price_rank` | Competitive position: counts of our condition from `offer_counts` (C14), rank (C13) |
| `observed_at` | The evaluation's `data_as_of`; reads, the purge and the index use it, so there is no `created_at` |

- **Written** by `evaluateAndStore` (the single place a status is computed) when the status, reason or any tracked value differs from the sellable's latest history row (literal change). Data `UNKNOWN` evaluations write an `UNKNOWN` row once, so gaps are visible and left out of the win rate (C12).
- **Retention:** the existing daily purge slot in `buy-box-schedule.service.ts` (today it purges the dropped status log) deletes rows older than `BUY_BOX_THRESHOLDS.HISTORY_RETENTION_DAYS = 90` in batches. Index `(account_id, product_id, variant_id, amazon_marketplace_id, observed_at DESC)` + `(observed_at)`.
- **Launch:** the dropped Buy Box log's rows (≈ 90 days of status transitions) are converted into status-only history rows (prices null) before the log is dropped (§9, step 7), so win rate and the eligibility timeline work from day one.
- **Read:** `GET buy-box/history?productId&variantId&channelId&marketplaceId&days=7|30|90`, returning the step series and the derived figures.

| Uses | Figures |
|---|---|
| View competitors dialog (CAT-3347) | Trend chart: our landed vs lowest vs Buy Box price, step lines, 7 / 30 / 90 days |
| Market pricing card (CAT-3348) | Win rate 7 / 30 days (C12; "not enough history" below 7 days), eligibility timeline (Ineligible spans with reason), price rank now vs 7 days ago, eligible competitors now vs 7 days ago |
| CC pricing pulse card (CAT-3348) | Account win rate 7 / 30 days and its change vs the previous window |

**Win rate and rank as events: not done.** A win rate drop is the sum of Buy Box episodes that are already events, so an extra row would repeat them; rank and competitor count are in every development's position line (§7.3). Both stay metrics.

### 7.7 Unauthorized seller (CAT-3355)

**New issue type `UNAUTHORIZED_SELLER`** (Critical, `FIX_LISTINGS`, after `MAIN_IMAGE`, no primary action, C10), one ticket per product + channel + marketplace, one item per sellable (variant), sub type `UNAUTHORIZED_OFFER`.

**In scope:** Amazon sellables whose product channel has `is_listing_protected = true` (D21), published and active (the ticket active-scope rule), with an ASIN in that marketplace.

**Unauthorized offer (D20):** an offer whose seller id is not one of the account's own Amazon seller ids (C11) and not Amazon retail (`CONSTANTS.AMAZON_RETAIL_SELLER_IDS`, per marketplace). Read from:

- `top_offers` of our condition (winners included, §8.3): seller id, price, fulfillment, condition;
- `offer_counts` (all conditions, from listing offers and offer change notifications, §8.1): when the count of offers is higher than our own + visible retail + visible others, the rest are "N other offers (seller not visible)" and count as unauthorized.

| State change | Ticket effect | Events |
|---|---|---|
| Fresh market data shows ≥ 1 unauthorized offer on a protected sellable | Open | `OPENED` (`metadata.sellers`: seller id, price, fulfillment, condition, first seen) |
| The set of unauthorized seller ids changes, at least one left | none | `CHANGED` development: `UNAUTHORIZED_SELLER_JOINED` ("Another unauthorized seller joined (FBM, €18.50)") / `UNAUTHORIZED_SELLER_LEFT` ("1 unauthorized seller left, 1 remains") |
| Fresh data shows none | Cleared | `RESOLVED` `MARKET_CHANGE` ("Unauthorized offers gone") |
| Switch turned off | Cleared at once | `RESOLVED` `NO_LONGER_TRACKED` ("Protection switched off"); no hijack event is written while the switch is off |
| Switch turned on | Evaluated at once | `OPENED` if unauthorized offers exist (the offers already there count) |
| Listing unpublished / inactive / deleted | Cleared | `RESOLVED` `NO_LONGER_TRACKED` |
| Data gap (stale / failed fetch) | Held (C7) | none |

- **Trigger:** every `BUY_BOX_REFRESH` ticket evaluation (polls, `ANY_OFFER_CHANGED`, manual refresh) covers it. `setListingProtection` in `product.service.ts` enqueues a ticket evaluation for that product + channel with a new source `LISTING_PROTECTION`; switching on also requests a Buy Box refresh of the product's ASINs when their market data is older than `FOEP_MAX_AGE_MS`.
- **Ownership:** the hijack ticket owns *who is selling*; the Buy Box ticket owns *who holds the Buy Box*. When an unauthorized seller takes the Buy Box, that is a `WINNER_CHANGED` development (marked unauthorized) on the Buy Box episode, not a second row on the hijack episode.
- **Ticket view:** the shared offers table (§7.4) filtered to the unauthorized offers, with "first seen", plus guidance: "Categra can only alert. Report the seller through Amazon Brand Registry" with a link to Brand Registry's report page (no API exists).
- **Product overview:** on a protected listing, unauthorized offers are marked in the competitor list.

### 7.8 Changes to existing tickets (summary)

| Item | Change |
|---|---|
| Buy Box classifier (`issue-detection.ts#collectBuyBoxGroups`) | Sub type = status reason for all three (C8); data `UNKNOWN` rows use `last_known_status` / `last_known_reason` (C7) |
| Buy Box ticket dialog | Competition card (§7.4), likely reasons + actions (§7.5) |
| Issue types | `UNAUTHORIZED_SELLER` added to `IssueType`, `ISSUE_SEVERITY`, `ISSUE_TYPE_RANK`, `ISSUE_GROUPS` (`FIX_LISTINGS`), CC attention card, AC filters, i18n |

### 7.9 Pricing tickets stay compatible

CAT-3363's outside-change detection is the `PRICE_CHANGED_OUTSIDE_CATEGRA` insight (or the `YOUR_PRICE_CHANGED` development while a Buy Box ticket is open); its anomaly ticket becomes a new issue type in §6.1. CAT-3364's `LOW_MARGIN` ticket also lands in §6.1, and margin drops land as insights. CAT-3365 reads the latest market values. CAT-3366's "Apply suggested price" publishes through the existing price flow, so the fix is attributed (`CATEGRA_ACTION`, direction on the `RESOLVED` row) with no extra work, and it can add an "Apply" button next to the price actions of §7.5. An account-level undercut threshold, if ever needed, would sit with the future pricing limits (min / max) from CAT-3366 (D9 keeps it a constant).

---

## 8. Offer tables: fields kept and removed

Both tables hold the **latest** Amazon facts. The seller offer row is shared by every account of a seller id, and the market offer row by every account in a marketplace. `tbl_product_buy_box_statuses` is per account and already holds each sellable's SKU, ASIN, condition, channel and marketplace; `tbl_product_buy_box_history` (§7.6) holds the time series. So the offer tables keep only facts that Amazon reports and that something reads, today or in this plan.

Each field was checked against today's readers (status evaluator, overview read, refresh planning and schedule, issue-ticket fix inputs, order fee trend) and the plan's readers (§7.3 position and developments, §7.4 competition card, §7.5 reasons, §7.6 history, §7.7 hijack).

### 8.1 `tbl_amazon_market_offers` (one row per marketplace + ASIN + condition)

**Kept**

| Field | Reason |
|---|---|
| `amazon_marketplace_id`, `asin`, `item_condition` | Row identity, joined from the status row. They become the primary key (see `id` below). |
| `top_offers` | The competitor list. Read by the evaluator (lowest competing price, undercut), the competition card (§7.4), the position and developments (§7.3), the price rank (C13), the reasons (§7.5) and the hijack check (§7.7). It now also carries the Buy Box winner (§8.3). |
| `offer_counts` (new JSONB, replaces `summary`) | `[{condition, fulfillmentType, total, eligible}]`, from Amazon's offer counts and Buy Box-eligible counts. It is the source of every offer count (§7.4, §7.6, C14) and of the hidden other-condition offers in §7.7. `top_offers` cannot replace it: the list stops at 20 offers and holds our condition only. |
| `competitive_price_threshold` | Input for Ineligible `PRICE_TOO_HIGH`, the fix inputs, `THRESHOLD_MOVED` (§7.3) and the reasons (§7.5). |
| `competitive_price` (new DECIMAL, moved out of `summary`) | The action price of `NO_FEATURED_OFFER` (§7.5). Today every listing-offers or notification write wipes it, because the `summary` merge replaces the whole `referencePrices` key with nulls. As a column it is written by the competitive summary only. |
| `observed_at` | When the facts were true at Amazon. It stops out-of-order writes (a late notification never overwrites newer data). It also marks a row that holds market data, which replaces `last_source`. |
| `fetched_at` | When we last asked Amazon, also stamped by answers without data. Drives staleness (`STALE_AFTER_MS`), the poll schedule, the manual refresh skip and `data_as_of`. It differs from `observed_at` for notifications and no-data answers, so both stay. |

**Removed**

| Field | Reason | Read instead from |
|---|---|---|
| `id` | Nothing references it, and the natural key is already unique. | Primary key `(amazon_marketplace_id, asin, item_condition)` |
| `currency_code` | One fixed currency per marketplace. | `tbl_amazon_channel_marketplaces.currency`, via the status row's channel + marketplace |
| `total_offer_count` | Sum of `offer_counts`. It is not the length of `top_offers`, which stops at 20. | `offer_counts` |
| `buy_box_eligible_offer_count` | Sum of `offer_counts` eligible counts. | `offer_counts` |
| `lowest_landed_price`, `lowest_landed_price_afn`, `lowest_landed_price_mfn` | Never read. They also include our own offer, while every reader needs the lowest **competing** price, which the evaluator already computes from `top_offers`. | `top_offers` |
| `featured_offers` | Merged into `top_offers` (§8.3). | Flagged winner in `top_offers` |
| `featured_seller_id`, `featured_fulfillment_type`, `featured_landed_price` | Copies of the winner's offer. | Flagged winner in `top_offers` |
| `summary` | Replaced by `offer_counts` + `competitive_price`. Its other parts (list price, sales ranks, was price) are never read and not planned. | – |
| `last_source` | It holds 3 values, but has only 2 uses: a switch in the write (competitive summary writes merge differently), and "this row has market data" in the evaluator. The writer already knows its own source, and `observed_at IS NOT NULL` marks rows with data. | The writer's source parameter; `observed_at` |
| `last_error` | Written and cleared, never read. A missing market row already evaluates as `DATA_INCOMPLETE`, and the schedule retries by `fetched_at`. Error-only rows go with it. | – |
| `createdAt`, `updatedAt` | No reader; every write is raw SQL. | `fetched_at` / `observed_at` |

### 8.2 `tbl_amazon_seller_offers` (one row per seller + marketplace + SKU)

**Kept**

| Field | Reason |
|---|---|
| `seller_partner_id`, `amazon_marketplace_id`, `sku` | Row identity, joined from the status row. They become the primary key. |
| `fulfillment_type` | Our fulfillment. Used to find our offer in notifications, on the overview card and in `FULFILLMENT_GAP` (§7.5). |
| `has_offer` | true / false / null (unknown) separates `UNAVAILABLE` from `DATA_INCOMPLETE`. A null price cannot tell "no offer" from "not known". |
| `listing_price`, `shipping_price`, `landed_price` | Listing price: compared with the expected price (`ABOVE_EXPECTED_PRICE`). Landed price: every price comparison, and history. Shipping: the action prices in §7.5 (target landed − our shipping) and the fix inputs. In Japan, landed ≠ listing + shipping (points), so all three stay. |
| `is_featured_offer` | `WINNING`. It is Amazon's own flag for our offer, and notifications set it even when the market row holds another source's view. |
| `is_featured_merchant` | `NOT_FEATURED_MERCHANT`. |
| `is_buy_box_eligible` | The Ineligible reasons. |
| `prime_eligibility` | Prime tier for the undercut comparison, the overview card and `PRIME_GAP`. |
| `shipping_min_hours`, `shipping_max_hours` | Shipping speed on the overview card, and `SHIPPING_TIME_GAP` (§7.5). |
| `foep_result_status`, `foep_expected_price` | `AT_RISK` `ABOVE_EXPECTED_PRICE`, guidance, `EXPECTED_PRICE_MOVED` (§7.3) and history. |
| `pricing_health_issue`, `pricing_health_at` | `OFFER_NOT_ELIGIBLE` from the pricing health notification, compared with `eligibility_confirmed_at`. |
| `eligibility_confirmed_at` | Ends a pricing health issue once Amazon confirms eligibility again. |
| `fees_price_basis`, `referral_fee`, `fba_pick_and_pack_fee`, `total_fees` | The fee card (referral % = referral ÷ basis) and the order margin trend (total, referral, basis). The basis also triggers a fee refetch when our price moves away from it. |
| `offers_fetched_at`, `foep_fetched_at`, `fees_fetched_at` | One freshness per source: staleness, `data_as_of`, poll schedule, manual refresh, and the refetch decisions. `fees_fetched_at` is also the "has fees" filter of the order trend. |
| `last_error` | Failures per source. The `OFFERS` entry gives `FETCH_FAILED`, and each source clears its own entry. |

**Removed**

| Field | Reason | Read instead from |
|---|---|---|
| `id` | Only used as an "is there a row" check, which the key does as well. | Primary key `(seller_partner_id, amazon_marketplace_id, sku)`; `so.sku IS NOT NULL` |
| `asin` | Copy of the status row's ASIN for the same seller + marketplace + SKU. It is even null on rows that the fee, expected price or error writes create before listing offers arrive. The two ASIN lookups (offer change and pricing health notifications) find the SKUs through the status table, which already has the `(seller_partner_id, amazon_marketplace_id, asin)` index. | `tbl_product_buy_box_statuses.asin` |
| `item_condition` | Same copy. Only the offer change lookup uses it. | `tbl_product_buy_box_statuses.item_condition` |
| `currency_code` | One fixed currency per marketplace. | `tbl_amazon_channel_marketplaces.currency` |
| `other_fees` | Always total − referral − pick and pack (that is how it is computed today). | Computed in the read |
| `fees_details` | Raw fee list, never read. | – |
| `foep_details` | The competing and current featured offers from the expected price call. Never read; the winner's full offer is in the market `top_offers`. | Market `top_offers` |
| `pricing_health_details` | Raw notification body, never read. The issue type and time stay. | – |
| `createdAt`, `updatedAt` | No reader. | The `*_fetched_at` columns |

### 8.3 Write and read changes

- **Winner in `top_offers`.** On every market write, each featured offer (the competitive summary's featured offers, or the listing offer flagged as Buy Box winner) is flagged `isFeaturedOffer = true` in `top_offers`. When it is not in the list (same seller id + fulfillment), it is appended, so the list can hold `TOP_OFFERS_LIMIT` offers plus the winners. When Amazon gives only a Buy Box price without a seller, the appended entry has that price and a null seller id. The **primary winner** is the flagged entry with the highest segment weight, or the first flagged entry when there are no segments. An appended winner is priced above the 20 lowest offers, so the lowest competing price does not change.
- **`offer_counts`** is written by listing offers and offer change notifications. The competitive summary has no counts and keeps the previous value.
- **`competitive_price`** is written by the competitive summary only; the other writes keep it.
- **Currency** comes from the account's channel marketplace in every read (overview, fix inputs, competition card, history).
- **Seller rows by ASIN:** the two notification writes select the SKUs from `tbl_product_buy_box_statuses` (seller + marketplace + ASIN, plus condition for offer changes), then update the seller rows by SKU.
- **Evaluator:** "seller row exists" = joined `sku`; "market data exists" = `observed_at` set; the winner comes from the primary flagged entry of `top_offers`.

### 8.4 Migration (§9 steps 0 and 11)

1. **Step 0:** add `offer_counts` and `competitive_price`. Backfill them from `summary`, and append the `featured_offers` entries that are missing from `top_offers`, flagged as winners.
2. **Step 0:** switch the api reads and writes (§8.3).
3. **Step 11**, once step 0 is live: drop the removed columns. Replace both `id` columns with the natural primary keys (the existing unique indexes become the keys), drop `idx_amazon_seller_offers_asin`, and set `timestamps: false` on both entities.
---

## 9. Execution steps

The steps are in build order. Each step says which repos it touches and what it depends on. Before a step starts, the choices it uses (§1.2) must be confirmed. Track **W** (webapp) runs in parallel with the api steps once its dependencies are in place.

| Ticket | Delivered by |
|---|---|
| Offer tables cleanup (§8) | 0, 11 |
| Catalog activity section (root) | 1, 2, 4, 7, 8, 10, 11, W5 |
| CAT-3346 | 4, 9, W1, W2, W5 |
| CAT-3345 | 3, 9, W2 |
| CAT-3347 | 3, 4, 9, W3 |
| CAT-3348 | 3, 9, W3 |
| CAT-3355 | 5, W4 |

### Phase A: foundation (no new features; only the overview offer count changes, C14)

**0. Offer tables: new shape** (db-migrations + api, no dependency; uses C14)
- Migration: add `offer_counts` and `competitive_price` to `tbl_amazon_market_offers`, backfill them from `summary`, and append the `featured_offers` entries missing from `top_offers` as flagged winners (§8.4).
- api writes (§8.3): the winner merge into `top_offers`; `offer_counts` from listing offers and offer change notifications; `competitive_price` from the competitive summary only; the removed columns of both tables (§8.1, §8.2) are no longer written.
- api reads (§8.3):
  - Currency from `tbl_amazon_channel_marketplaces`.
  - The winner from the primary flagged entry of `top_offers`.
  - Offer counts from `offer_counts`, for our condition (C14).
  - `other_fees` computed from the total.
  - Evaluator markers: joined `sku` for the seller row, `observed_at` for market data.
  - Seller rows found by ASIN through `tbl_product_buy_box_statuses`.
- Before step 3, so the history writes and the §7 reads are built on the new shape. The removed columns are dropped in step 11.

**1. Schema** (db-migrations, no dependency)
- Create `tbl_catalog_events` (monthly partitions + indexes §4.3, FKs + cascades §4.4).
- Create `tbl_product_buy_box_history` (§7.6).
- Add `last_known_status` / `last_known_reason` to `tbl_product_buy_box_statuses` (C7), backfilled from the current status where it is not a data `UNKNOWN`.
- No migration for the protection switch: `tbl_product_channels.is_listing_protected` exists (D21).

**2. Events writer** (api, after 1)
- Entity `CatalogEvent`, constants in `CONSTANTS.CATALOG_EVENTS` (phases, causes, development codes and their order, `MIN_PRICE_MOVE_PCT`, retention, insight severity, related issue types).
- `CatalogEventsService.record(rows)`: the single bulk writer, applying the literal-change rule (§4.2) inside the caller's transaction. Nothing calls it yet.
- Partition maintenance cron: create next month's partition, drop partitions older than retention.
- Product merge: re-point `tbl_catalog_events` rows and rebuild their `ticket_key` before the delete.

**3. Buy Box evaluation changes** (api, after 0 and 1; uses C7, C8, C12, C13, C14)
- `last_known_*` written in `evaluateAndStore`; the ticket classifier holds on a data `UNKNOWN` (C7, §7.2).
- Sub type = status reason for all three Buy Box tickets (C8). It must go live **before step 4**: the first evaluation swaps the items of every open At risk / Not winning ticket (sub type is part of the item identity), and that one-time swap must not produce events.
- Market history writes in `evaluateAndStore` (literal change), the purge after `HISTORY_RETENTION_DAYS`, and the product merge re-point for `tbl_product_buy_box_history` (§7.6). Its values come from the new offer shape (§8.3): the winner and the lowest competing price from `top_offers`, the counts from `offer_counts` (C14), and no currency column.
- The old Buy Box status log keeps being written until step 10.

### Phase B: events go live

**4. Issue rows + Buy Box developments** (api, after 2 and 3; uses C1, C2, C9)
- Issue-ticket evaluator: write `ISSUE` rows (always with the ticket's `ticket_key`) from the existing item diff, in the same transaction as the ticket write. A variant whose item is replaced by another sub type of the same ticket is one `CHANGED` row, not `RESOLVED` + `OPENED`.
- Set `resolution_cause` from the evaluation run's trigger + the superseding check, and capture the fix direction on the `RESOLVED` row (§5.5).
- Buy Box: `metadata.cause` / `position` on `OPENED` rows, and the developments of §7.3 on open episodes (C9).
- From here on, new transitions are recorded. Remember the go-live time: step 7 converts history only up to it.

**5. Unauthorized seller** (api, after 4; uses C10, C11)
- `UNAUTHORIZED_SELLER` in the enums, severity, rank and groups (C10).
- `collectUnauthorizedSellerGroups` in `issue-detection.ts` (protected scope + market data, §7.7), `CONSTANTS.AMAZON_RETAIL_SELLER_IDS`, own seller ids from all the account's Amazon channels (C11).
- Its developments (sellers joining / leaving) through the step 4 writer.
- Reads the unauthorized offers from `top_offers` (winners included) and the hidden other-condition offers from `offer_counts` across all conditions (§8.1, §7.7).
- `LISTING_PROTECTION` ticket source enqueued by `setListingProtection` (+ a Buy Box refresh when the market data is stale).

**6. Insight detector** (api, after 4; uses C5)
- `PRICE_CHANGED_OUTSIDE_CATEGRA` checked against the price sync baseline, skipped while a related ticket is open (§6.2).
- Socket `CATALOG_EVENTS_CREATED` after insight writes (debounced per account).

**7. Launch conversion** (db-migrations, after 4 is live)

Converts the old logs (D15) into rows with `metadata.migrated = true` and a `ticket_key` built from the row's product / channel / marketplace / issue type. It reads only log rows from before the step 4 go-live time, so no transition is recorded twice. It skips rows whose account / channel / product / variant no longer exists (FKs, §4.4).
- **Buy Box log** → events per sellable + marketplace:
  - Entering `NOT_WINNING` / `AT_RISK` / `INELIGIBLE` = `OPENED` of `BUY_BOX_NOT_WINNING` / `BUY_BOX_AT_RISK` / `BUY_BOX_INELIGIBLE`, with the status reason as `reason`.
  - Leaving it = `RESOLVED` (direction from / to status, cause empty, shown as "Resolved").
  - A move to a superseding type = `RESOLVED` `ESCALATED` + a new `OPENED`.
  - The same rows also become status-only market history rows (§7.6), older than the live rows from step 3.
- **Channel status log**:
  - `CONNECTION` = `CONNECTION` episodes.
  - `AMAZON_ACCOUNT_STATUS` / `SHOPIFY_STORE_STATUS` without a marketplace = `ACCOUNT_HEALTH` episodes.
  - Marketplace account status / AHR / metric / policy changes = one `MARKETPLACE_HEALTH` episode per marketplace: `OPENED` at the first bad signal, `CHANGED` when the failing set changes, `RESOLVED` when all are good.
- **Other issue types** → ticket-level episodes from `tbl_issue_ticket_events` (CREATED / REAPPEARED → `OPENED`, CLEARED → `RESOLVED`, no variant detail). The `BUY_BOX_*`, `CONNECTION`, `ACCOUNT_HEALTH` and `MARKETPLACE_HEALTH` types are skipped there, because the two logs above cover them per variant / per signal.
- **Episodes still open at the end of the conversion:**
  - When their `ticket_key` exists in `tbl_issue_tickets`, they stay open, so the action button works and live rows from step 4 continue the episode.
  - Otherwise they are closed at the conversion time with `NO_LONGER_TRACKED`.

### Phase C: read APIs

**8. Feed API** (api, after 4; uses C1, C4, C5)
- `catalog-events` controller (not under command-center), respecting channel access:
  - `POST feed`: summary + display rows, with a cursor.
  - `POST feed/group`: a group's expansion, also an episode's developments.
  - `GET products`: the smart filter search (§5.3).

**9. Buy Box read APIs** (api; uses C12, C13)
- Competition read + `GET issue-tickets/:ticketKey/competition` (§7.4), on the new offer shape (after 0): counts of our condition from `offer_counts` (C14), the winner from `top_offers`, currency from the channel marketplace.
- `buy-box-reasons.ts` reason ladder + `CONSTANTS.BUY_BOX_REASONS`, returned with the Buy Box ticket detail (§7.5). After 0 and 3: the winner's full offer comes from `top_offers`, and the `NO_FEATURED_OFFER` price from `competitive_price`.
- `GET buy-box/history`: trend, win rate, price rank and competitor count (§7.6). After 3.

### Phase D: cleanup

**10. Remove old writers** (api, after 7)
- Remove the Buy Box status log writes and purge, the channel status event writer and its callers' calls, and the product-merge `UPDATE` on the old Buy Box log.
- Remove the health tickets' "recovering" state (the lateral in `issue-tickets.sql.ts` / `issue-tickets.service.ts` and the webapp code that renders it) and the unused status-events endpoint (D16).

**11. Drop old logs and offer columns** (db-migrations + api)
- After 10 is live: drop `tbl_product_buy_box_status_events` and `tbl_channel_status_events`.
- After 0 is live: drop the removed columns of `tbl_amazon_market_offers` and `tbl_amazon_seller_offers` (§8.1, §8.2). Replace both `id` columns with the natural primary keys (the existing unique indexes become the keys) and drop `idx_amazon_seller_offers_asin`. In the api, remove the dropped fields from both entities and set `timestamps: false` (§8.4).

### Track W: webapp

Each step adds its URL builders to `lib/api.ts` and its i18n keys (5 languages, with params, no AI-generated copy).

| Step | Work | After |
|---|---|---|
| W1 | Shared `components/buy-box/competitor-offers-table.tsx`, extracted from `viewCompetitorsDialog.tsx` (no behaviour change). | none |
| W2 | AC Buy Box ticket dialog: Competition card (§7.4) + Likely reasons card (§7.5). | W1, 9 |
| W3 | Trend chart in View competitors; win rate, eligibility timeline, rank and competitor count in the market pricing card; account win rate in the CC pricing pulse card (§7.6). | 9 |
| W4 | `UNAUTHORIZED_SELLER` card, dialog (unauthorized offers + Brand Registry guidance), filters and CC attention card entry; unauthorized marks in the competitor list of protected listings (§7.7). | W1, 5 |
| W5 | `catalog-activity-section.tsx` below `NextActionsSection` in `command-center/main.tsx`: its own period selector (presets + custom range), the product tree filter, the episode timeline expansion, and a saved state key in `CONSTANTS.USER_SAVED_STATE_KEYS`. AC: new `ticketKeys` URL filter + highlight for the action button. Release after step 7, so the feed opens with history. | 7, 8 |

---

## 10. Phase 2 proposal (not in V1, needs confirmation)

- **Estimated impact per episode:** for OUT_OF_STOCK, BUY_BOX_NOT_WINNING, AMAZON_LISTING_BLOCKER and AMAZON_NOT_SEARCHABLE, estimated lost sales ≈ the SKU's average daily units in the 30 days before the episode × days broken × average selling price. The summary strip then reads "~€1,240 at risk this week". This is the most seller-relevant number, but it needs order history per SKU and a clearly labelled "estimate".
- **AC ticket "History" strip** (§5.6).
- **Notifications** of CAT-3346 / 3347 / 3355 (D23): they can hook on the `OPENED` / development rows, with the "max 1 per SKU per day" throttle as a lookup in the same table.
- **Authorized reseller allowlist** for protected listings (today any third-party seller counts, D20).
- **Sales signals** (excluded from V1 by D3) arrive as new `INSIGHT` event types; **failed operations** arrive as new `ISSUE` types. Neither needs a schema change.
