# Dashboard redesign spec (v2, Dec 18, 2026)

Corey's correction: the v1 build was a Keep/Cancel list. That is wrong. This is a
dashboard of his CURRENT subscriptions, assuming everything continues as is.
Keep/Cancel planning is one tab, not the product.

Patterns taken from real subscription dashboards (Rocket Money, Monarch,
TrackMySubs): an overview with totals and category breakdown, a renewals view
(list/calendar of what charges when), a full subscription register with next
payment dates, and alerts. Multiple tabs, not one long page.

## Tabs

1. **Overview** (default, assumes everything continues)
   - KPI row: known monthly total ($452.23/mo from screenshot-priced items),
     annual projection of that, active subscription count (28 total),
     next renewal (iCloud+ Dec 23, $9.99).
   - Spend by category: horizontal bars, monthly amounts per category
     (AI, AI coding, Streaming, Music, Storage, Apps, Health, Device cover,
     Membership, Hockey), computed from the data.
   - Upcoming renewals: next 30 days in date order, with amounts.
   - Top 5 most expensive subscriptions.
   - Status strip: counts of active / canceling or canceled / expiring /
     shared or included, and the names behind each count.
   - Data honesty box: nine items have no price in the screenshots (named);
     Plaid Dec 14 figures exist for Netflix ($29.15/mo) and Muse Power
     ($20/mo) but are unverified for this cycle; Structured and Lose It!
     show no billing period and Plaid history suggests yearly, so the
     $452.23 may overstate by about $28/mo. Estimated corrected total
     about $472.98/mo, still excluding Sam's Club Plus and Walmart+.

2. **Subscriptions**
   - All 28, grouped by category, searchable/filterable by name.
   - Row: real logo (plain text wordmark if none exists), name, one-line
     plan, price and period, next renewal/end date, payment method last 4
     where the screenshot gave one, status.
   - Expand for full plan detail: benefits, usage, price breakdown,
     links/duplicates, notes, source screenshot filename.

3. **Renewals**
   - Timeline grouped by month (Dec 2026, Jan 2027, Feb 2027, ... 2027),
     every renewal/end date in order, monthly subtotal of known charges
     per month, annual plans flagged so the big one-off hits stand out
     (FloHockey Jul 2027, Hurricanes Oct 2027, Sam's Club Apr 2027).

4. **Connections**
   - The linked chains and duplicates from the data's links array:
     Google AI Pro -> YouTube Premium Lite -> duplicates YouTube Premium
     Family; Sam's Club Plus -> Walmart+ -> Paramount+ Essential;
     Verizon Apple Music -> Apple Music; iCloud+ vs Google storage;
     FloHockey vs Hurricanes Hockey Network. Combined known cost per group.

5. **Insights**
   - Computed facts only, no recommendations stated as decisions:
     AI stack cost and usage (X weekly 100%, Grok Bot 83% / Grok Build 17%;
     Muse Power 28% used), Google storage 36.88 GB of 5 TB (0.74%),
     Google AI Pro promo step-up +$10/mo, Claude Max ends Dec 19 2026,
     Muse Code Power canceled but active to Jan 8 2027, hockey pair,
     YouTube duplicate with Google's notice quoted.

6. **Planner**
   - The Keep/Cancel mix-and-match from v1, moved here. Toggles default to
     current status, live calculator, persist. Planning only, nothing here
     cancels anything with a provider.

## Rules (unchanged from v1)
- Data is data/subscriptions.json, embedded or read as-is. No invented
  prices. No member numbers or subscriber IDs anywhere.
- Real logos only (app/logos/ already holds them); plain text wordmark
  where no official logo exists. Never a drawn substitute.
- Plain Vercel/shadcn style: white, black text, 1px neutral borders,
  no gradients, no glass, no emoji, plain copy. Mobile-first for iPhone.
- Annual plans shown at monthly equivalent only where labeled as such;
  in Renewals they show at their real annual amount.
