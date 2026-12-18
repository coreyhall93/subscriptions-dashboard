# Subscriptions dashboard

`index.html` is a single self-contained file: inline CSS and JS, with `data/subscriptions.json` embedded verbatim as a `<script type="application/json">` block. There is no build step, no framework, and no network calls. The only external files are the logos in `logos/`, loaded by relative path. Open `index.html` directly or serve the `app/` folder.

If `data/subscriptions.json` changes, the embedded copy has to be refreshed. Re-embed it by replacing the contents of the `#data` script tag. The JSON was embedded unchanged.

## What it does

- **Header.** Shows the known monthly cost of current items: $452.23/mo, which is $5,426.76/yr as an annual equivalent. Only prices that appear in the data are summed. Four current items have no price in the screenshots and are excluded; the header names them: Muse Power, Netflix, Sam's Club Plus and Walmart+. It also shows status counts (17 active, 2 canceling or canceled, 4 expiring, 5 shared/included/linked) and the next renewal (iCloud+ on Dec 23, 2026, $9.99).
- **Keep / Cancel board.** Every subscription has a Keep / Cancel toggle, sorted by monthly cost.
  - Defaults follow current status. Canceling, canceled and expiring items start on Cancel and add $0.
  - A row you have changed is marked "Changed from current".
- **Calculator.** Recalculates live. It shows the kept monthly total, the monthly saving (or "added", if you Keep something that is already canceled) and the current total, each with its ×12 annual equivalent labeled.
  - Annual plans (FloHockey, Hurricanes Hockey Network) are counted at their monthly equivalent, and the calculator says so.
  - It shows how many kept items have no price and are not counted.
  - "Reset to current" restores the defaults.
  - On a phone the calculator is a fixed bar at the bottom; on wide screens it is a sticky sidebar.
- **Persistence.** Only the toggles that differ from the defaults are saved, in `localStorage` under `subs-dashboard:toggles:v1`. Reset clears the key.
- **Linked and duplicate.** Built from the `links` array:
  - Ordinary links become chains: Google AI Pro → YouTube Premium Lite → YouTube Premium Family; Sam's Club Plus → Walmart+ → Paramount+; Verizon Apple Music → Apple Music.
  - Links whose label contains "overlap" or "both" are shown as "vs" pairs instead: iCloud+ vs Google, and FloHockey vs Hurricanes.
  - Duplicates get a plain "Duplicate" tag. Each group shows its combined known cost.
- **All subscriptions by category.** Grouped as AI, AI coding, Streaming, Music, Storage, Apps, Health, Device cover, Membership and Hockey. "AI + storage" goes under AI and "Streaming - hockey" under Hockey.
  - Each row shows the logo, name, a one-line plan detail, price, status and renewal or end date.
  - Tapping a row expands it to show the full detail, what's included, a price breakdown, the card's last 4 digits (taken from the detail text), any links or duplicates, notes and the source screenshot's filename.
- **Insights.** All computed from the data, with no recommendations:
  - AI stack: count, known cost, X/Grok and Muse Power usage, and the Claude Max and Muse Code status.
  - Streaming stack total.
  - Google storage: 36.88 GB of 5 TB is 0.74%. Also the saving if iCloud+ is canceled.
  - Google AI Pro promo step-up: +$10/mo.
  - The YouTube duplicate, with Google's notice quoted and the saving if Family is canceled.
  - The hockey pair.
  - Renewals in the next 30 days in date order, plus items ending in the same window.

Privacy: the JSON contains no member numbers or subscriber IDs, and the page doesn't add any. The only email shown is the Muse Code account email, which the spec allows. Screenshots are named by filename only, not linked.

Style: white background, 1px neutral borders, 6px radius, system font. No gradients, shadows or emoji.

## Logo sources

All are stored locally in `logos/`, and the SVGs were checked to contain no scripts or external references.

| Used for | File | Source |
|---|---|---|
| Claude Max | claude.svg | Simple Icons (latest, via jsDelivr) |
| ChatGPT Pro | openai.svg | Simple Icons |
| X Premium | x.svg | Simple Icons |
| Google AI Pro | google.svg | Simple Icons |
| YouTube Premium Family / Lite | youtube.svg | Simple Icons |
| AppleCare One | apple.svg | Simple Icons |
| Apple Music | applemusic.svg | Simple Icons |
| Apple TV + Peacock bundle | appletv.svg | Simple Icons |
| iCloud+ | icloud.svg | Simple Icons |
| Netflix | netflix.svg | Simple Icons |
| Disney+/Hulu/HBO Max bundle | disneyplus.svg | Wikimedia Commons, `File:Disney+_logo.svg` (not in Simple Icons) |
| Hurricanes Hockey Network, Prime Video Ultra | primevideo.svg | Simple Icons |
| Sam's Club Plus | samsclub.svg | Simple Icons |
| Walmart+ | walmart.svg | Simple Icons |
| Verizon Apple Music | verizon.svg | Simple Icons |
| Paramount+ | paramountplus.svg | Simple Icons |

Downloaded but not currently used: anthropic, googlegemini, hulu, hbomax, amazonprime, meta.

The following use a **plain text wordmark**, because no official SVG could be found in Simple Icons (latest, v5–v13) or Wikimedia Commons: Muse (Muse Power, Muse Code Power), FloHockey, Bear, Crouton, Dazz, Halide, Lose It!, Moonlitt and Structured.

There is also no Peacock streaming logo. Commons only has the NBC peacock, which is a different mark, so the Apple TV + Peacock bundle uses the Apple TV logo alone.

## Data gaps (from the JSON, not filled in)

- **No price in the screenshots:**
  - Current items: Muse Power, Netflix Premium, Sam's Club Plus and Walmart+.
  - Canceling or expiring items: Claude Max, Bear Pro, Dazz Pro, Halide and Moonlitt.
  - The Muse Power note mentions an unverified $20/mo from memory. It is not used.
- **No billing period on the screenshot:** AppleCare One ($49.99), Lose It! Premium ($15.99) and Structured Pro ($14.99). They are counted as monthly, as the data has them, and each row is marked "period not labeled". If any of them is annual, the monthly total is overstated.
- **Google AI Pro** is $9.99/mo on promo. The total uses $9.99, and the $19.99 price after the promo is shown separately.
- **Disney bundle** uses the $34.99 list price. The $37.79 charged with tax is shown in its detail.
- **Prime membership** itself is not in the screenshots. Only the Ultra add-on and the Hurricanes channel are.
- **Walmart+** cost is unknown. It is linked to Sam's Club Plus, but the data doesn't say whether it is included.

## Checks run

- `index.html` exists (about 44 KB). The inline script was extracted and passed `node --check`, and the embedded JSON parses.
- Headless run in jsdom: no runtime errors. All 28 board rows, 5 link groups, 10 categories and 28 expandable rows rendered. Toggling, `localStorage` writes and Reset all behaved correctly. Every logo `src` resolves to a file in `logos/`. No long numeric IDs appear in the rendered text.
- Not done: a visual check in a real browser. No browser was available here, so the layout has not been eyeballed at iPhone width.
