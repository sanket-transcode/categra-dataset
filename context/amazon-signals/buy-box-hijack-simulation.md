# Buy Box, Hijacking and Catalog Activity: Simulation Plan

Source of truth for behaviour: `buy-box-hijack-catalog-activity-covered.md` (same folder). Scenario IDs below reference its sections (§1 Catalog activity, §2 Buy Box, §3 Hijack).

Toolkit status: **built** (dev-only API under `buy-box-simulation`, 404 in production). Postman collection: `buy-box-hijack-simulation.postman_collection.json` (same folder). Every scenario below names the request(s) to send.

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
                 (refresh + notification) triggerIssueTickets ─► issue-ticket-evaluation queue (10s debounce)
                                                                       │
                                     IssueTicketEvaluator ─► tbl_issue_tickets / _items / _events
                                                          └► IssueEventsService ─► tbl_catalog_events (+ socket)
```

- **Status is computed only from stored facts.** `evaluateBuyBoxStatus` (`buy-box-status.evaluator.ts`) reads the seller offer row `(seller, marketplace, sku)` and the market offer row `(marketplace, asin, condition)`. Writing those two rows fully controls the status.
- **Hijack** reads the same market offer row (`top_offers`, `offer_counts`) against the account's own seller ids and the retail dataset (`AMAZON_RETAIL_SELLER_IDS`). Listing protection is `tbl_product_channels.is_listing_protected` (product + channel; variants inherit it).
- **Resolution cause** for Buy Box tickets is decided in `IssueEventsService.resolutionCause`: superseding open ticket → *Escalated*; source `SCOPE_REMOVED` / `LISTING_PROTECTION` or out of scope → *No longer tracked*; status UNKNOWN/UNAVAILABLE → *No longer tracked*; source `BUY_BOX_REFRESH` with our landed price moved → *Fixed in Categra* if listing price equals Categra's published price, otherwise *Changed on Amazon*; otherwise *Market change*.
- **Ticket trigger after a refresh**: `triggerIssueTickets` enqueues `CONSTANTS.BUY_BOX_REFRESH_ISSUE_TYPES` (Buy Box types + `UNAUTHORIZED_SELLER`), so hijack *seller joined / left / gone* moves when the refresh finishes.
- **Ticket trigger after a notification**: the notification handler updates status + history and enqueues `CONSTANTS.BUY_BOX_REFRESH_ISSUE_TYPES` for the ASIN's products at once (source `AMAZON_NOTIFICATION`, issue-ticket debounce ~10–30 s). The debounced follow-up refresh (`NOTIFICATION_DEBOUNCE_MS` = 5 min, source FOEP, `force: true`) still **calls Amazon for real**, overwrites `foep_*` (an injected expected price is replaced) and is the only source that releases a fix (`BUY_BOX_REFRESH`).
- **Outside-price insight** is written immediately by `CatalogInsightsService.recordListingPriceChanges` when a stored listing price moves (listing-offers save or ANY_OFFER_CHANGED), with no evaluation needed.

---

## 3. Simulation toolkit

### 3.1 Placement and guard
- Module `BuyBoxSimulationModule` in `api/.../catalog/products/listings/buy-box/simulation/`, mounted by `CatalogModule`. Routes live under `/buy-box-simulation`.
- `NonProductionGuard` answers **404 when `NODE_ENV` is production**, then `JwtAuthGuard`. Every subject must belong to `req.user`'s account; sessions of another account answer 403.
- All evaluation goes through the existing services: `BuyBoxStoreService.evaluateAndStore`, `IssueTicketEvaluatorService.evaluateScope` (which writes catalog rows through `IssueEventsService`), `CatalogInsightsService.recordListingPriceChanges` and `AmazonNotificationIntakeService.accept`. No business logic is duplicated: the toolkit only writes facts and calls these.
- A subject can be in **one open session at a time** (Redis lock per status row). Starting a second session on it answers 409 with the holding session id.

### 3.2 Endpoints

All bodies are JSON. A **subject** is `{ productId, variantId (null for a standalone / parent row), channelId, amazonMarketplaceId }` and must be one of the session's subjects. Every response has the usual `{ status, data, message }` envelope.

| Endpoint | Purpose |
|---|---|
| `POST /buy-box-simulation/sessions` | Body `{ subjects: [subject, …] }`. Validates each subject (status row in your account, published, SKU, ASIN, seller id, Amazon channel), locks it, takes the snapshot (§6.1). Returns `sessionId`, per subject: sku, asin, condition, sellerPartnerId, marketplaceCode, currency, **categraPublishedPrice**, listing/landed price, fulfillment, Prime tier, listingProtected, ownSellerIds, retailSellerIds, subscription ids for ANY_OFFER_CHANGED / PRICING_HEALTH; `warnings` (missing published price, missing subscription, protection off); `backup` = the full session incl. snapshot (offline copy for restore). |
| `GET /buy-box-simulation/sessions/:id` | Subjects, tracked ids, `restoredAt`. |
| `POST /buy-box-simulation/sessions/:id/facts` | Writes facts, then evaluates. Body: `subject` **or** `subjects` (same facts for each), `preset?` (§4.1), `basePrice?` (L for the preset; default = Categra published price, else stored listing price), `seller?` (§4.2), `market?` (§4.3), `status? { isPublished?, isBuyable? }`, `listingProtected?`, `recordPriceChange?` (default true), `evaluate?` (default true; false = write only), `tickets?` `'both'` (default) / `'buy-box'` / `'hijack'` / `'none'`, `source?` (default `BUY_BOX_REFRESH`). Preset values come first, explicit fields override them. Then it runs `evaluateAndStore` (trigger MANUAL, the subjects' SKUs + ASINs) and `evaluateScope` **synchronously** with the given source. Response = write summary, `statusChanges`, ticket results, and the state dump. |
| `POST /buy-box-simulation/sessions/:id/notification` | Body `{ subject, type: 'ANY_OFFER_CHANGED' \| 'PRICING_HEALTH', offers?, own?, competitivePriceThreshold?, timeOfOfferChange? \| secondsAgo?, notificationId?, sellerId?, marketplaceId?, subscriptionId?, issueType? (default BuyBoxDisqualification), fulfillmentType? }`. Builds a real SQS body (unique `NotificationId` unless given, the seller's real subscription id, legacy offer shape, §4.4) and passes it to `AmazonNotificationIntakeService.accept` with the configured auth header, so dedupe → lane queue → worker → `BuyBoxNotificationHandler` all run for real. Our own offer is added from the stored seller row, overridden by `own` (`own.include: false` leaves it out). Returns the intake result, `deliveryId` and the envelope sent. |
| `POST /buy-box-simulation/sessions/:id/backdate` | Body `{ subject, history?: [point], historySegments?: [segment], events?: [event], replaceExistingHistory? }`. Point = `{ daysAgo \| hoursAgo \| observedAt, status, statusReason, ourLandedPrice?, featuredLandedPrice?, lowestLandedPrice?, foepExpectedPrice?, eligibleOfferCount?, totalOfferCount?, priceRank? }`. Segment = same values + `days`, `pointEveryHours?` (24), `varyPricesPct?`; segments run oldest → newest and end now. Event = `{ eventType, phase, daysAgo \| hoursAgo \| occurredAt, level? ('subject' default, 'product', 'marketplace', 'account'), severity?, reason?, fromValue?, toValue?, resolutionCause?, ticketKey?, metadata? }`; CHANGED / RESOLVED join the latest OPENED of the same scope. Events carry `metadata.simulationSessionId`. `replaceExistingHistory: true` parks the subject's existing history rows in the session (restored at the end), so win rates use only the backdated rows. |
| `POST /buy-box-simulation/sessions/:id/evaluate` | Body `{ subject \| subjects, issueTypes? (default Buy Box + UNAUTHORIZED_SELLER), source? (default BUY_BOX_REFRESH), buyBoxStatus? (default true) }`. Runs the evaluation without a fact change (e.g. `UNAUTHORIZED_SELLER` + `BUY_BOX_REFRESH`, `LISTING_PROTECTION`, `SCOPE_REMOVED`). |
| `GET /buy-box-simulation/sessions/:id/state` | Per subject: seller + market fact rows, status row (status, reason, `status_since`, `last_known_*`, `dataAsOf`), listing protection, Buy Box + hijack tickets with items (sub type), catalog rows since session start (phase, reason, from/to, cause, metadata), history rows written since session start; plus the replayed deliveries (`processing_status`, `processing_reason`, `dedupe_status`). This is what testers copy into **Current**. |
| `POST /buy-box-simulation/sessions/:id/restore` | Body `{}` or `{ backup }` (when the Redis key is gone) or `{ force: true }`. Restores the snapshot and deletes the session's rows (§6.2). Runs once; a second call answers `alreadyRestored` unless `force`. |
| `POST /buy-box-simulation/maintenance` | Body `{ action: 'purge-history' \| 'maintain-partitions' }`. Runs the cron body on demand (history retention for all accounts; catalog event partitions). |

### 3.3 Session storage
- Redis key `buy-box-simulation:session:<id>` (7-day TTL): snapshot, start time, subjects, tracked ids (backdated history, backdated events, deliveries) and parked history rows. Subject locks: `buy-box-simulation:subject:<statusRowId>`.
- The create response returns the whole session as `backup`. If Redis loses the key, `restore` accepts it in the body. Parked history rows (`replaceExistingHistory`) are kept **only** in Redis: restore before the 7-day TTL.

### 3.4 Risk: real data overwrites (accepted, no guard)
| Source | When | Mitigation |
|---|---|---|
| Notification follow-up FOEP fetch | 5 min after any replayed notification | Expected-price scenarios use fact injection only; notification scenarios check expected price only after T+6 min. Restore drops a still-queued follow-up. |
| Real ANY_OFFER_CHANGED / PRICING_HEALTH for the ASIN | Any time | Pick quiet ASINs (§3.5); if `state` shows unknown market rows, re-run the scenario. |
| Scheduled poll (`15 * * * *`, due after 6h) | SKUs whose `offers_fetched_at` / `foep_fetched_at` / market `fetched_at` are older than 6h or null | The facts endpoint stamps those timestamps with now. **Exceptions:** `FETCH_PENDING` / `FETCH_FAILED` (offers null) and `DATA_STALE` / `ageHours ≥ 6` make the SKU due at the next :15: check those scenarios right away, then inject fresh facts again. |
| `expireStale` (same hourly cron) | Facts older than 24h | Only re-evaluates to UNKNOWN, which the stale scenarios already expect. |
| Manual refresh on product overview | User click (skips Amazon if data < 10 min old) | Don't click *Refresh* during a session. |
| `reconcileBuyBoxStatuses` (`40 2 * * *`) | Nightly | Don't keep sessions open overnight. |
| Listing status sync (`BuyBoxStatusLifecycleService`) | A real listing status change of the SKU | Can reset `is_published` / `is_buyable`; avoid publishing the subject during a session. |

### 3.5 Subject selection checklist
- Published, active Amazon listing with an ASIN and a `tbl_product_buy_box_statuses` row with `seller_partner_id` (the session refuses anything else).
- Categra published price known (`categraPublishedPrice` in the session response), so "Categra" vs "outside" prices can be built on purpose. Otherwise pass `basePrice` with presets.
- Few or no real competitors (quiet ASIN).
- For cumulative rows and the product filter: one **parent with ≥ 3 variants** on the same marketplace, plus 1–2 standalone products.
- For escalation to Missing price / Out of stock: if possible a SKU that **already** has an open Out of stock or Missing price ticket. Never change real stock or price in Categra to create one: that publishes to Amazon.
- A second marketplace of the same channel, for the marketplace filter.
- An `ANY_OFFER_CHANGED` and `PRICING_HEALTH` subscription for the seller (session warnings say if missing; replays then end `UNMATCHED`).

Candidate query (read-only, staging DB; replace `:accountId`):

```sql
SELECT s.product_id, s.variant_id, s.channel_id, s.amazon_marketplace_id, s.sku, s.asin, s.status,
       COALESCE(jsonb_array_length(mo.top_offers), 0) AS listed_offers, pc.is_listing_protected
FROM tbl_product_buy_box_statuses s
LEFT JOIN tbl_amazon_market_offers mo
  ON mo.amazon_marketplace_id = s.amazon_marketplace_id AND mo.asin = s.asin AND mo.item_condition = s.item_condition
LEFT JOIN LATERAL (SELECT is_listing_protected FROM tbl_product_channels
                   WHERE product_id = s.product_id AND channel_id = s.channel_id ORDER BY id LIMIT 1) pc ON TRUE
WHERE s.account_id = :accountId AND s.is_published AND s.sku IS NOT NULL AND s.asin IS NOT NULL
  AND s.seller_partner_id IS NOT NULL
ORDER BY listed_offers, s.product_id, s.variant_id
LIMIT 50;
```

### 3.6 Step-by-step: running a session

1. **Prerequisites**
   - `api-main` **and** `api-worker` run against staging (the worker processes replayed notifications and the issue-ticket queue). `NODE_ENV` is not `production`.
   - `AMAZON_NOTIFICATION_AUTH_KEY` is set in the API env (the replay passes it as the intake auth header).
   - Log in to the webapp with a user of the account, open DevTools → Application → Local Storage and copy the value of `token`.
2. **Postman**: import `buy-box-hijack-simulation.postman_collection.json`. In the collection variables set `baseUrl` (e.g. `http://localhost:3002` or the staging API URL), `token`, and the subject ids: `productId`, `variantId` (`null` for a standalone product), `channelId`, `marketplaceId`; for the full set also `parentProductId`, `variantId1..3`, `standaloneProductId`, `marketplaceId2`. Pick them with the query in §3.5.
3. **Start**: send `00 Session › Start session — single SKU` (or the full set). The test script stores `sessionId`, the price variables (`L` = Categra published price, `L_97` = 0.97 × L, …, `L_OTHER` = a price ≠ published), `ourPrime`, `ourFulfillment`, `otherOwnSellerId`, `retailSellerId` and `backupJson`. Read `data.warnings`; also save the response body to a file (offline backup).
4. **Open the UI** in a second tab: Command Center (Catalog activity), Action Center, and the product overview of the subject. Pages refetch live through sockets.
5. **Run scenarios** in the order of §5. For each row: send the named request(s) → for fact requests the response already contains `state`; for notification requests wait ~30 s (and 6 min where the table says T+6 min) and send `State (copy into Current)` → check the UI where named → write what you saw into **Current**.
6. **Reset between independent scenarios** by sending the preset the next row starts from (e.g. `Preset — WINNING`); you don't need a new session. Use a new session only for history scenarios on the same subject (WR-01 and MH-04 both replace its history) and after a restore.
7. **Finish**: send `10 Restore › Restore`, then `State after restore` and run the CL checks (§6.3). If the restore answers *Session not found*, send `Restore from backup`.

---

## 4. Fact recipes

### 4.1 Presets (`preset` on the facts endpoint)

Each preset writes **complete, fresh** facts around a base price L (default: Categra published price), with our fulfillment / Prime tier kept from the stored row. `SIMSELLER01` is the default rival.

| Preset | Facts written | Expected status / reason |
|---|---|---|
| `WINNING` | Our offer at L, featured, eligible, featured merchant; no FOEP; no rival; threshold 1.2 L; published + buyable | WINNING / FEATURED_OFFER_HELD |
| `AT_RISK_EXPECTED_PRICE` | WINNING + `VALID_FOEP` at 0.95 L | AT_RISK / ABOVE_EXPECTED_PRICE |
| `AT_RISK_UNDERCUT` | WINNING + rival at 0.97 L, same shipping, not featured | AT_RISK / COMPETITOR_UNDERCUT |
| `AT_RISK_BETTER_SHIPPING` | WINNING as FBM + FBA·Prime rival at 1.01 L, not featured | AT_RISK / COMPETITOR_BETTER_SHIPPING |
| `NOT_WINNING` | Not featured; rival featured at 0.95 L | NOT_WINNING / ANOTHER_OFFER_FEATURED |
| `NOT_WINNING_BETTER_SHIPPING` | Not featured, FBM; FBA·Prime rival featured at 1.01 L | NOT_WINNING / ANOTHER_OFFER_FEATURED (reason `SHIPPING_PROFILE_GAP` first) |
| `NO_FEATURED_OFFER` | Not featured; rival at 0.95 L not featured; competitive price 0.95 L | NOT_WINNING / NO_FEATURED_OFFER |
| `INELIGIBLE_PRICE_TOO_HIGH` | Not featured, not eligible; threshold 0.9 L; rival featured at 0.85 L | INELIGIBLE / PRICE_TOO_HIGH |
| `INELIGIBLE_OFFER_NOT_ELIGIBLE` | Not featured, not eligible; threshold 1.2 L; rival featured | INELIGIBLE / OFFER_NOT_ELIGIBLE |
| `INELIGIBLE_NOT_FEATURED_MERCHANT` | Not featured, eligible, `is_featured_merchant=false`; rival featured | INELIGIBLE / NOT_FEATURED_MERCHANT |
| `INELIGIBLE_ASIN_NOT_ELIGIBLE` | Not featured; FOEP `ASIN_NOT_ELIGIBLE` | INELIGIBLE / ASIN_NOT_ELIGIBLE |
| `NO_PRICE` | `has_offer=false`, prices null; rival featured | UNAVAILABLE / NO_PRICE |
| `NOT_BUYABLE` | WINNING facts + `is_buyable=false` | UNAVAILABLE / NOT_BUYABLE |
| `FETCH_PENDING` | `offers_fetched_at=null`, no `last_error` | UNKNOWN / FETCH_PENDING |
| `FETCH_FAILED` | `offers_fetched_at=null`, `last_error.OFFERS` set | UNKNOWN / FETCH_FAILED |
| `DATA_INCOMPLETE` | `has_offer=null` | UNKNOWN / DATA_INCOMPLETE |
| `DATA_STALE` | Seller and market timestamps 25h old | UNKNOWN / DATA_STALE |
| `NOT_PUBLISHED` | `is_published=false` | UNKNOWN / NOT_PUBLISHED |

Precedence in the evaluator (first match wins): not published → data gap → no price / not buyable → ineligible (only when we are **not** featured) → at risk / winning → not winning.

### 4.2 Seller offer fields (`seller`)
- `hasOffer`, `listingPrice`, `shippingPrice`, `landedPrice` (derived as listing + shipping when left out), `fulfillmentType` (AFN/MFN), `primeEligibility` (NATIONAL/REGIONAL/NONE), `isFeaturedOffer`, `isFeaturedMerchant`, `isBuyBoxEligible`, `foepResultStatus`, `foepExpectedPrice`, `pricingHealthIssue` (null clears it), `eligibilityConfirmed` (true = now, false = null), `offersFetched: false`, `lastErrorOffers`, and ages `ageHours`, `foepAgeHours`, `pricingHealthAgeHours`, `eligibilityConfirmedAgeHours`.
- Omitted fields keep their stored value. `offers_fetched_at` and `foep_fetched_at` are always stamped (now − age), so the scheduled poll does not pick the SKU up.
- A `pricingHealthIssue` only counts when it is newer than `eligibility_confirmed_at`; when both are set in one call, the confirmation is stamped 1h earlier.
- A changed listing price goes through `recordListingPriceChanges`, like the real listing-offers save (outside-price insight, or nothing when a related ticket is open). `recordPriceChange: false` skips it (used for setup steps).
- A seller-only change keeps our own offer inside the stored market list in line.

### 4.3 Market offer fields (`market`)
- `offers`: competitors in compact form `{ sellerId, landedPrice | listingPrice, shippingPrice (0), condition (subject's), fulfillmentType (MFN), primeEligibility (NONE), isFeaturedOffer (false), isFeaturedMerchant (true), shippingTime ({24,48}), sellerFeedback ({95%, 1000}) }`. They replace the competitor list; our own offer is added from the seller row (`includeOwnOffer: false` leaves it out). Omitted: the stored competitors are kept.
- `offer_counts` are derived per condition + fulfillment (eligible = featured merchants); `hiddenOffers: N` adds N unlisted offers (*N other offers (seller not visible)*); `offerCounts` overrides them.
- `competitivePriceThreshold`, `competitivePrice` (drive PRICE_TOO_HIGH, THRESHOLD_MOVED, NO_FEATURED_OFFER guidance), `ageHours`, `absent: true` (deletes the row).
- Fake seller ids `SIMSELLER01..09`; the session returns the marketplace's real Amazon retail id (`retailSellerId`) and another own seller id (`otherOwnSellerId`) for the ignore checks.

### 4.4 Notification envelopes (replay mode)
- `ANY_OFFER_CHANGED`: `Payload.AnyOfferChangedNotification` with `SellerId`, `OfferChangeTrigger { MarketplaceId, ASIN, ItemCondition, TimeOfOfferChange, OfferChangeType }`, `Summary { NumberOfOffers, BuyBoxEligibleOffers, BuyBoxPrices, CompetitivePriceThreshold }`, `Offers[] { SellerId, ListingPrice, Shipping, IsFulfilledByAmazon, PrimeInformation, IsBuyBoxWinner, IsFeaturedMerchant, ShippingTime, SellerFeedbackRating }`, plus `NotificationMetadata { ApplicationId, SubscriptionId, PublishTime, NotificationId }`.
- `TimeOfOfferChange` must be newer than the stored market `observed_at`, otherwise the handler ignores it as `stale_or_duplicate_offer_change` (NT-04a sends it 1 day old).
- `PRICING_HEALTH`: `Payload { issueType, sellerId, offerChangeTrigger { marketplaceId, asin, itemCondition, timeOfOfferChange }, merchantOffer { condition, fulfillmentType, listingPrice, shipping, landedPrice } }`.

---

## 5. Scenarios

How to use: send the request(s) in **Steps** (Postman folder in the section title), read `state` (fact responses include it) and the UI where named, and fill **Current**. "From X" = send request X first. Prices: L = Categra published price.

### 5.1 Buy Box statuses and tickets (§2.1 CAT-3346) — folder `02`

| ID | Scenario | Steps | Expected | Current |
|---|---|---|---|---|
| BB-01 | Baseline Winning | `BB-01 Baseline Winning` | Status WINNING; no Buy Box ticket; a history row (if values changed). | |
| BB-02 | Winning → At risk (expected price) | From BB-01: `BB-02 …` | `BUY_BOX_AT_RISK` (High) opens, sub type `ABOVE_EXPECTED_PRICE`; OPENED catalog event with `metadata.cause.expectedPrice` + `position`; `occurred_at` = `status_since`. | |
| BB-03 | Winning → At risk (undercut) | From BB-01: `BB-03 …` (rival at 0.97 L, same Prime) | At risk opens with sub type `COMPETITOR_UNDERCUT`; `cause.undercut` = that offer, `cause.gap` set. | |
| BB-04 | Undercut by a lower Prime tier only | `BB-04 …` (ours NATIONAL, rival NONE at 0.9 L) | Stays WINNING (no ticket). | |
| BB-05 | Undercut below the 1% threshold | `BB-05 …` (rival at 0.995 L) | Stays WINNING. | |
| BB-06 | At risk → Not winning | From BB-02: `BB-06 …` | At risk RESOLVED with cause *Escalated* (`metadata.escalatedTo=BUY_BOX_NOT_WINNING`); Not winning (Critical) OPENED with `cause.winner` + `cause.gap`; one ticket per SKU. | |
| BB-07 | Winning → Not winning directly | From BB-01: `BB-07 …` | Not winning opens; no At risk episode. | |
| BB-08 | Any → Ineligible | From BB-06: `BB-08 …` | Not winning resolved *Escalated*; `BUY_BOX_INELIGIBLE` opens with sub type `PRICE_TOO_HIGH` and `cause.threshold`, `cause.ourLanded`. | |
| BB-09 | Not winning → At risk | From BB-07: `BB-09 …` | Not winning resolved (not escalated: *Market change* / price cause); At risk opens. | |
| BB-10 | Ineligible → Not winning | From BB-08: `BB-10 …` | Ineligible resolved; Not winning opens. | |
| BB-11 | Reason change in the same status | `BB-11a …`, then `BB-11b …` | Same ticket stays open; item sub type updated; CHANGED row with `reason` = new sub type. | |
| BB-12 | Back to Winning: fixed in Categra | `BB-12/13/14 step 1` (At risk at 1.10 L), then `BB-12 step 2` (our price = L, published) | Ticket cleared; RESOLVED cause `CATEGRA_ACTION`. | |
| BB-13 | Back to Winning: changed on Amazon | Step 1, then `BB-13 step 2` (1.02 L ≠ published) | RESOLVED cause `CHANNEL_CHANGE`. | |
| BB-14 | Back to Winning: market change | Step 1, then `BB-14 step 2` (rival leaves, our price kept) | RESOLVED cause `MARKET_CHANGE`. | |
| BB-15 | Data gap holds the ticket | From BB-07: `BB-15a` … `BB-15d` one at a time | Status UNKNOWN; `last_known_*` keeps NOT_WINNING; ticket **not** cleared or changed; no new ticket; no catalog row. Check right away (§3.4). | |
| BB-16 | Data gap, no open ticket | From BB-01: `BB-16 …` | No ticket opens. | |
| BB-17 | Listing unpublished | With a ticket open: `BB-17 …` (fact-level, source `SCOPE_REMOVED`). Real path in §5.13. | Ticket cleared; RESOLVED cause `NO_LONGER_TRACKED`. | |
| BB-18 | No price, Missing price / OOS open | On a SKU with an open OOS/Missing price ticket: open a Buy Box ticket (`Preset — NOT_WINNING`), then `BB-18 / BB-19 No price` | Buy Box ticket resolved *Escalated*. | |
| BB-19 | No price, nothing else open | Same on a normal SKU | Resolved *No longer tracked*. | |
| BB-20 | Not buyable | With a ticket open: `BB-20 Not buyable` | Same as BB-19 (UNAVAILABLE / NOT_BUYABLE). | |
| BB-21 | Same state twice | `BB-21 …` twice | No new catalog row, no new history row, ticket unchanged. | |

### 5.2 Competition developments (§2.1) — folder `03`

Start with `DV baseline` (Not winning; SIMSELLER01 featured at 0.95 L, SIMSELLER02 at 0.90 L) unless the row names another setup.

| ID | Ticket | Steps | Expected | Current |
|---|---|---|---|---|
| DV-01 | Not winning | `DV-01` (featured S01 → S02) | CHANGED `WINNER_CHANGED` with the new offer. | |
| DV-02 | Not winning | `DV-02 setup` (protected), then `DV-02` (SIMSELLER03 becomes featured) | `WINNER_CHANGED` with `unauthorized=true` on the **Buy Box** episode, not on the hijack episode. | |
| DV-03 | Not winning | `DV-03` (S03 joins at 1.10 L) | `NEW_COMPETITOR`. | |
| DV-04 | At risk | `DV-04 setup`, then `DV-04` (S03 joins at 1.02 L) | Nothing recorded. | |
| DV-05 | At risk / Not winning | `DV-05` (lowest 0.90 L → 0.85 L) | `NEW_LOWEST_OFFER` (from, to). | |
| DV-06 | Same | Baseline, then `DV-06` (lowest 0.90 L → 0.8955 L) | Nothing. | |
| DV-07 | Not winning | `DV-07a` (FOEP 0.90 L), then `DV-07b` (0.85 L) | `EXPECTED_PRICE_MOVED` on 07b. | |
| DV-08 | At risk (COMPETITOR_UNDERCUT) | `DV-04 setup`, then `DV-08` | Not recorded (not relevant). | |
| DV-09 | Not winning | `DV-09` (S01 featured 0.95 L → 0.93 L) | `FEATURED_PRICE_MOVED`. | |
| DV-10 | Ineligible PRICE_TOO_HIGH | `DV-10 setup`, then `DV-10` (threshold 0.9 L → 0.85 L) | `THRESHOLD_MOVED`. | |
| DV-11 | Ineligible PRICE_TOO_HIGH | `DV-10 setup`, then `DV-11` (S03 joins at 0.80 L) | Nothing (ineligible ignores competitor moves). | |
| DV-13 | Not winning | Baseline, then `DV-13` (our price → 1.05 L) | `YOUR_PRICE_CHANGED` with `byCategra=false`; **no** separate insight. | |
| DV-12 | Not winning | Right after DV-13: `DV-12` (our price → L) | `YOUR_PRICE_CHANGED` with `byCategra=true`; **no** outside-price insight. | |
| DV-14 | Not winning | `DV-14` (S02 leaves) | `COMPETITOR_LEFT` with the eligible count. | |
| DV-15 | At risk | `DV-04 setup`, then `DV-15` (the undercutting seller leaves) | `COMPETITOR_LEFT` (and the ticket resolves if no undercut remains). | |
| DV-16 | Any | `DV-16` (winner price, lowest and new seller at once) | **One** CHANGED row; `metadata.developments` lists all of them; `reason` = first code. | |
| DV-17 | Any | Each CHANGED row above | `metadata.position` has Buy Box price, lowest, our price, rank of N (shown as the position line in the UI). | |
| DV-18 | Any | Baseline, `DV-18a` (stale), then `DV-18b` | Nothing recorded. | |

### 5.3 Competition card and likely reasons (§2.1, §2.2 CAT-3345) — folders `01`, `04`

Open the ticket dialog after each step.

| ID | Scenario | Steps | Expected | Current |
|---|---|---|---|---|
| RS-01 | Not winning: price gap first | `Preset — NOT_WINNING` | Reason 1 `PRICE_GAP` "Lower your price to €X"; the link opens product overview with **Simulate price** pre-filled with X. | |
| RS-02 | Not winning ladder order | `RS-02 …` (FOEP below ours, rival AFN + NATIONAL vs our MFN + NONE, shipping 12h vs 48h, rating 99% vs 95%) | Only the top 3 shown, in ladder order: price gap → above expected → fulfillment / Prime / shipping / rating; each labelled "likely". | |
| RS-03 | Rating gap via feedback count | `RS-03 …` (20 000 vs 1 000 ratings) | `SELLER_RATING_GAP` present. | |
| RS-04 | Shipping gap below 24h | `RS-04 …` (36h vs 48h) | No shipping reason. | |
| RS-05 | Not winning, no featured offer | `Preset — NO_FEATURED_OFFER` | `NO_FEATURED_OFFER` with simulate link to the competitive price. | |
| RS-06 | At risk expected price | `Preset — AT_RISK_EXPECTED_PRICE` | `ABOVE_EXPECTED_PRICE` "Lower to €FOEP". | |
| RS-07 | At risk undercut | `Preset — AT_RISK_UNDERCUT` | `COMPETITOR_UNDERCUT` with percent + price = the clear price of the main threat (shipping-adjusted), then gaps vs that offer. | |
| RS-08 | Ineligible price too high | `Preset — INELIGIBLE_PRICE_TOO_HIGH` | `PRICE_TOO_HIGH` "Lower to €threshold" with simulate link. | |
| RS-09 | Ineligible + account health | `Preset — INELIGIBLE_OFFER_NOT_ELIGIBLE` on an account with an open Marketplace health ticket (if one exists) | `ACCOUNT_HEALTH` linking that ticket. | |
| RS-10 | Ineligible, nothing else | `Preset — INELIGIBLE_OFFER_NOT_ELIGIBLE`, no stock/listing tickets | `OFFER_NOT_ELIGIBLE` guidance only. | |
| RS-11 | NOT_FEATURED_MERCHANT / ASIN_NOT_ELIGIBLE | `Preset — INELIGIBLE_NOT_FEATURED_MERCHANT`, `Preset — INELIGIBLE_ASIN_NOT_ELIGIBLE` | Guidance-only reason; no simulate link. | |
| RS-12 | Stock / listing reason | Any Buy Box preset on a SKU that also has an open stock or listing ticket | Reason links to that ticket / tab. | |
| RS-13 | No one-click apply | Any reason | No apply button anywhere. | |
| CP-01 | Competition toggle | `CP-01 …` (variants 1 + 2, full-set session) | Each item row has a toggle; the card loads on demand; a single-item ticket opens expanded. | |
| CP-02 | Card content | `CP-02 …` (4 listed, 2 hidden, 1 not eligible) | Total 6 + eligible 3, featured offer, our price + rank, full competitor list; the same table as *View competitors*. | |
| CP-03 | Stale note | With Not winning open: `CP-03 …` (market 25h old) | "as of" note shown. | |

### 5.4 Notification replay (immediate behaviour) — folder `06`

Check at **T+0** (~30 s: the worker processed the delivery and the issue-ticket debounce ran) and at **T+6 min** (after the follow-up refresh, §2) with `State`. The `deliveries` block of `state` shows the handler outcome.

| ID | Scenario | Steps | Expected T+0 | Expected T+6 min | Current |
|---|---|---|---|---|---|
| NT-01 | Offer change → undercut | `NT setup — Winning`, then `NT-01` | Raw delivery stored; market row replaced; status AT_RISK; history row appended; At risk ticket + OPENED row exist. | Follow-up FOEP fetch ran (real); ticket kept, or resolved if the real FOEP changes the status. | |
| NT-02 | Offer change → our price differs from Categra | `NT setup — Winning`, then `NT-02` (our price `L_OTHER`) | Outside-price insight row written at once; `CATALOG_EVENTS_CREATED` socket within ~3s. | Unchanged. | |
| NT-03 | Same with a Buy Box ticket open | `NT-03 setup`, then `NT-03` (our price 1.05 L) | No insight; `YOUR_PRICE_CHANGED` CHANGED row on the ticket. | Unchanged. | |
| NT-04 | Stale / duplicate notification | `NT-04a` (1 day old); `NT-04b` twice | 04a: delivery `IGNORED stale_or_duplicate_offer_change` (handler). 04b second send: intake answers `duplicate_delivery`; nothing processed. | No change. | |
| NT-05 | PRICING_HEALTH disqualification | `NT-05 setup — Not winning`, then `NT-05` | `pricing_health_issue` set; status INELIGIBLE / PRICE_TOO_HIGH; Ineligible opens; Not winning resolved *Escalated*. | Unchanged unless the real FOEP changes the status. | |
| NT-06 | Offer change with us featured clears health | Right after NT-05: `NT-06` | `pricing_health_issue` cleared, eligibility confirmed; status WINNING / AT_RISK; Ineligible resolved. | Unchanged. | |
| NT-07 | Unknown seller / marketplace | `NT-07a`, `NT-07b` | `UNMATCHED no_connected_seller`; `IGNORED unknown_marketplace`. | — | |
| NT-08 | Hijack via notification | `NT-08 setup` (protected), then `NT-08` | Market row updated; hijack ticket + OPENED row exist. | Unchanged. | |

### 5.5 Market history and trend (§2.3 CAT-3347) — folder `07`

| ID | Scenario | Steps | Expected | Current |
|---|---|---|---|---|
| MH-01 | Row on change only | `BB-21` 3×, then `DV-05` once (from DV baseline) | Exactly 1 new history row for the lowest change (plus the first one if values differed). | |
| MH-02 | Tracked values | In turn: `DV-13` (our price), `DV-01` (Buy Box price), `DV-05` (lowest), `DV-07a` (FOEP), `CP-02` (eligible / total / rank) | One row per change with that value. | |
| MH-03 | Data gap row | `Preset — DATA_STALE` twice | One `UNKNOWN` row with null values, not two. | |
| MH-04 | Trend chart windows | New session: `MH-04 95 days of trend data`, open *View competitors* | 7 / 30 / 90-day toggles show our price vs lowest vs Buy Box price; nothing older than 90 days. | |
| MH-05 | Retention | `MH-05 step 1`, then `MH-05 step 2` | The 91-day row deleted; the 89-day row kept. | |
| MH-06 | Undercut threshold constant | — | 1% everywhere (BB-05, DV-06). | |

### 5.6 Win rate, eligibility and pricing pulse (§2.4 CAT-3348) — folder `07`

`WR-01/02/04 30-day pattern` replaces the subject's history with (oldest → newest): 5 days UNKNOWN, 2 INELIGIBLE PRICE_TOO_HIGH, 2 INELIGIBLE OFFER_NOT_ELIGIBLE, 6 NOT_WINNING, 3 AT_RISK, 12 WINNING (ends now).

| ID | Scenario | Steps | Expected | Current |
|---|---|---|---|---|
| WR-01 | 30-day win rate | `WR-01/02/04 30-day pattern`, open *View competitors* (30 days) | (12+3)/(12+3+6) = 71% (unknown + ineligible excluded). | |
| WR-02 | 7-day win rate | Same, 7 days | Last 7 days are all WINNING → 100%. | |
| WR-03 | Below 7 days of history | Full set: `WR-03 …` (standalone, 5 days) | "Not enough history". | |
| WR-04 | Eligibility timeline | Same as WR-01 | Two ineligible spans with their reasons; consecutive rows with the same reason = one span. | |
| WR-05 | Price rank now vs 7 days ago | Full set: `WR-05/06 …` (variant 1) | Rank 3 seven days ago, rank 1 now → both shown. | |
| WR-06 | Eligible competitors now vs 7 days ago | Same | 5 seven days ago, 2 now (`eligible_offer_count` of our condition). | |
| WR-07 | Rank counts only a valid own offer | `Preset — NO_PRICE` | Rank shows none / not ranked. | |
| WR-08 | CC pricing pulse | Full set: `WR-05/06` + `WR-08 CC pricing pulse — variant 2` + `WR-08 CC pricing pulse — variant 3` | Account 7-day win rate + change vs the previous 7 days on the CC pulse card. | |
| WR-09 | History from day one | Read-only: a live SKU with old converted logs | Shows a win rate (pre-launch logs counted). | |

### 5.7 Hijack (§3 CAT-3355) — folder `05`

Subject: a protected listing (`HJ-00` turns protection on with a clean market). The hijack requests evaluate `UNAUTHORIZED_SELLER` with source `BUY_BOX_REFRESH`, like the refresh does.

| ID | Scenario | Steps | Expected | Current |
|---|---|---|---|---|
| HJ-01 | Unauthorized offer appears | `HJ-00`, then `HJ-01` (SIMSELLER01, MFN, New) | `UNAUTHORIZED_SELLER` (Critical, *Fix listings* group after Main image, no primary action) opens; one ticket per product + channel + marketplace, one item per variant; OPENED row `metadata.sellers` (id, price, fulfillment, condition, firstSeen), `to_value='1'`. | |
| HJ-02 | Other conditions count | `HJ-02` (adds SIMSELLER04 in Used) | Counted as unauthorized. | |
| HJ-03 | Seller joins | After HJ-01: `HJ-03` | Ticket stays; CHANGED `UNAUTHORIZED_SELLER_JOINED`; `firstSeen` of seller 01 is kept. | |
| HJ-04 | Seller leaves, one remains | `HJ-04` | CHANGED `UNAUTHORIZED_SELLER_LEFT`. | |
| HJ-05 | All gone | `HJ-05` | Ticket cleared; RESOLVED cause `MARKET_CHANGE` (*Unauthorized offers gone*), `to_value='0'`. | |
| HJ-06 | Own sellers ignored | `HJ-06` (needs `otherOwnSellerId`) | Not unauthorized. | |
| HJ-07 | Amazon retail ignored | `HJ-07` (`retailSellerId`) | Not unauthorized. | |
| HJ-08 | Hidden offers | `HJ-08` (2 hidden offers) | "2 other offers (seller not visible)"; counted (opens the ticket alone if nothing else). | |
| HJ-09 | Protection on with offers already there | `HJ-09 step 1` (unprotected + SIMSELLER01), then `HJ-09 step 2 — real toggle ON` (or the fact-level alt) | Evaluated at once (source `LISTING_PROTECTION`); ticket opens. If market data is older than 6h, a Buy Box refresh is requested (job logs). | |
| HJ-10 | Protection off | From an open ticket: `HJ-10 — real toggle OFF` (or the alt) | Ticket clears at once; cause `NO_LONGER_TRACKED` (*Protection switched off*). | |
| HJ-11 | Unprotected listing | `HJ-09 step 1` | No ticket. | |
| HJ-12 | Listing unpublished | Open ticket, then `HJ-12` | Cleared *No longer tracked*. | |
| HJ-13 | Data gap | Open ticket, then `HJ-13` (market 25h old) | Ticket held (item stays, no rows). With no ticket open: no ticket opens. | |
| HJ-14 | Hijacker wins the Buy Box | `HJ-14 setup` (protected, Not winning), then `HJ-14` | `WINNER_CHANGED (unauthorized)` on the Buy Box episode; the hijack episode gets no winner row. | |
| HJ-15 | Where it shows | With HJ-01 open | AC card + filters; dialog with the offers + Brand Registry guidance ("Categra can only alert") + link to the report page; CC attention card entry; Catalog activity rows; product overview competitor list marks unauthorized offers (protected listings only). | |

### 5.8 Outside-price insight (§1.3)

| ID | Scenario | Steps | Expected | Current |
|---|---|---|---|---|
| IN-01 | Price changed outside, no ticket | `Preset — WINNING`, then facts `{ "seller": { "listingPrice": {{L_OTHER}} } }` (or `NT-02`) | POINT row `PRICE_CHANGED_OUTSIDE_CATEGRA` (High), from = published price, to = new price, `metadata.previousAmazonPrice`. | |
| IN-02 | Changed to the Categra price | Then facts `{ "seller": { "listingPrice": {{L}} } }` | No insight. | |
| IN-03 | Related ticket open | `DV-13` | No insight; a `YOUR_PRICE_CHANGED` development instead. | |
| IN-04 | Bridge | IN-01 row while an unrelated open ticket exists for that SKU | *Open in Action Center* opens the related open ticket, if any; otherwise no button. | |

### 5.9 Catalog activity section (§1.2, §1.4, §1.5) — folder `08`

Build the feed from §5.1–5.8 plus the backdated events in folder `08`.

| ID | Scenario | Steps | Expected | Current |
|---|---|---|---|---|
| CA-01 | Summary strip | After §5.1 | New issues, fixed (with average time to fix), still open, insights. *Fixed* excludes *Escalated* and *No longer tracked*. | |
| CA-02 | Order | Any mix | Open rows first, then Critical → High → Medium, then newest. | |
| CA-03 | Single row | `CA-03/04 Resolved episode with an update` | Timestamp, severity colour; once resolved "Fixed Mon 16:40 · after 7h 30m · cause". | |
| CA-04 | Episode with updates | Same | "N updates ▸" expands into the timeline with position lines. | |
| CA-05 | Cumulative row | Full set: `CA-05 Cumulative — 3 variants Not winning`, then `CA-05 / BR-05 — 1 of 3 fixed` | "3 SKUs … · 1 fixed · 2 open", expands into per-SKU rows. | |
| CA-06 | Account / marketplace events | `CA-06 / CA-15 Account-level event` | Always single rows. | |
| CA-07 | Muted resolved / insight marker | Any | Resolved rows muted with a green ✓; insights use a neutral marker. | |
| CA-08 | Empty state | Pick a custom range with no rows | "Nothing happened in this period". | |
| CA-09 | Periods | `CA-09 Period presets` | Each preset shows exactly the right set; Last 7 days is the default. | |
| CA-10 | Custom range limit | UI | Custom range up to 365 days back allowed; older not selectable. | |
| CA-11 | "Started yesterday" | `CA-11 Started yesterday`, period Today | Shown with the tag. | |
| CA-12 | Period saved, products reset | UI | Change the period, select products, reload → period kept, product selection cleared. | |
| CA-13 | CC channel / marketplace filters | Full set: `CA-13 Second marketplace` | The page filter narrows the feed. | |
| CA-14 | Product filter tree | UI, full set | Search shows image, name, SKU, ASIN; parent match → parent + all variants; some variants match → only those; exactly one variant → flat row. | |
| CA-15 | Account events hidden with products | After CA-06, select products | Account / marketplace rows disappear. | |
| CA-16 | Visibility | Log in as a user without Action Center view permission or without channel access | Doesn't see the rows. | |
| CA-17 | No duplicates | BB-21, NT-04 | Nothing added. | |
| CA-18 | Deletion cleanup | *Not on real SKUs* (irreversible). Optional, on a disposable duplicated product only. | Its rows gone. | |
| CA-19 | Merge moves rows | *Not on real SKUs*. Optional, on disposable products. | Rows move to the target product. | |
| CA-20 | Partitions | `CA-20 Maintain partitions`, then check `pg_inherits` | Partitions exist 2 months ahead; none older than 365 days. | |

### 5.10 Action Center bridge (§1.6)

| ID | Scenario | Steps | Expected | Current |
|---|---|---|---|---|
| BR-01 | Open ticket, single row | `BB-07`, open the row | *Open in Action Center* opens that ticket's dialog. | |
| BR-02 | Resolved ticket | `BB-14` | No button; audit row only. | |
| BR-03 | Cumulative row | `CA-05` (3 variants) | "Open N in Action Center" → board, counts and breakdown narrowed to exactly those tickets (`ticketKeys`); cards highlighted. | |
| BR-04 | ticketKeys chip | After BR-03 | Shown as a removable chip; removing it restores the board; not stored in saved filters. | |
| BR-05 | Partly open cumulative row | `CA-05 / BR-05 — 1 of 3 fixed` | "Open 2 in Action Center". | |

### 5.11 Live updates and launch history (§1.7)

| ID | Scenario | Steps | Expected | Current |
|---|---|---|---|---|
| LV-01 | Ticket update refetch | CC open in a second tab; `BB-02` | The section refetches in the background with no reload. | |
| LV-02 | `CATALOG_EVENTS_CREATED` | IN-01 / NT-02 | Socket event within ~3s (debounced) → feed shows the insight. | |
| LV-03 | Launch conversion | Read-only on staging data | Pre-launch Buy Box / channel status logs appear as history rows; tickets open at launch have an OPENED row (their buttons work). | |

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
- `tbl_amazon_seller_offers` row `(seller, marketplace, sku)`, full row (or "absent").
- `tbl_amazon_market_offers` row `(marketplace, asin, condition)`, full row (or "absent").
- `tbl_product_buy_box_statuses` row, full row.
- `tbl_product_channels.is_listing_protected` of every product channel row of the product + channel.
- `tbl_issue_tickets` (+ `_items`, `_snoozes`) and `tbl_issue_ticket_events` of the subject's product + channel + marketplace for the Buy Box and hijack types, with original ids.
- Session start time, and the max id of `tbl_catalog_events` / `tbl_product_buy_box_history`.
- On `replaceExistingHistory`: the subject's history rows up to that max id (parked, deleted from the table).

### 6.2 Restore (one transaction)
1. Delete `tbl_catalog_events` rows of the subjects' product scope (account + channel + marketplace + product) with `created_at ≥ session start`, plus rows tagged `metadata.simulationSessionId` or tracked by id.
2. Delete `tbl_product_buy_box_history` rows of the subjects with `id > snapshot max id`, plus the tracked backdated ids; re-insert parked history rows.
3. Delete the Buy Box / hijack ticket events and tickets of the subjects' scope (items and snoozes cascade), then re-insert the snapshot rows with their original ids (generated `ticket_key` is recomputed).
4. Restore the seller offer, market offer and status rows (delete when they were absent) and the protection flags.
5. After commit: emit `ISSUE_TICKETS_UPDATED` + `CATALOG_EVENTS_CREATED`, so open pages refetch. **No** ticket evaluation is triggered (the restored state is already consistent).
6. Clear the Buy Box pending work (`bbx:pending:<seller>:<marketplace>`) and remove the queued / delayed `bbx-refresh` job of each touched seller + marketplace, so a notification follow-up doesn't fire after the restore.
7. Release the subject locks and mark the session restored.

### 6.3 Restore verification
| ID | Check | Expected | Current |
|---|---|---|---|
| CL-01 | `State after restore` vs the `backup.snapshot` saved at start | Identical fact, status and ticket rows; no catalog rows / history since start. | |
| CL-02 | Catalog activity feed / AC board | Same as before the session; no simulated seller ids anywhere. | |
| CL-03 | Next real poll / sweep | No new ticket or catalog row caused by leftovers. | |

### 6.4 Known limits
- A real Amazon change to the same SKU during the session is lost on restore (it gets re-fetched by the next due poll within 6h).
- A real catalog event for the subject's product inside the session window is also deleted (same scope + time), including rows of variants of that product that are not in the session. Keep sessions short.
- Replayed notifications stay in `tbl_amazon_event_raw_deliveries` (logs, 90-day retention; `ApplicationId` `amzn1.sp.solution.categra-simulation`, `NotificationId` `sim-…`).
- A ticket evaluation already queued by a replayed notification (10–30 s debounce) can still run right after a restore; it re-evaluates the restored facts and normally changes nothing.
- `MH-05 step 2` (purge) and `CA-20` run the real cron bodies for all accounts, like the nightly crons.

---

## Appendix A: Relevant code

| Area | File |
|---|---|
| Simulation module, guard, routes | `api/.../listings/buy-box/simulation/buy-box-simulation.module.ts`, `buy-box-simulation.controller.ts` |
| Sessions, facts, replay, backdate, state | `api/.../listings/buy-box/simulation/buy-box-simulation.service.ts` |
| Presets, offer / envelope builders | `api/.../listings/buy-box/simulation/buy-box-simulation.builders.ts` |
| Snapshot and restore | `api/.../listings/buy-box/simulation/buy-box-simulation-snapshot.service.ts` |
| DTOs / types | `api/.../listings/buy-box/simulation/dto/buy-box-simulation.dto.ts`, `buy-box-simulation.types.ts` |
| Simulation constants | `api/.../core/constants/constants.ts` (`CONSTANTS.BUY_BOX_SIMULATION`) |
| Pending work clear (restore) | `api/.../listings/buy-box/buy-box-queue.service.ts` (`clearPending`) |
| Status evaluator | `api/.../listings/buy-box/buy-box-status.evaluator.ts` |
| Fact store, evaluation, history | `api/.../listings/buy-box/buy-box-store.service.ts` (`evaluateAndStore`, `applyAnyOfferChangedToSeller`, `applyPricingHealth`) |
| Refresh job + ticket trigger | `api/.../listings/buy-box/buy-box-refresh.service.ts` (`handleJob`, `triggerIssueTickets`) |
| Notification intake / handler | `api/.../platforms/amazon/events/intake/amazon-notification-intake.service.ts`, `handlers/pricing/buy-box.handler.ts` |
| Notification mappers | `api/.../listings/buy-box/buy-box.mappers.ts` (`fromAnyOfferChanged`, `fromPricingHealth`) |
| Reasons | `api/.../listings/buy-box/buy-box-reasons.ts` |
| History / win rate | `api/.../listings/buy-box/buy-box-history.ts` |
| Catalog issue rows, causes, developments | `api/.../operations/catalog-events/issue-events.service.ts`, `common/lib/utils.ts` (`detectBuyBoxDevelopments`, `findUnauthorizedOffers`) |
| Outside-price insight | `api/.../operations/catalog-events/catalog-insights.service.ts` |
| Hijack signal SQL | `api/.../orchestration/command-center/issue-signals.sql.ts` |
| Protection toggle | `api/.../catalog/products/product.service.ts` (`onListingProtectionChanged`), `PUT /products/set-listing-protection` |
| Crons | `api/.../system/cron/cron.service.ts` (Buy Box `15 * * * *`, reconcile `40 2 * * *`, sweep `0 1 * * *`, partitions `50 0 * * *`) |

## Appendix B: Constants that shape expectations

| Constant | Value |
|---|---|
| `STALE_AFTER_MS` | 24h |
| `POLL_INTERVAL_MS` / `FOEP_MAX_AGE_MS` | 6h |
| `PRICE_EPSILON` | 0.01 |
| `CATALOG_EVENTS.MIN_PRICE_MOVE_PCT` | 1% |
| `NOTIFICATION_DEBOUNCE_MS` | 5 min |
| `ISSUE_TICKET_EVALUATION_DEBOUNCE_MS` | 10s |
| `HISTORY_RETENTION_DAYS` | 90 |
| `CATALOG_EVENTS.RETENTION_DAYS` / `PARTITION_MONTHS_AHEAD` | 365 / 2 |
| `BUY_BOX_HISTORY.MIN_WIN_RATE_DAYS` / `COMPARE_DAYS` | 7 / 7 |
| `BUY_BOX_REASONS` | top 3, shipping gap 24h, rating gap 2 pts or 10× count |
| `CATALOG_EVENTS.SOCKET_DEBOUNCE_MS` | 3s |
| `BUY_BOX_SIMULATION.SESSION_TTL_SECONDS` | 7 days |
| `BUY_BOX_SIMULATION.STALE_AGE_HOURS` | 25 |
