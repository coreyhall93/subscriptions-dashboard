# Subscriptions dashboard - build spec for Claude Code

Data: `data/subscriptions.json` (source of truth, extracted from Corey's screenshots Dec 18, 2026). Screenshots: `screenshots/`.

## What it is
A single Space in the Muse app: every subscription Corey pays for, shares, gets included, or has already canceled, in one place, so he can decide what to keep and cancel.

## Design
- Vercel / shadcn style. White background, black text, 1px neutral borders, small radius, no gradients, no glass, no emoji, no decorative blobs. It should look like a billing console, not a landing page.
- Real provider logos for each subscription (official logo files / Simple Icons / brand assets). No drawn substitutes, no initials-in-a-circle fallbacks for major brands. If a logo cannot be sourced, leave a plain text wordmark.
- Plain copy. Short labels, real numbers. No marketing language.

## Layout
1. Header row: total known monthly cost of active subscriptions, count active / canceling / expiring, next renewal date and what it is.
   - Totals must only sum prices actually in the data. Items with no price in the screenshot are listed as "price not in screenshot" and excluded from the total, with the excluded count shown next to the total.
2. Mix and match board (the main tool):
   - Every subscription is a row with a Keep / Cancel toggle (default: current status).
   - Sticky footer/sidebar recalculates live: monthly total if kept, monthly total saved if canceled, new total.
   - Annual plans show both the annual price and monthly equivalent; the calculator uses monthly equivalent and labels it.
   - Canceled/expiring items start in the Cancel column and add $0.
   - A "Reset to current" button.
3. Linked / duplicate view:
   - Show the chains from `links` in the data as simple connected rows: Sam's Club Plus -> Walmart+ -> Paramount+ Essential; Google AI Pro -> YouTube Premium Lite (duplicates YouTube Premium Family); Verizon -> Apple Music; iCloud+ vs Google storage overlap; FloHockey vs Hurricanes Hockey Network.
   - Flag duplicates with a plain "Duplicate" tag, not a warning banner.
4. All subscriptions, grouped by category (AI, AI coding, Streaming, Music, Storage, Apps, Health, Device cover, Membership, Hockey):
   - Each item: logo, name, plan detail, price, status (Active / Canceling Dec 19 / Canceled, active until Jan 8 / Expiring / Shared / Included), renewal or end date.
   - Individual plan details from the screenshots go in an expandable detail row (benefits, usage, payment method last-4 where shown). Do NOT show full member numbers, subscriber IDs, or account emails except Muse Code (coreyhall93@gmail.com, already public-facing) - omit Sam's Club member number and Disney/HBO subscriber IDs entirely.
5. Insights panel, computed from the data, each one line with the numbers behind it:
   - AI stack count and combined known cost, with usage where known (X at 100%, Grok Bot 83%; Muse Power at 28% with 1B extra tokens untouched; Claude Max canceling Dec 19; Muse Code Power canceled).
   - Streaming stack combined known cost.
   - Google storage: 36.88 GB used of 5 TB.
   - YouTube duplicate, from Google's own notice.
   - Renewals in the next 30 days, in date order.
   - No recommendations stated as decisions. Show the fact and the saving if canceled; Corey decides with the toggles.

## Interaction / state
- Keep/Cancel toggles persist in the Space's widget/artifact state so Corey can leave and come back.
- No external network calls for prices. Everything comes from the JSON.
- Mobile first: it will be read on iPhone. Rows stack, calculator sticks to the bottom.

## Out of scope
- No cancel buttons that act on real accounts. This is a planning tool only.
- No price lookups, no guessed prices.
