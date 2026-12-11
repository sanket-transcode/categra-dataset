## 1. Objective

Today a competitor is a Buy Box threat only on price: it must be at least 1% cheaper and in the same or a better Prime tier. FBA vs FBM is ignored, and a better-shipping competitor at the same or a slightly higher price is never a threat. Example: we sell at 100 with FBM, an FBA·Prime seller lists at 101, and the system stays silent.

This plan replaces that with one rule that weighs price and shipping together. The same rule is used for:
- the Buy Box status
- the likely reasons and recommended fix price
- ticket fix-state
- catalog events
- the product overview
- the Action Center and Command Center
- the price simulator

## 2. The rule

### 2.1 Shipping credit

Every shipping profile (`AMAZON_SHIPPING_PROFILES`) carries a **shipping credit %**: an estimate of how much more customers, and Amazon, accept paying for that shipping. Amazon does not publish this, so the values are estimates, tunable in one place.

| Profile | Rank | Shipping credit |
|---|---|---|
| FBA · Prime | 6 | 10% |
| FBA · Regional Prime | 5 | 8% |
| FBA | 4 | 6% |
| FBM · Prime (Seller Fulfilled Prime) | 3 | 5% |
| Prime, fulfillment unknown | 3 | 5% |
| FBM · Regional Prime | 2 | 3% |
| Regional Prime, fulfillment unknown | 2 | 3% |
| FBM | 1 | 0% |
| Unknown | – | null: takes the other side's credit, so only price is compared |

`rank` stays for "ships better" labels and sorting. The credit is what threat decisions use.

### 2.2 Adjusted price and threat

```
adjusted price = landed price × (1 − shipping credit)
threat         = competitor adjusted price < our adjusted price − PRICE_EPSILON
```

- **Who counts as a competitor:** unchanged, any seller id other than the listing channel's seller.
- **Same shipping:** reduces to "any lower price is a threat".
- **Ties:** same adjusted price is not a threat.
- **Removed:** `AT_RISK_UNDERCUT_PCT` (1%).
- **Kept:** `PRICE_EPSILON` (0.01), which only absorbs rounding.

### 2.3 Worked cases

| Us | Them | Adjusted: us vs them | Result |
|---|---|---|---|
| FBM 100 | FBA·Prime 101 | 100 vs 90.90 | Threat: better shipping |
| FBM 100 | FBA·Prime 112 | 100 vs 100.80 | No threat: too pricy for the better shipping to make up |
| FBA·Prime 100 | FBM 95 | 90 vs 95 | No threat |
| FBA·Prime 100 | FBM 89 | 90 vs 89 | Threat: cheap enough to make up for worse shipping |
| FBM 100 | FBM 99.50 | 100 vs 99.50 | Threat: undercut |
| FBM 100 | FBM 100 | Equal | No threat |
| Unknown 100 | FBA·Prime 99 | Price only: 100 vs 99 | Threat: undercut |
| FBA·Prime 100 | Unknown 99 | Price only: 100 vs 99 | Threat: undercut |

### 2.4 Threat kind

A threat is labelled by what tipped it, judged on the actual (unadjusted) landed price:

| Kind | When |
|---|---|
| `PRICE` | Their landed price is lower than ours. A better-shipping offer that is also cheaper counts here; its shipping is listed as a supporting reason. |
| `SHIPPING` | Their landed price is the same or higher, and their shipping ranks above ours. |

### 2.5 Main threat

When several competitors are threats, the main threat is the one with the **lowest adjusted price**. It is the offer that reasons, catalog causes and the Competition card name. This also fixes a bug: today the reason and the cause name the cheapest seller of any tier, which may not be the seller that triggered AT_RISK.

### 2.6 Price that clears the threat

```
our landed ≤ their landed × (1 − their credit) ÷ (1 − our credit) − PRICE_EPSILON
listing price = that landed − our shipping (never below 0)
```

Example: FBM 100 vs FBA·Prime 101 gives 101 × 0.90 ÷ 1.00 = 90.90, so "Lower to 90.89, or move to FBA". The same formula is used for the Simulate link, the fix chips and fix-state.

## 3. Shared building blocks

### 3.1 Webapp (done)

- `webapp/src/lib/constants.ts`: `AMAZON_SHIPPING_PROFILES[*].shippingCreditPct` replaces `weight`.
- `webapp/src/types/product.types.ts`: `AmazonShippingProfile.shippingCreditPct: number | null`.
- `webapp/src/lib/buy-box.ts`: `shippingCreditFraction(profile, fallback)`. An unknown profile takes the fallback's credit.
- `simulatePriceDialog.tsx`: the fulfillment score is now `W_PRICE × credit`, so a 10% credit scores like a 10% lower price, the same trade the threat rule makes. Unknown competitors use our credit.

### 3.2 Webapp (done)

New helpers in `webapp/src/lib/buy-box.ts`, mirroring the API (§3.3):
- `adjustedLandedPrice(landed, profile, fallback)`
- `offerThreat(theirs, ours)` → `{ isThreat, kind, clearPrice }`
- `mainThreat(offers, ours)`

### 3.3 API

1. **Constants** (`api/apps/api-main/src/core/constants/constants.ts`):
   - Add `AMAZON_SHIPPING_PROFILE_KEYS`, `AMAZON_SHIPPING_PROFILES` (key, fulfillmentType, prime, rank, shippingCreditPct) and `AMAZON_SHIPPING_PROFILE_BY_COMBINATION` (12 keys), copied from the webapp.
   - Remove `BUY_BOX_THRESHOLDS.AT_RISK_UNDERCUT_PCT`.
   - Remove `CONSTANTS.BUY_BOX_PRIME_RANK` once nothing reads it.
2. **Helpers** (`api/apps/api-main/src/common/lib/utils.ts`), one implementation used everywhere:
   - `shippingProfileOf(fulfillmentType, prime)`
   - `adjustedLanded(landed, profile, fallback)`
   - `offerThreat(offer, ours)` → `{ isThreat, kind, clearLanded }`
   - `mainThreat(offers, ours, sellerPartnerId)` → threat offer + kind + clear price, or null
   - `ours` = `{ landed, fulfillmentType, prime }`.
3. **Remove the three hand-copied rules:**
   - `isUndercut` in `buy-box-status.evaluator.ts`
   - `isUndercut` in `issue-ticket-fix-state.service.ts`
   - the `undercutLimit` / Prime-rank filter in `detectBuyBoxDevelopments`
   - `PRIME_RANK` export of the evaluator and `primeRank` in `buy-box-reasons.ts`

## 4. Status, reasons and tickets (API)

### 4.1 Status evaluator (`buy-box-status.evaluator.ts`)

- New enum value `BUY_BOX_STATUS_REASONS.COMPETITOR_BETTER_SHIPPING` (`global-enums.ts`). Add it to `ISSUE_TICKET_PRICE_FIXABLE_BUY_BOX_REASONS`, since price can still clear it (§2.6).
- When we hold the Featured Offer, reasons are tried in this order:
  1. `ABOVE_EXPECTED_PRICE` (unchanged)
  2. `COMPETITOR_UNDERCUT`: main threat of kind `PRICE`
  3. `COMPETITOR_BETTER_SHIPPING`: main threat of kind `SHIPPING`
  4. otherwise `WINNING`
- Our side comes from `sellerOffer.fulfillmentType` and `sellerOffer.primeEligibility`, both already in `EvaluatorSellerOffer`.
- NOT_WINNING, INELIGIBLE, UNAVAILABLE and UNKNOWN are unchanged. Shipping threats never change those statuses.

### 4.2 Likely reasons (`buy-box-reasons.ts`)

- **New reason code:** `SHIPPING_PROFILE_GAP` replaces `FULFILLMENT_GAP` and `PRIME_GAP`.
  - Params `{ rivalProfile, ourProfile }` (profile keys); the webapp renders them with `shippingProfileText`.
  - Shown when the rival's rank is above ours.
  - Fixes the "has Prime (you don't)" text when we have Regional Prime, and frees one of the `TOP_COUNT` (3) slots.
- **NOT_WINNING ladder** (rival = the winner):

| Winner vs us | Reasons in order | Fix link |
|---|---|---|
| Cheaper, ships better | `PRICE_GAP`, `SHIPPING_PROFILE_GAP` | Simulate at the clear price (§2.6) |
| Cheaper, same or worse shipping | `PRICE_GAP` | Simulate at the clear price |
| Same price or pricier, ships better | `SHIPPING_PROFILE_GAP` first | Simulate at the clear price, plus a hint to upgrade fulfillment in Seller Central |
| Pricier, same or worse shipping | Rating, stock, listing (as today) | As today |

  `PRICE_GAP`'s `price` param moves from "winner landed − our shipping" to the clear price. When shipping is equal the two are the same.
- **AT_RISK ladder:**
  - `COMPETITOR_UNDERCUT`: the main threat, not the cheapest seller of any tier. Params `price` (clear price, no 1% buffer), `competitorPrice` and `percent`. `SHIPPING_PROFILE_GAP` and `SHIPPING_TIME_GAP` follow.
  - `COMPETITOR_BETTER_SHIPPING` (new): params `{ rivalProfile, ourProfile, competitorPrice, price }`, link `SIMULATE_PRICE` at the clear price. `SHIPPING_TIME_GAP` follows.
- `SHIPPING_TIME_GAP` and `SELLER_RATING_GAP` keep their rules. They are supporting reasons only.
- `buy-box-read.service.ts` (the `buildBuyBoxReasons` input) already sends `ourFulfillment` and `ourPrime`. No change.

### 4.3 Ticket fix-state (`issue-ticket-fix-state.service.ts`)

- **`COMPETITOR_UNDERCUT`:** target = clear landed of the main threat (`targetType` `LOWEST_COMPETITOR`, unchanged). Reached when no threat remains at our landed price.
- **`COMPETITOR_BETTER_SHIPPING`** (new branch): new fix reason `SHIPPING_DISADVANTAGE` (`IssueTicketFixReason`). Target = clear landed, new `targetType` `SHIPPING_ADJUSTED_PRICE`. Reached when no threat remains.
- **NOT_WINNING:** the target becomes the clear landed against the winner (equal to the winner's landed when shipping is equal).
- The fix-state row query needs our `fulfillment_type` next to `prime_eligibility`.
- Fulfillment is changed in Seller Central, not in Categra. So a shipping change on either side resolves the ticket on the next Buy Box refresh, as a market or channel change.

### 4.4 Ticket sub-type and presenting

- AT_RISK tickets gain sub-type `COMPETITOR_BETTER_SHIPPING`, with the same severity as `COMPETITOR_UNDERCUT`.
- `issue-ticket-presenting.service.ts`: add the new reason wherever the AT_RISK reasons are listed. The `extras.targetType` label (Buy Box ticket target label decisions) gets `SHIPPING_ADJUSTED_PRICE`.

## 5. Catalog events (API)

### 5.1 Position (`buildBuyBoxPosition`, `issue-events.service.ts` around line 535)

- Store `ourFulfillment` next to `ourPrime` (the row already has `fulfillment_type` for our offer; add it to the select if missing).
- Store `mainThreat: { sellerId, kind, landed, fulfillmentType, prime } | null`.
- `lowestCompeting` and `lowestSellerId` stay for the position line ("Lowest competitor price").
- Old rows without these fields read as null.

### 5.2 Cause (`buildBuyBoxCause`)

- **AT_RISK:** `{ reason, threat: position.mainThreat, gap }`. The `undercut` key is kept as an alias for old rows, so the webapp reads `threat ?? undercut`.
- **NOT_WINNING:** add `shipsBetter: boolean` (winner's rank above ours).

### 5.3 Developments (`detectBuyBoxDevelopments`)

| Code | Change |
|---|---|
| `NEW_COMPETITOR` | AT_RISK: joined sellers that are threats (§2.2). NOT_WINNING: unchanged (all joined). |
| `YOUR_SHIPPING_CHANGED` (new) | Our profile changed between rows, e.g. lost Prime, or FBA → FBM fallback. AT_RISK and NOT_WINNING. |
| `COMPETITOR_SHIPPING_UPGRADED` (new) | A recorded competitor's rank went up and it is now a threat. AT_RISK and NOT_WINNING. |
| `NEW_LOWEST_OFFER` and the rest | Unchanged. `MIN_PRICE_MOVE_PCT` stays: it only stops one-cent repricer moves from flooding the timeline. |

## 6. Webapp surfaces

### 6.1 Product overview

- **Competitor table** (`components/buy-box/competitor-offers-table.tsx`): a "Threat" chip on threat rows, with the kind in the tooltip ("Cheaper" / "Ships better"). The table needs our offer (landed + profile) as a prop.
- **Buy Box card** (`marketPricingCard.tsx`): a threat count chip next to our shipping label. It opens the competitors dialog, the same way the unauthorized-sellers count chip does.
- **Guidance** (`Buy_Box_Guidance_AT_RISK_*` in `lib/buy-box.ts`): new `AT_RISK_COMPETITOR_BETTER_SHIPPING` text. The undercut text drops "equal or better delivery".
- **Simulate dialog:** done for scoring (§3.1). The deep link already opens at the reason's `price`, which becomes the clear price.

### 6.2 Action Center

- **Sub-type:** `ActionCenter_SubType_COMPETITOR_BETTER_SHIPPING` ("Competitor ships better") chip.
- **Fix state:** `ActionCenter_FixReason_SHIPPING_DISADVANTAGE` and `ActionCenter_ContextBar_FixHint_SHIPPING_DISADVANTAGE` ("Lower to {{price}} or upgrade fulfillment in Seller Central"), plus an icon in `fix-state-note.tsx`.
- **Competition card** (`buy-box-ticket-competition.tsx`):
  - Threat chips on rows, as in the competitor table.
  - The featured line keeps using `shippingProfileText`.
  - Reason texts for `SHIPPING_PROFILE_GAP` and `COMPETITOR_BETTER_SHIPPING`.
- **Target label:** add `SHIPPING_ADJUSTED_PRICE` ("Price to offset shipping").

### 6.3 Command Center

- **Catalog activity** (`command-center/_lib/catalog-activity.ts`):
  - AT_RISK cause reads `threat ?? undercut`. Text by kind:
    - `Catalog_Cause_AT_RISK` ("a competitor at {{price}} undercuts you")
    - `Catalog_Cause_AT_RISK_SHIPPING` ("a competitor ships better ({{fulfillment}}) at {{price}}")
  - NOT_WINNING with `shipsBetter` and gap ≤ 0: `Catalog_Cause_NOT_WINNING_SHIPPING` ("the winner ships better ({{fulfillment}})").
  - New development texts for `YOUR_SHIPPING_CHANGED` ("Your shipping changed {{from}} → {{to}}") and `COMPETITOR_SHIPPING_UPGRADED`.
  - The position line adds "Your shipping {{profile}}".
- **Attention text** (`command-center.ts` AT_RISK insight): "…or a competitor is cheaper or ships better".

### 6.4 Translations

Every new key goes into all 5 languages (english, german, french, spanish, romanian), in `common.ts`, `action-center.ts` and `command-center.ts`.
- **Remove:** `Buy_Box_Reason_Title/Text_FULFILLMENT_GAP` and `_PRIME_GAP`.
- **Add:** the `_SHIPPING_PROFILE_GAP` and `_COMPETITOR_BETTER_SHIPPING` texts.

## 7. Execution steps

| # | Step | Repo |
|---|---|---|
| 0 | Shipping credits replace `weight`; simulator scores credits (§3.1) | webapp, done |
| 1 | Profile table, credits and threat helpers; remove `AT_RISK_UNDERCUT_PCT` (§3.3) | api, done |
| 2 | Evaluator: new AT_RISK reason order (§4.1) | api, done |
| 3 | Reasons ladder: `SHIPPING_PROFILE_GAP`, main threat, clear prices (§4.2) | api, done |
| 4 | Fix-state: shared threat check, `SHIPPING_DISADVANTAGE`, new target type (§4.3) | api, done |
| 5 | Sub-type and presenting (§4.4) | api, done (sub-type = status reason, no code needed) |
| 6 | Catalog events: position fields, cause, developments (§5) | api, done |
| 7 | Webapp helpers (§3.2), overview (§6.1), Action Center (§6.2), Command Center (§6.3), translations (§6.4) | webapp, done |
| 8 | Dev simulation presets (`buy-box/simulation/*`): `AT_RISK_BETTER_SHIPPING`, `NOT_WINNING_BETTER_SHIPPING` | api, done |

Steps 1–6 can ship before step 7: the webapp falls back to the raw reason code until its texts exist. A Buy Box refresh re-evaluates every listing, so no backfill is needed. Open AT_RISK tickets move to the new reasons on their next evaluation.

## 8. Decisions and edge cases

- **No price buffer.** A competitor whose repricer hovers right at the break-even price can open and close AT_RISK. Accepted for simplicity; if it gets noisy, add a buffer in one place (the threat helper).
- **Unknown data:**
  - Unknown profile on either side: price only.
  - Our landed price unknown: no threats; the status is UNAVAILABLE / UNKNOWN anyway.
  - Competitor landed price unknown: skipped.
- **Own other channels** still count as competitors (competitor seller rule). Unauthorized sellers keep their own mark on top.
- **Credits are estimates.** Amazon's algorithm is not public. Retune the table only; the rule, helpers and texts stay.
- **Other shipping factors stay supporting reasons, not threats:** delivery time (`SHIPPING_TIME_GAP`, ≥ 24 h shorter) and seller rating.

## 9. Appendix: file index

| Area | Files |
|---|---|
| API constants and types | `api/.../core/constants/constants.ts`, `core/constants/global-enums.ts`, `core/types/buy-box.type.ts`, `core/types/issue-ticket.type.ts` |
| API helpers | `api/.../common/lib/utils.ts` (`buildBuyBoxPosition`, `buildBuyBoxCause`, `detectBuyBoxDevelopments`, new threat helpers) |
| API Buy Box | `modules/app/catalog/products/listings/buy-box/buy-box-status.evaluator.ts`, `buy-box-reasons.ts`, `buy-box-read.service.ts`, `simulation/*` |
| API tickets and events | `modules/app/system/operations/issue-tickets/issue-ticket-fix-state.service.ts`, `issue-ticket-presenting.service.ts`, `catalog-events/issue-events.service.ts` |
| Webapp shared | `webapp/src/lib/constants.ts`, `lib/buy-box.ts`, `types/product.types.ts` |
| Webapp surfaces | `components/buy-box/competitor-offers-table.tsx`, `buy-box-ticket-competition.tsx`, `productOverView/_components/marketPricingCard.tsx`, `simulatePriceDialog.tsx`, `command-center/_lib/catalog-activity.ts`, `action-center/_lib/*`, `components/issue-tickets/context-bar/fix-state-note.tsx` |
| Translations | `webapp/src/services/translationServices/*/common.ts`, `action-center.ts`, `command-center.ts` (5 languages) |
