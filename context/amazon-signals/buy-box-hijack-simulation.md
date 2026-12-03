# Buy Box, Hijacking and Catalog Activity: Simulation Plan

Source of truth for behaviour: `buy-box-hijack-catalog-activity-covered.md` (same folder). Scenario IDs below reference its sections (§1 Catalog activity, §2 Buy Box, §3 Hijack).

---

## 1. Objective

- Staging has no competing offers, so no Buy Box / hijack ticket, competition update or catalog event ever appears.
- This plan gives a repeatable way to put real staging SKUs into each market situation, run the **real** evaluation chain, and record *expected vs current* per behaviour.
- After a session, everything is restored exactly to the pre-run state (§6).

**Decisions behind this plan**
- Real published staging SKUs, never synthetic products.
- Two injection modes: **fact injection** (precise, every field) and **notification replay** (real intake → worker → handler, to see the immediate notification behaviour).
- No guard against real Amazon data overwriting fake facts during a session; the risk is documented (§3.4) and a scenario is re-run when it hits.
- Time-based behaviour (win rate, periods, trend windows) uses **backdated, tracked rows**.
- Only Buy Box, hijack, the outside-price insight and the Catalog activity section are covered in depth; the other issue types get a smoke check (§5.12).

---

## 2. How the real flow works (what we inject into)

```
Amazon poll (6h) ─┐                                   ┌─► tbl_product_buy_box_statuses (status, reason, last_known_*)
ANY_OFFER_CHANGED ┼─► tbl_amazon_seller_offers  ─┐    │
PRICING_HEALTH  ──┘   tbl_amazon_market_offers  ─┴─► evaluateAndStore ─┼─► tbl_product_buy_box_history (90d)
                                                                       │
                       (refresh job only) triggerIssueTickets ─► issue-ticket-evaluation queue (10s debounce)
                                                                       │
                                     IssueTicketEvaluator ─► tbl_issue_tickets / _items / _events
                                                          └► IssueEventsService ─► tbl_catalog_events (+ socket)
```

- **Status is computed only from stored facts.** `evaluateBuyBoxStatus` (`buy-box-status.evaluator.ts`) reads the seller offer row `(seller, marketplace, sku)` and the market offer row `(marketplace, asin, condition)`. Writing those two rows fully controls the status.
- **Hijack** reads the same market offer row (`top_offers`, `offer_counts`) against the account's own seller ids and the retail dataset (`AMAZON_RETAIL_SELLER_IDS`).
- **Resolution cause** for Buy Box tickets is decided in `IssueEventsService.resolutionCause`: superseding open ticket → *Escalated*; source `SCOPE_REMOVED` / `LISTING_PROTECTION` or out of scope → *No longer tracked*; status UNKNOWN/UNAVAILABLE → *No longer tracked*; source `BUY_BOX_REFRESH` with our landed price moved → *Fixed in Categra* if listing price equals Categra's published price, otherwise *Changed on Amazon*; otherwise *Market change*.
- **Outside-price insight** is written immediately by `CatalogInsightsService.recordListingPriceChanges` when a stored listing price moves (listing-offers save or ANY_OFFER_CHANGED), with no evaluation needed.

### 2.1 Gaps found while designing (verify them first)

| # | Finding | Effect on testing |
|---|---|---|
| G1 | After a Buy Box refresh, `triggerIssueTickets` enqueues only `BUY_BOX_ISSUE_TYPES` (At risk / Not winning / Ineligible). `UNAUTHORIZED_SELLER` is re-evaluated only by the protection toggle, the daily `0 1 * * *` sweep or an all-types trigger. | Hijack *seller joined / left / gone* after new market data may lag up to ~24h. Scenarios HJ-03..HJ-05 expect "on the next evaluation"; record what really happens with the real trigger, then run the simulation's explicit hijack evaluation. |
| G2 | The notification handler updates status + history immediately but does **not** enqueue the ticket evaluation. Tickets and catalog events move only when the debounced follow-up refresh (`NOTIFICATION_DEBOUNCE_MS` = 5 min, source FOEP, `force: true`) finishes. That follow-up **calls Amazon for real** and overwrites `foep_*` on the seller offer. | Notification scenarios (§5.4) have a "T+0" check and a "T+5–6 min" check. An expected-price fact injected earlier is replaced by the real one. |

---

## 3. Simulation toolkit (to be built in the follow-up task)

### 3.1 Placement and guard
- New dev-only controller `buy-box-simulation` under `modules/app/catalog/products/listings/buy-box/simulation/`. It uses the same guard as `amazon-notifications/simulate/product-type-change`: it returns **404 when `NODE_ENV` is production**, plus `JwtAuthGuard`. Every subject must belong to `req.user`'s account.
- All writes go through the existing services (`BuyBoxStoreService.evaluateAndStore`, `IssueTicketEvaluatorService.evaluateScope`, `AmazonNotificationIntakeService.accept`). No logic is duplicated.

### 3.2 Endpoints

| Endpoint | Purpose |
|---|---|
| `POST /buy-box-simulation/sessions` | Body `{ subjects: [{ productId, variantId, channelId, amazonMarketplaceId }] }`. Validates each subject (published, has a status row, ASIN, seller id). Takes the snapshot (§6.1). Returns `sessionId`, and per subject: sku, asin, condition, sellerPartnerId, **Categra published price**, current listing/landed price, currency, own seller ids, subscription id for ANY_OFFER_CHANGED / PRICING_HEALTH. Also returns the full snapshot JSON as an offline backup. |
| `POST /buy-box-simulation/sessions/:id/facts` | Body `{ subject, seller?: {...}, market?: {...}, status?: { isPublished?, isBuyable? }, evaluate: true, tickets: 'buy-box' \| 'hijack' \| 'both' \| 'none', source?: 'BUY_BOX_REFRESH' }`. Upserts the given fact fields (unspecified fields keep their value; timestamps default to `NOW()`, or use `ageHours` for stale data). Then runs `evaluateAndStore` and, when asked, `evaluateScope` **synchronously** with the given source (default `BUY_BOX_REFRESH`, so the market-cause logic is exercised). Response = the state dump (below). |
| `POST /buy-box-simulation/sessions/:id/notification` | Body `{ subject, type: 'ANY_OFFER_CHANGED' \| 'PRICING_HEALTH', offers?: [...], summary?: {...}, issueType?: 'BuyBoxDisqualification', observedAt? }`. Builds a real SQS envelope (unique `NotificationId`, the seller's real subscription id, legacy offer shape, see §4.3) and passes it to `AmazonNotificationIntakeService.accept`, so dedupe → lane queue → worker → `BuyBoxNotificationHandler` all run for real. Returns the delivery id. |
| `POST /buy-box-simulation/sessions/:id/backdate` | Body `{ subject, history?: [{ status, statusReason, prices..., observedAt }], events?: [{ eventType, phase, ticketKey?, reason?, resolutionCause?, metadata?, occurredAt }] }`. Inserts rows with past timestamps. History ids are tracked in the session; catalog events also carry `metadata.simulationSessionId`. |
| `POST /buy-box-simulation/sessions/:id/evaluate` | Runs `evaluateScope` for the subjects with chosen issue types and source (e.g. `UNAUTHORIZED_SELLER` + `BUY_BOX_REFRESH` for G1, `LISTING_PROTECTION`, `SCOPE_REMOVED`). |
| `GET /buy-box-simulation/sessions/:id/state` | Per subject: seller + market fact rows, status row (status, reason, `status_since`, `last_known_*`) plus data as-of (computed from the fact rows), open tickets + items (sub type), catalog event rows since session start (phase, reason, from/to, cause, metadata), history rows since session start. This is what testers copy into **Current**. |
| `POST /buy-box-simulation/sessions/:id/restore` | Restores the snapshot and deletes the session's rows (§6.2). Idempotent. |

### 3.3 Session storage
- Redis key `buy-box-simulation:session:<id>` (7-day TTL). It holds the snapshot, the session start time, tracked inserted ids and the subject list.
- The create response also returns the snapshot JSON. If Redis loses the key, `restore` accepts the JSON in the body.

### 3.4 Risk: real data overwrites (accepted, no guard)
| Source | When | Mitigation |
|---|---|---|
| Notification follow-up FOEP fetch | 5 min after any replayed notification | Expected-price scenarios use fact injection only; notification scenarios check expected price only after T+6 min. |
| Real ANY_OFFER_CHANGED / PRICING_HEALTH for the ASIN | Any time | Pick quiet ASINs (§3.5); if `state` shows unknown market rows, re-run the scenario. |
| Scheduled poll (`15 * * * *`, due after 6h) | Only for SKUs whose `offers_fetched_at` / `fetched_at` are older than 6h | Injected facts get `NOW()`, so they are not due; run each session in < 6h. |
| Manual refresh on product overview | User click (skips Amazon if data < 10 min old) | Don't click *Refresh* during a session. |
| `reconcileBuyBoxStatuses` (`40 2 * * *`) | Nightly | Don't keep sessions open overnight. |
| `expireStale` (hourly) | Facts older than 24h | Same as above. |

### 3.5 Subject selection checklist
- Published, active Amazon listing with an ASIN, a `tbl_product_buy_box_statuses` row with `seller_partner_id`, and a `tbl_amazon_seller_offers` row.
- Categra published price known (the session response shows it), so "Categra" vs "outside" prices can be built on purpose.
- Few or no real competitors (quiet ASIN).
- For cumulative rows and the product filter: one **parent with ≥ 3 variants** on the same marketplace, plus 1–2 standalone products.
- For escalation to Missing price / Out of stock: if possible a SKU that **already** has an open Out of stock or Missing price ticket. Never change real stock or price in Categra to create one: that publishes to Amazon.
- A second marketplace of the same channel, for the marketplace filter.

---

## 4. Fact recipes

### 4.1 Seller offer (`tbl_amazon_seller_offers`) and status row

| Target status / reason | Facts to inject (everything else realistic and fresh) |
|---|---|
| `WINNING / FEATURED_OFFER_HELD` | `has_offer=true`, `listing_price=L`, `landed_price=L`, `is_featured_offer=true`; no fresh FOEP below L; no same-or-better Prime competitor below `L × 0.99 − 0.01`. |
| `AT_RISK / ABOVE_EXPECTED_PRICE` | Winning + `foep_result_status='VALID_FOEP'`, `foep_expected_price < L`, `foep_fetched_at` < 24h old. |
| `AT_RISK / COMPETITOR_UNDERCUT` | Winning + one competitor in `top_offers` with landed `< L × 0.99 − 0.01` and Prime rank ≥ ours (NONE 0 < REGIONAL 1 < NATIONAL 2). |
| `NOT_WINNING / ANOTHER_OFFER_FEATURED` | `is_featured_offer=false`, a competitor with `isFeaturedOffer=true`, no ineligibility facts. |
| `NOT_WINNING / NO_FEATURED_OFFER` | `is_featured_offer=false`, no offer featured. |
| `INELIGIBLE / PRICE_TOO_HIGH` | Not featured + either `pricing_health_issue` set with `pricing_health_at` newer than `eligibility_confirmed_at` (or that one null), **or** `landed > competitive_price_threshold` with `is_buy_box_eligible=false` / `is_featured_merchant=false`. |
| `INELIGIBLE / OFFER_NOT_ELIGIBLE` | Not featured, `is_buy_box_eligible=false` (or FOEP `OFFER_NOT_ELIGIBLE`), landed under the threshold. |
| `INELIGIBLE / NOT_FEATURED_MERCHANT` | Not featured, `is_featured_merchant=false`, eligible otherwise. |
| `INELIGIBLE / ASIN_NOT_ELIGIBLE` | `foep_result_status='ASIN_NOT_ELIGIBLE'`. |
| `UNAVAILABLE / NO_PRICE` | `has_offer=false` or `landed_price=null` (complete response). |
| `UNAVAILABLE / NOT_BUYABLE` | Status row `is_buyable=false`. |
| `UNKNOWN / FETCH_PENDING` | `offers_fetched_at=null`, no `last_error`. |
| `UNKNOWN / FETCH_FAILED` | `offers_fetched_at=null`, `last_error.OFFERS.at` set. |
| `UNKNOWN / DATA_INCOMPLETE` | `has_offer=null`, or no market row. |
| `UNKNOWN / DATA_STALE` | `offers_fetched_at` (or market `fetched_at`) 25h ago (`ageHours: 25`). |
| `UNKNOWN / NOT_PUBLISHED` | Status row `is_published=false`. |

Precedence (first match wins): not published → data gap → no price / not buyable → ineligible (only when we are **not** featured) → at risk / winning → not winning.

### 4.2 Market offer (`tbl_amazon_market_offers`)
- `item_condition` must equal the status row's condition (usually `New`); `asin` must match.
- `top_offers` items follow `OfferSnapshot`: `{ sellerId, condition, fulfillmentType: 'AFN'|'MFN', listingPrice:{amount,currency}, shippingPrice, landedPrice, primeEligibility: 'NATIONAL'|'REGIONAL'|'NONE', isFeaturedOffer, isFeaturedMerchant, shippingTime:{minHours,maxHours}, sellerFeedback:{ratingPct,count} }`.
- `offer_counts`: `[{ condition, fulfillmentType, total, eligible }]`. If `total` across conditions is higher than the listed offers, that becomes *N other offers (seller not visible)*.
- `competitive_price_threshold` drives PRICE_TOO_HIGH and THRESHOLD_MOVED.
- Use fake seller ids like `SIMSELLER01..09` (never real ids), plus one real Amazon retail id from `amazonRetailSellers` for the retail-ignore checks.

### 4.3 Notification envelopes (replay mode)
- `ANY_OFFER_CHANGED`: `Payload.AnyOfferChangedNotification` with `SellerId`, `OfferChangeTrigger { MarketplaceId, ASIN, ItemCondition, TimeOfOfferChange, OfferChangeType }`, `Summary { NumberOfOffers, NumberOfBuyBoxEligibleOffers, BuyBoxPrices, CompetitivePriceThreshold }`, `Offers[] { SellerId, ListingPrice, Shipping, IsFulfilledByAmazon, PrimeInformation, IsBuyBoxWinner, IsFeaturedMerchant, ShippingTime, SellerFeedbackRating }`.
- `TimeOfOfferChange` must be newer than the stored market `observed_at`, otherwise the handler ignores it as `stale_or_duplicate_offer_change` (also worth one scenario).
- `PRICING_HEALTH`: `payload { sellerId, issueType, offerChangeTrigger { marketplaceId, asin, itemCondition, timeOfOfferChange }, merchantOffer { condition, fulfillmentType } }`.

---

## 5. Scenarios

How to use: run the steps, call `GET …/state` (and check the UI where named), and fill **Current** with what you saw. "Eval" means the facts endpoint with `evaluate: true, tickets: 'both'` unless stated.

### 5.1 Buy Box statuses and tickets (§2.1 CAT-3346)

| ID | Scenario | Steps | Expected | Current |
|---|---|---|---|---|
| BB-01 | Baseline Winning | Inject WINNING facts, eval. | Status WINNING; no Buy Box ticket; a history row (if values changed). | |
| BB-02 | Winning → At risk (expected price) | From BB-01, inject fresh FOEP below L, eval. | `BUY_BOX_AT_RISK` (High) opens, sub type `ABOVE_EXPECTED_PRICE`; OPENED catalog event with `metadata.cause.expectedPrice` + `position`; `occurred_at` = `status_since`. | |
| BB-03 | Winning → At risk (undercut) | From BB-01, add a competitor with landed `L × 0.97`, same Prime, eval. | At risk opens with sub type `COMPETITOR_UNDERCUT`; `cause.undercut` = that offer, `cause.gap` set. | |
| BB-04 | Undercut by a lower Prime tier only | Ours NATIONAL; competitor NONE at `L × 0.9`, eval. | Stays WINNING (no ticket). | |
| BB-05 | Undercut below the 1% threshold | Competitor at `L × 0.995`, eval. | Stays WINNING. | |
| BB-06 | At risk → Not winning | From BB-02, set `is_featured_offer=false`, competitor featured, eval. | At risk RESOLVED with cause *Escalated* (`metadata.escalatedTo=BUY_BOX_NOT_WINNING`); Not winning (Critical) OPENED with `cause.winner` + `cause.gap`; one ticket per SKU. | |
| BB-07 | Winning → Not winning directly | From BB-01 → NOT_WINNING facts. | Not winning opens; no At risk episode. | |
| BB-08 | Any → Ineligible | From BB-06, inject PRICE_TOO_HIGH facts. | Not winning resolved *Escalated*; `BUY_BOX_INELIGIBLE` opens with sub type `PRICE_TOO_HIGH` and `cause.threshold`, `cause.ourLanded`. | |
| BB-09 | Not winning → At risk | From Not winning, make us featured + undercut. | Not winning resolved (not escalated: *Market change* / price cause); At risk opens. | |
| BB-10 | Ineligible → Not winning | From BB-08, clear ineligibility, keep a rival featured. | Ineligible resolved; Not winning opens. | |
| BB-11 | Reason change in the same status | Ineligible `OFFER_NOT_ELIGIBLE` → `NOT_FEATURED_MERCHANT`. | Same ticket stays open; item sub type updated; CHANGED row with `reason` = new sub type. | |
| BB-12 | Back to Winning: fixed in Categra | Open At risk; set listing/landed = **Categra published price** (cheaper than rival), featured, eval with source `BUY_BOX_REFRESH`. | Ticket cleared; RESOLVED cause `CATEGRA_ACTION`. | |
| BB-13 | Back to Winning: changed on Amazon | Same, but with a price ≠ published price. | RESOLVED cause `CHANNEL_CHANGE`. | |
| BB-14 | Back to Winning: market change | Keep our price; remove the undercutting competitor. | RESOLVED cause `MARKET_CHANGE`. | |
| BB-15 | Data gap holds the ticket | Open Not winning; inject each of FETCH_PENDING, FETCH_FAILED, DATA_INCOMPLETE, DATA_STALE (one at a time), eval. | Status UNKNOWN; `last_known_*` keeps NOT_WINNING; ticket **not** cleared or changed; no new ticket; no catalog row. | |
| BB-16 | Data gap, no open ticket | From Winning, inject DATA_STALE. | No ticket opens. | |
| BB-17 | Listing unpublished | Open ticket; `status.isPublished=false`, eval with source `SCOPE_REMOVED` (fact-level). Optional real path in §5.13. | Ticket cleared; RESOLVED cause `NO_LONGER_TRACKED`. | |
| BB-18 | No price, Missing price / OOS open | On a SKU with an open OOS/Missing price ticket: open Buy Box ticket, then NO_PRICE facts. | Buy Box ticket resolved *Escalated*. | |
| BB-19 | No price, nothing else open | NO_PRICE facts on a normal SKU with an open ticket. | Resolved *No longer tracked*. | |
| BB-20 | Not buyable | `status.isBuyable=false`. | Same as BB-19 (UNAVAILABLE / NOT_BUYABLE). | |
| BB-21 | Same state twice | Re-run the last facts call unchanged. | No new catalog row, no new history row, ticket unchanged. | |

### 5.2 Competition developments (§2.1)

All start from an open ticket of the named type, then change only the listed market facts.

| ID | Ticket | Change | Expected | Current |
|---|---|---|---|---|
| DV-01 | Not winning | Featured seller A → B | CHANGED `WINNER_CHANGED` with the new offer. | |
| DV-02 | Not winning | Winner is a non-own, non-retail seller on a protected listing | `WINNER_CHANGED` with `unauthorized=true` on the **Buy Box** episode, not on the hijack episode. | |
| DV-03 | Not winning | New seller joins (any price) | `NEW_COMPETITOR`. | |
| DV-04 | At risk | New seller joins above `L × 1.01`, or at a lower Prime tier | Nothing recorded. | |
| DV-05 | At risk / Not winning | Lowest competing drops ≥ 1% | `NEW_LOWEST_OFFER` (from, to). | |
| DV-06 | Same | Lowest drops 0.5% | Nothing. | |
| DV-07 | At risk (ABOVE_EXPECTED_PRICE) / Not winning | FOEP moves ≥ 1% | `EXPECTED_PRICE_MOVED`. | |
| DV-08 | At risk (COMPETITOR_UNDERCUT) | FOEP moves | Not recorded (not relevant). | |
| DV-09 | Not winning | Same winner, price moves ≥ 1% | `FEATURED_PRICE_MOVED`. | |
| DV-10 | Ineligible PRICE_TOO_HIGH | Threshold moves ≥ 1% | `THRESHOLD_MOVED`. | |
| DV-11 | Ineligible PRICE_TOO_HIGH | Cheaper competitor joins | Nothing (ineligible ignores competitor moves). | |
| DV-12 | At risk / Not winning / PRICE_TOO_HIGH | Our price changes to the Categra published price | `YOUR_PRICE_CHANGED` with `byCategra=true`; **no** outside-price insight. | |
| DV-13 | Same | Our price changes to another value | `YOUR_PRICE_CHANGED` with `byCategra=false`; **no** separate insight. | |
| DV-14 | Not winning | A competitor leaves | `COMPETITOR_LEFT` with the eligible count. | |
| DV-15 | At risk | The undercutting (lowest) seller leaves | `COMPETITOR_LEFT` (and the ticket resolves if no undercut remains). | |
| DV-16 | Any | Several moves in one evaluation | **One** CHANGED row; `metadata.developments` lists all of them; `reason` = first code. | |
| DV-17 | Any | Each CHANGED row | `metadata.position` has Buy Box price, lowest, our price, rank of N (shown as the position line in the UI). | |
| DV-18 | Any | Development while the data is held (UNKNOWN) | Nothing recorded. | |

### 5.3 Competition card and likely reasons (§2.1, §2.2 CAT-3345)

| ID | Scenario | Steps | Expected | Current |
|---|---|---|---|---|
| RS-01 | Not winning: price gap first | Rival featured at landed W < ours. | Reason 1 `PRICE_GAP` "Lower your price to €X"; the link opens product overview with **Simulate price** pre-filled with X. | |
| RS-02 | Not winning ladder order | Add a fresh FOEP below ours, rival AFN vs our MFN, rival Prime vs none, shipping gap ≥ 24h, rating gap ≥ 2 pts. | Only the top 3 shown, in ladder order: price gap → above expected → fulfillment / Prime / shipping / rating; each labelled "likely". | |
| RS-03 | Rating gap via feedback count | Rival feedback count ≥ 10× ours. | `SELLER_RATING_GAP` present. | |
| RS-04 | Shipping gap below 24h | Gap 12h. | No shipping reason. | |
| RS-05 | Not winning, no featured offer | NO_FEATURED_OFFER facts, competitive price set. | `NO_FEATURED_OFFER` with simulate link to the competitive price. | |
| RS-06 | At risk expected price | BB-02 state. | `ABOVE_EXPECTED_PRICE` "Lower to €FOEP". | |
| RS-07 | At risk undercut | BB-03 state. | `COMPETITOR_UNDERCUT` with percent + price = their landed × 1.01, then gaps vs that offer. | |
| RS-08 | Ineligible price too high | BB-08 state. | `PRICE_TOO_HIGH` "Lower to €threshold" with simulate link. | |
| RS-09 | Ineligible + account health | OFFER_NOT_ELIGIBLE on an account with an open Marketplace health ticket (if one exists). | `ACCOUNT_HEALTH` linking that ticket. | |
| RS-10 | Ineligible, nothing else | OFFER_NOT_ELIGIBLE, no stock/listing tickets. | `OFFER_NOT_ELIGIBLE` guidance only. | |
| RS-11 | NOT_FEATURED_MERCHANT / ASIN_NOT_ELIGIBLE | Respective facts. | Guidance-only reason; no simulate link. | |
| RS-12 | Stock / listing reason | Ticket on a SKU that also has an open stock or listing ticket. | Reason links to that ticket / tab. | |
| RS-13 | No one-click apply | Any reason. | No apply button anywhere. | |
| CP-01 | Competition toggle | Open a ticket with 2+ items. | Each item row has a toggle; the card loads on demand; a single-item ticket opens expanded. | |
| CP-02 | Card content | Market with 4 offers, counts total 6 / eligible 3. | Total + eligible counts, featured offer, our price + rank, full competitor list; the same table as *View competitors*. | |
| CP-03 | Stale note | Market `fetched_at` 25h old while the ticket is open. | "as of" note shown. | |

### 5.4 Notification replay (immediate behaviour)

Check at **T+0** (right after the worker processes the delivery) and at **T+6 min** (after the follow-up refresh, G2).

| ID | Scenario | Steps | Expected T+0 | Expected T+6 min | Current |
|---|---|---|---|---|---|
| NT-01 | Offer change → undercut | From Winning, replay ANY_OFFER_CHANGED with a cheaper same-Prime rival. | Raw delivery stored; market row replaced; status AT_RISK; history row appended. **No ticket yet.** | Follow-up FOEP fetch ran (real); At risk ticket + OPENED row exist (if the real FOEP doesn't change the status). | |
| NT-02 | Offer change → our price differs from Categra | Our offer in the payload with a price ≠ published, no ticket open. | Outside-price insight row written at once; `CATALOG_EVENTS_CREATED` socket within ~3s. | Unchanged. | |
| NT-03 | Same with a Buy Box ticket open | As NT-02, but At risk is open. | No insight. | `YOUR_PRICE_CHANGED` CHANGED row on the ticket. | |
| NT-04 | Stale / duplicate notification | Replay with `TimeOfOfferChange` older than the stored market `observed_at`; then the same NotificationId twice. | First: handler outcome IGNORED `stale_or_duplicate_offer_change`. Second: dedupe marks it DUPLICATE; nothing processed. | No change. | |
| NT-05 | PRICING_HEALTH disqualification | From Not winning, replay PRICING_HEALTH (`BuyBoxDisqualification`). | `pricing_health_issue` set; status INELIGIBLE / PRICE_TOO_HIGH. | Ineligible opens; Not winning resolved *Escalated*. | |
| NT-06 | Offer change with us featured clears health | After NT-05, replay ANY_OFFER_CHANGED with our offer `IsBuyBoxWinner=true`. | `pricing_health_issue` cleared, eligibility confirmed; status WINNING / AT_RISK. | Ineligible resolved. | |
| NT-07 | Unknown seller / marketplace | Replay with an unconnected seller id; then an unknown marketplace id. | `UNMATCHED no_connected_seller`; `IGNORED unknown_marketplace`. | — | |
| NT-08 | Hijack via notification | Protected listing; replay with an unauthorized seller. | Market row updated. | Hijack ticket **only** after G1 trigger (protection toggle / sweep); record the delay. | |

### 5.5 Market history and trend (§2.3 CAT-3347)

| ID | Scenario | Steps | Expected | Current |
|---|---|---|---|---|
| MH-01 | Row on change only | Re-run identical facts 3×, then change the lowest price once. | Exactly 1 new history row (plus the first one if values differed). | |
| MH-02 | Tracked values | Change in turn: our price, Buy Box price, lowest, FOEP, eligible count, total count, rank. | One row per change with that value. | |
| MH-03 | Data gap row | Inject DATA_STALE twice. | One `UNKNOWN` row with null values, not two. | |
| MH-04 | Trend chart windows | Backdate 95 days of history (a point every ~2 days with varying prices), open *View competitors*. | 7 / 30 / 90-day toggles show our price vs lowest vs Buy Box price; nothing older than 90 days. | |
| MH-05 | Retention | Backdated row at 91 days; run `purgeHistory` (cron service method, forced). | That row deleted; 89-day row kept. | |
| MH-06 | Undercut threshold constant | — | 1% everywhere (BB-05, DV-06). | |

### 5.6 Win rate, eligibility and pricing pulse (§2.4 CAT-3348)

Backdated history defines the time per status. Example 30-day pattern for one SKU: 12 days WINNING, 3 AT_RISK, 6 NOT_WINNING, 4 INELIGIBLE (reason PRICE_TOO_HIGH, then OFFER_NOT_ELIGIBLE), 5 UNKNOWN.

| ID | Scenario | Expected | Current |
|---|---|---|---|
| WR-01 | 30-day win rate | (12+3)/(12+3+6) = 71% (unknown + ineligible excluded). | |
| WR-02 | 7-day win rate | Computed over the last 7 days of the same pattern. | |
| WR-03 | Below 7 days of history | Only 5 days of rows → "Not enough history". | |
| WR-04 | Eligibility timeline | Two ineligible spans with their reasons; consecutive rows with the same reason = one span. | |
| WR-05 | Price rank now vs 7 days ago | Rank 3 seven days ago, rank 1 now → both shown. | |
| WR-06 | Eligible competitors now vs 7 days ago | Counts from `eligible_offer_count` of our condition. | |
| WR-07 | Rank counts only a valid own offer | Latest point with `has_offer=false` → rank shows none / not ranked. | |
| WR-08 | CC pricing pulse | Backdate 14 days on 2–3 SKUs; account 7-day win rate + change vs the previous 7 days on the CC pulse card. | |
| WR-09 | History from day one | Existing converted rows (pre-launch logs) are counted, so a live SKU with old logs shows a win rate. | |

### 5.7 Hijack (§3 CAT-3355)

Subject: a protected listing (Details tab → Listing protection on) unless stated. Use the **evaluate** endpoint with `UNAUTHORIZED_SELLER` after each fact change (G1), and also record when the real trigger would have fired.

| ID | Scenario | Steps | Expected | Current |
|---|---|---|---|---|
| HJ-01 | Unauthorized offer appears | Market: own offer + `SIMSELLER01` (MFN, New). | `UNAUTHORIZED_SELLER` (Critical, *Fix listings* group after Main image, no primary action) opens; one ticket per product + channel + marketplace, one item per variant; OPENED row `metadata.sellers` (id, price, fulfillment, condition, firstSeen), `to_value='1'`. | |
| HJ-02 | Other conditions count | Offer in `Used` condition from another seller. | Counted as unauthorized. | |
| HJ-03 | Seller joins | Add `SIMSELLER02`. | Ticket stays; CHANGED `UNAUTHORIZED_SELLER_JOINED`; `firstSeen` of seller 01 is kept. | |
| HJ-04 | Seller leaves, one remains | Remove 01. | CHANGED `UNAUTHORIZED_SELLER_LEFT`. | |
| HJ-05 | All gone | Remove all. | Ticket cleared; RESOLVED cause `MARKET_CHANGE` (*Unauthorized offers gone*), `to_value='0'`. | |
| HJ-06 | Own sellers ignored | Offer from the account's **other** Amazon channel's seller id. | Not unauthorized. | |
| HJ-07 | Amazon retail ignored | Offer from a retail seller id of that marketplace. | Not unauthorized. | |
| HJ-08 | Hidden offers | `offer_counts` total 5, listed 3. | "2 other offers (seller not visible)"; counted (opens the ticket alone if nothing else). | |
| HJ-09 | Protection on with offers already there | Unprotected listing with SIMSELLER in the market; switch protection on (real UI / `PUT products/set-listing-protection`). | Evaluated at once (source `LISTING_PROTECTION`); ticket opens. If market data is older than 6h, a Buy Box refresh is requested (visible in the job logs). | |
| HJ-10 | Protection off | From an open ticket, switch it off. | Ticket clears at once; cause `NO_LONGER_TRACKED` (*Protection switched off*). | |
| HJ-11 | Unprotected listing | SIMSELLER present, protection off. | No ticket. | |
| HJ-12 | Listing unpublished | Open ticket; `isPublished=false` + `SCOPE_REMOVED`. | Cleared *No longer tracked*. | |
| HJ-13 | Data gap | Market `fetched_at` 25h old, or status UNKNOWN data reason. | Ticket held (item stays, no rows). With no ticket open: no ticket opens. | |
| HJ-14 | Hijacker wins the Buy Box | Not winning ticket open; SIMSELLER01 becomes featured. | `WINNER_CHANGED (unauthorized)` on the Buy Box episode; the hijack episode gets no winner row. | |
| HJ-15 | Where it shows | Open a hijack ticket. | AC card + filters; dialog with the offers + Brand Registry guidance ("Categra can only alert") + link to the report page; CC attention card entry; Catalog activity rows; product overview competitor list marks unauthorized offers (protected listings only). | |

### 5.8 Outside-price insight (§1.3)

| ID | Scenario | Steps | Expected | Current |
|---|---|---|---|---|
| IN-01 | Price changed outside, no ticket | Change the stored listing price to ≠ published (facts endpoint via the listing-offers save path, or NT-02). | POINT row `PRICE_CHANGED_OUTSIDE_CATEGRA` (High), from = published price, to = new price, `metadata.previousAmazonPrice`. | |
| IN-02 | Changed to the Categra price | New price = published. | No insight. | |
| IN-03 | Related ticket open | Buy Box or Missing price ticket open. | No insight; a `YOUR_PRICE_CHANGED` development instead (DV-13). | |
| IN-04 | Bridge | IN-01 row while an unrelated open ticket exists for that SKU. | *Open in Action Center* opens the related open ticket, if any; otherwise no button. | |

### 5.9 Catalog activity section (§1.2, §1.4, §1.5)

Build the feed data from §5.1–5.8 plus backdated events (§3.2 `backdate`).

| ID | Scenario | Expected | Current |
|---|---|---|---|
| CA-01 | Summary strip | New issues, fixed (with average time to fix), still open, insights. *Fixed* excludes *Escalated* and *No longer tracked*. | |
| CA-02 | Order | Open rows first, then Critical → High → Medium, then newest. | |
| CA-03 | Single row | Timestamp, severity colour; once resolved "Fixed Mon 16:40 · after 7h 30m · cause". | |
| CA-04 | Episode with updates | "N updates ▸" expands into the timeline with position lines. | |
| CA-05 | Cumulative row | Same type on 2+ SKUs (3 variants of the parent go Not winning; 1 fixed) → "3 SKUs … · 1 fixed · 2 open", expands into per-SKU rows. | |
| CA-06 | Account / marketplace events | Always single rows (use a backdated account-level event, e.g. channel health). | |
| CA-07 | Muted resolved / insight marker | Resolved rows muted with a green ✓; insights use a neutral marker. | |
| CA-08 | Empty state | A period with no rows → "Nothing happened in this period". | |
| CA-09 | Periods | Backdated events at today, yesterday, 6d, 20d, last month, 200d: each preset shows exactly the right set; Last 7 days is the default. | |
| CA-10 | Custom range limit | Custom range up to 365 days back allowed; older not selectable. | |
| CA-11 | "Started yesterday" | Episode OPENED yesterday, CHANGED today, period Today → shown with the tag. | |
| CA-12 | Period saved, products reset | Change the period, select products, reload → period kept, product selection cleared. | |
| CA-13 | CC channel / marketplace filters | Events on two marketplaces; the page filter narrows the feed. | |
| CA-14 | Product filter tree | Search shows image, name, SKU, ASIN; parent match → parent + all variants; some variants match → only those; exactly one variant → flat row. | |
| CA-15 | Account events hidden with products | Account / marketplace rows disappear while products are selected. | |
| CA-16 | Visibility | A user without Action Center view permission or without channel access doesn't see the rows. | |
| CA-17 | No duplicates | Re-polls / repeated notifications with the same state add nothing (BB-21, NT-04). | |
| CA-18 | Deletion cleanup | *Not on real SKUs* (irreversible). Optional, on a disposable duplicated product only: delete it → its rows gone. | |
| CA-19 | Merge moves rows | *Not on real SKUs*. Optional, on disposable products: merge → rows move to the target product. | |
| CA-20 | Partitions | Call `maintainPartitions` (forced cron) → partitions exist 2 months ahead; none older than 365 days (check `pg_inherits`). | |

### 5.10 Action Center bridge (§1.6)

| ID | Scenario | Expected | Current |
|---|---|---|---|
| BR-01 | Open ticket, single row | *Open in Action Center* opens that ticket's dialog. | |
| BR-02 | Resolved ticket | No button; audit row only. | |
| BR-03 | Cumulative row | "Open N in Action Center" → board, counts and breakdown narrowed to exactly those tickets (`ticketKeys`); cards highlighted. | |
| BR-04 | ticketKeys chip | Shown as a removable chip; removing it restores the board; not stored in saved filters. | |
| BR-05 | Partly open cumulative row | 3 SKUs, 1 fixed → "Open 2 in Action Center". | |

### 5.11 Live updates and launch history (§1.7)

| ID | Scenario | Expected | Current |
|---|---|---|---|
| LV-01 | Ticket update refetch | CC open in a second tab; run BB-02 → the section refetches in the background with no reload. | |
| LV-02 | `CATALOG_EVENTS_CREATED` | IN-01 → socket event within ~3s (debounced) → feed shows the insight. | |
| LV-03 | Launch conversion | Existing pre-launch Buy Box / channel status logs appear as history rows; tickets open at launch have an OPENED row (their buttons work). Read-only check on staging data. | |

### 5.12 Smoke checks for other issue types (§1.2)

| ID | Scenario | Expected | Current |
|---|---|---|---|
| SM-01 | Any existing real ticket transition on staging (stock, listing, media, connection) during the test window | OPENED / CHANGED / RESOLVED rows with a fix direction (e.g. "0 → 25 in stock") and a cause. | |
| SM-02 | Escalation Low stock → Out of stock (only if it happens naturally) | Low stock resolved *Escalated*. | |
| SM-03 | Sub type set change (stock sync / health) | One episode per subject; a set change = CHANGED. | |

### 5.13 Optional real-scope variants

Real listing toggles can trigger sync work. Run them only on a SKU agreed for this; they are listed so the fact-level results in BB-17 / HJ-12 can be compared with the real path.

| ID | Scenario | Expected | Current |
|---|---|---|---|
| RL-01 | Disable the listing (product / variant / marketplace switch off) with a Buy Box + hijack ticket open | Both clear as *No longer tracked* (source `SCOPE_REMOVED`). Re-enable afterwards. | |

---

## 6. Cleanup and restore

### 6.1 Snapshot at session start (per subject)
- `tbl_amazon_seller_offers` row `(seller, marketplace, sku)`, full row.
- `tbl_amazon_market_offers` row `(marketplace, asin, condition)`, full row (or "absent").
- `tbl_product_buy_box_statuses` row, full row.
- `tbl_product_channels.is_listing_protected` of the product channel.
- `tbl_issue_tickets` (+ `_items`, `_events`, `_snoozes`) of the subject's product + channel + marketplace for the Buy Box and hijack types, with original ids.
- Session start time, and the max id of `tbl_catalog_events` / `tbl_product_buy_box_history`.

### 6.2 Restore (one transaction)
1. Delete `tbl_catalog_events` rows of the subjects' scope (account + channel + marketplace + product [+ variant]) with `created_at ≥ session start`, plus rows tagged `metadata.simulationSessionId`.
2. Delete `tbl_product_buy_box_history` rows of the subjects with `id > snapshot max id`, plus the tracked backdated ids.
3. Delete the Buy Box / hijack tickets, items, events and snoozes of the subjects' scope, then re-insert the snapshot rows with their original ids.
4. Restore the seller offer, market offer and status rows (delete the market row if it was absent) and the protection flag.
5. After commit: emit the ticket update + `CATALOG_EVENTS_CREATED` sockets, so open pages refetch. **No** ticket evaluation is triggered (the restored state is already consistent).
6. Clear the Buy Box pending-work Redis keys for the touched seller + marketplace (`buy-box` queue pending set), so a queued notification follow-up doesn't fire after the restore.

### 6.3 Restore verification
| ID | Check | Expected | Current |
|---|---|---|---|
| CL-01 | `state` after restore vs the snapshot JSON | Identical fact, status and ticket rows. | |
| CL-02 | Catalog activity feed / AC board | Same as before the session; no simulated seller ids anywhere. | |
| CL-03 | Next real poll / sweep | No new ticket or catalog row caused by leftovers. | |

### 6.4 Known limits
- A real Amazon change to the same SKU during the session is lost on restore (it gets re-fetched by the next due poll within 6h).
- A real catalog event for the subject inside the session window is also deleted (same scope + time). Keep sessions short.

---

## Appendix A: Relevant code

| Area | File |
|---|---|
| Status evaluator | `api/.../listings/buy-box/buy-box-status.evaluator.ts` |
| Fact store, evaluation, history | `api/.../listings/buy-box/buy-box-store.service.ts` (`evaluateAndStore`, `applyAnyOfferChangedToSeller`, `applyPricingHealth`) |
| Refresh job + ticket trigger | `api/.../listings/buy-box/buy-box-refresh.service.ts` (`handleJob`, `triggerIssueTickets`) |
| Notification handler | `api/.../platforms/amazon/events/handlers/pricing/buy-box.handler.ts` |
| Notification mappers | `api/.../listings/buy-box/buy-box.mappers.ts` (`fromAnyOfferChanged`, `fromPricingHealth`) |
| Reasons | `api/.../listings/buy-box/buy-box-reasons.ts` |
| History / win rate | `api/.../listings/buy-box/buy-box-history.ts` |
| Catalog issue rows, causes, developments | `api/.../operations/catalog-events/issue-events.service.ts`, `common/lib/utils.ts` (`detectBuyBoxDevelopments`, `findUnauthorizedOffers`) |
| Outside-price insight | `api/.../operations/catalog-events/catalog-insights.service.ts` |
| Hijack signal SQL | `api/.../orchestration/command-center/issue-signals.sql.ts` |
| Protection toggle | `api/.../catalog/products/product.service.ts` (`onListingProtectionChanged`) |
| Existing dev simulation pattern | `api/.../amazon/events/intake/amazon-notifications.controller.ts` (`simulate/product-type-change`) |
| Crons | `api/.../system/cron/cron.service.ts` (Buy Box `15 * * * *`, reconcile `40 2 * * *`, sweep `0 1 * * *`, partitions `50 0 * * *`) |

## Appendix B: Constants that shape expectations

| Constant | Value |
|---|---|
| `STALE_AFTER_MS` | 24h |
| `POLL_INTERVAL_MS` / `FOEP_MAX_AGE_MS` | 6h |
| `AT_RISK_UNDERCUT_PCT` | 1% |
| `PRICE_EPSILON` | 0.01 |
| `CATALOG_EVENTS.MIN_PRICE_MOVE_PCT` | 1% |
| `NOTIFICATION_DEBOUNCE_MS` | 5 min |
| `ISSUE_TICKET_EVALUATION_DEBOUNCE_MS` | 10s |
| `HISTORY_RETENTION_DAYS` | 90 |
| `CATALOG_EVENTS.RETENTION_DAYS` / `PARTITION_MONTHS_AHEAD` | 365 / 2 |
| `BUY_BOX_HISTORY.MIN_WIN_RATE_DAYS` / `COMPARE_DAYS` | 7 / 7 |
| `BUY_BOX_REASONS` | top 3, shipping gap 24h, rating gap 2 pts or 10× count |
| `CATALOG_EVENTS.SOCKET_DEBOUNCE_MS` | 3s |
