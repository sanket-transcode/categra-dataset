# Buy Box, Hijacking and Catalog Activity: What Is Covered

Scope: the new Command Center **Catalog activity** section, the 4 Buy Box tickets (CAT-3346, CAT-3345, CAT-3347, CAT-3348) and the hijacking ticket (CAT-3355).

---

## 1. Command Center: Catalog activity section

### 1.1 Purpose
- A new section below *Next best actions* that answers "what happened in this period, and what is still open".
- Action Center = what is broken now; Catalog activity = when it broke, how long it stayed broken and how it was fixed.

### 1.2 Data
- One new table, `tbl_catalog_events`, kept **1 year** with monthly partitions (a cron creates and drops them).
- Two row classes:
  - **Issue**: has a ticket key; lifecycle opened → changed → resolved.
  - **Insight**: no ticket key; in V1 only *Price changed outside Categra*.
- A row is written only when something literally changed since the last recorded row for the same subject and type (no duplicates from re-polls or repeated notifications).
- Every row is shown in the UI; nothing hidden is stored.
- All current issue types write rows (connection, health, stock, price, listing, media, Buy Box, hijack, etc.).
- Deleting an account, channel, product or variant removes its rows; a product merge moves the rows to the target product.

### 1.3 Scenarios
| Scenario | Result |
|---|---|
| A SKU enters a ticket | `OPENED` row (with the cause for Buy Box tickets). |
| Its sub type changes, or competition moves (Buy Box / hijack) | `CHANGED` row on the same episode. |
| It leaves the ticket | `RESOLVED` row with the fix direction (e.g. "0 → 25 in stock") and the cause. |
| Same state seen again | Nothing written. |
| Our Amazon price is changed to a value other than Categra's published price, with no related ticket open | *Price changed outside Categra* insight. |
| Same, while a Buy Box / Missing price ticket is open | Recorded as a *your price changed* update on that ticket instead. |
| A SKU has several sub types (stock sync, account / marketplace health) | One episode per subject; a change in the set is a `CHANGED` row. |

**Fix causes shown**
- *Fixed in Categra* (price / stock / listing publish, primary action)
- *Changed on Amazon / Shopify* (outside Categra)
- *Market change* (competitor moved, expected price moved, unauthorized offers gone)
- *Escalated* (moved to a more severe ticket, e.g. At risk → Not winning, Low stock → Out of stock)
- *No longer tracked* (listing disabled / unpublished, protection off)

### 1.4 The section UI
- **Summary strip**: new issues, fixed (with average time to fix), still open, insights.
  - *Fixed* excludes *escalated* and *no longer tracked*.
- **Order**: open rows first, then severity (Critical → High → Medium), then newest.
- **Single row**: timestamp, severity colour, and the fix line once resolved ("Fixed Mon 16:40 · after 7h 30m · cause").
- **Episode with updates**: "N updates ▸" expands into its timeline with position lines.
- **Cumulative row**: the same type on 2+ SKUs becomes one row ("5 SKUs went out of stock · 3 fixed · 2 open") that expands into per-SKU rows.
- Account and marketplace events are always single rows.
- Resolved rows are muted with a green ✓; audit insights use a neutral marker.
- Empty state: "Nothing happened in this period".

### 1.5 Filters
- **Period selector**: Today, Yesterday, Last 7 days (default), Last 30 days, This month, Last month, Custom range (up to 365 days back).
  - The period is saved per user; the product selection resets.
- The page-level CC channel / marketplace filters also apply.
- **Product filter**: searchable tree with image, name, SKU and ASIN.
  - Parent match → parent with all variants.
  - Some variants match → parent with only those variants.
  - Exactly one variant → flat variant row.
  - Account / marketplace events are hidden while products are selected.
- An issue row is in the period when it started, changed or was fixed inside it ("Started yesterday" tag).
- Visibility follows the CC rule: Action Center view permission + channel access.

### 1.6 Action Center bridge
- **Open in Action Center** shows only while the linked ticket is still open; otherwise the row is an audit row.
- Single row → opens that ticket's dialog.
- Cumulative row → "Open N in Action Center" with a `ticketKeys` filter.
  - The board, counts and breakdown are narrowed to exactly those tickets, and the cards are highlighted.
  - It shows as a removable chip and is not saved in saved filters.
- Insight row → opens a related open ticket, if any.

### 1.7 Live updates and history
- The section refetches in the background on ticket updates and on a new `CATALOG_EVENTS_CREATED` socket event.
- At launch, the old Buy Box and channel status logs (and ticket-level history of the other types) were converted into rows, so the feed opens with history.
- Tickets open at launch got an `OPENED` row, so their action buttons work.

---

## 2. Buy Box tickets

### 2.1 CAT-3346: Featured Offer lost, at risk or not won

**Statuses and tickets**
- Every published Amazon SKU + marketplace has a status: Winning, At risk, Not winning, Ineligible, Unavailable, Unknown.
- There are 3 tickets: `BUY_BOX_AT_RISK` (High), `BUY_BOX_NOT_WINNING` (Critical) and `BUY_BOX_INELIGIBLE` (Critical).
- A SKU has at most one Buy Box ticket at a time.
- The ticket sub type is the status reason (e.g. `ABOVE_EXPECTED_PRICE`, `COMPETITOR_UNDERCUT`, `PRICE_TOO_HIGH`).

**Scenarios**
| Scenario | Result |
|---|---|
| Winning → At risk | At risk ticket opens, with the cause stored (expected price or the undercutting offer). |
| Winning / At risk → Not winning | At risk is resolved as *escalated*; Not winning opens with the winner and the gap. |
| Any → Ineligible | The previous ticket is resolved as *escalated*; Ineligible opens with its reason and threshold. |
| Not winning → At risk, Ineligible → Not winning / At risk | The old ticket is resolved and the new one opens. |
| Reason changes inside the same status | The ticket stays open; a *reason changed* event is recorded. |
| Back to Winning | The ticket clears. The cause is *Fixed in Categra* (our price publish), *Market change* (competition moved) or *Changed on Amazon* (price changed outside Categra). |
| Data gap (fetch pending / failed / stale / incomplete) | The ticket is **held**: not cleared, not changed, and no new ticket opens. |
| Listing unpublished, inactive or deleted | The ticket clears as *no longer tracked*. |
| No price / not buyable | The ticket clears as *escalated* when Missing price / Out of stock is open, otherwise *no longer tracked*. |

**Competition developments (while a ticket is open)**
- Market moves are recorded only while a Buy Box ticket is open, as updates on that ticket's episode.
- One update row per evaluation; a price counts as moved only at ≥ 1% from the last recorded value.
- Updates tracked:
  - Buy Box winner changed
  - New competitor
  - New lowest offer
  - Amazon expected price moved
  - Buy Box price moved
  - Competitive price limit moved
  - Your price changed (in Categra or outside)
  - Competitor left
- Each update is kept only when it matters for that ticket's state (e.g. a cheaper competitor is ignored while the offer is ineligible for a high price).
- Every update shows a position line: Buy Box price, lowest price, our price, our rank of N.

**Competition in the Action Center ticket**
- Each ticket item (variant + marketplace) has a toggle row that loads its Competition card on demand; a single item opens expanded.
- The card shows the offer counts (total and Buy Box-eligible), the featured offer, our price and rank, and the full competitor list.
- The competitor table is shared with the product overview *View competitors* dialog.
- Stale data shows an "as of" note.

### 2.2 CAT-3345: Likely reasons and corrective actions

- Each Buy Box ticket item shows the **top 3 likely reasons**, labelled "likely".
- Each reason has one action text and, where possible, a deep link.

| Ticket | Reasons (in rank order) |
|---|---|
| Not winning | Price gap vs winner, above expected price, FBA vs FBM, Prime gap, shipping time gap (≥ 24h), seller rating gap (≥ 2 points or 10× feedback count), stock, listing issue, no featured offer |
| At risk | Above expected price, competitor undercut, fulfillment / Prime / shipping gap vs the undercutting offer, stock |
| Ineligible | Price above Amazon's competitive limit, account health, stock / listing issue, offer not eligible, not a Featured Merchant, ASIN has no Buy Box |

**Actions**
- Price reasons → "Lower your price to €X" with a link that opens the product overview and **auto-opens Simulate price, pre-filled with X**.
- Stock / listing / account health reasons → link to the related ticket or tab.
- Fulfillment, Prime and rating reasons → guidance only.
- No one-click apply (that stays with CAT-3366).

### 2.3 CAT-3347: Competitor price changes

- Competitor moves (undercut, new lowest offer, new competitor, winner change) are recorded as updates on the open Buy Box ticket (see 2.1).
- A **market history** table keeps our price, the Buy Box price, the lowest competing price, the expected price, offer counts and price rank, for **90 days**.
- A row is written only when the status or a tracked value changes; a data gap writes one `UNKNOWN` row.
- The *View competitors* dialog shows a **trend chart**: our price vs lowest vs Buy Box price, for 7 / 30 / 90 days.
- The undercut threshold stays the constant 1%.

### 2.4 CAT-3348: Eligibility and competitive position

- **Market pricing card** (product overview):
  - Win rate for 7 and 30 days
  - Eligibility timeline (ineligible spans with their reason)
  - Price rank now vs 7 days ago
  - Eligible competitors now vs 7 days ago
- **Win rate** = time winning or at risk ÷ time winning, at risk or not winning. Unknown and ineligible time are left out.
- "Not enough history" is shown below 7 days of data.
- **CC pricing pulse card**: account 7-day win rate and its change vs the previous 7 days.
- Price rank counts our offer only when it came back valid; offer counts are for our condition.
- The old Buy Box status log was converted into history rows, so win rate works from day one.

---

## 3. Hijacking ticket (CAT-3355): Unauthorized seller

**Setup**
- New ticket type `UNAUTHORIZED_SELLER`: Critical, in the *Fix listings* group after Main image, with no primary action.
- One ticket per product + channel + marketplace, one item per variant.
- Scope: published, active Amazon listings with an ASIN whose product channel has **Listing protection** on (Details tab toggle).

**What counts as unauthorized**
- Any offer whose seller is not one of the account's own Amazon seller ids (all its Amazon channels), in any condition.
- Amazon's own retail offer is ignored (retail seller ids kept as a dataset per marketplace).
- Offers Amazon counts but does not list are shown as "N other offers (seller not visible)" and count as unauthorized.

**Scenarios**
| Scenario | Result |
|---|---|
| Fresh market data shows ≥ 1 unauthorized offer | Ticket opens, with the sellers stored (id, price, fulfillment, condition). |
| Another unauthorized seller joins / one leaves (at least one remains) | The ticket stays; a *seller joined* / *seller left* update is recorded. |
| No unauthorized offer left | Ticket clears as *Unauthorized offers gone*. |
| Protection switched on | Evaluated at once; offers already there count. Stale market data triggers a Buy Box refresh. |
| Protection switched off | Ticket clears at once as *Protection switched off*. |
| Listing unpublished / inactive / deleted | Ticket clears as *no longer tracked*. |
| Data gap | Ticket is held. |
| Unauthorized seller takes the Buy Box | Recorded as *winner changed (unauthorized)* on the Buy Box ticket, not on the hijack ticket. |

**Where it shows**
- Action Center: ticket card, filters, and a dialog with the unauthorized offers + Brand Registry guidance ("Categra can only alert") and a link to the report page.
- Command Center: attention card entry and Catalog activity rows.
- Product overview: unauthorized offers are marked in the competitor list of protected listings.
