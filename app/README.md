# Subscriptions dashboard (v3 design)

v2 follows `DASHBOARD-SPEC.md` (Dec 18, 2026). It is a dashboard of the **current** subscriptions, assuming everything continues as is. The v1 Keep/Cancel list is now just one tab, the Planner.

`index.html` is a single self-contained file. CSS and JS are inline, and `data/subscriptions.json` is embedded byte-for-byte in a `<script type="application/json" id="data">` block. There is no build step and no framework. The only network request is the Geist font stylesheet from the Fontsource CDN (see Type below); if it cannot load, the page falls back to the system sans font and everything else still works. The only other external files are the logos in `logos/`, loaded by relative path. Open `index.html` directly or serve the `app/` folder.

If `data/subscriptions.json` changes, refresh the embedded copy by replacing the contents of the `#data` script tag. Every number on the page is computed from it at load time.

"Current" means status is not canceling, canceled or expiring. That covers 17 active items plus 5 shared, included or linked items. The date is the later of today and the data's `as_of` (Dec 18, 2026).

## Tabs

The tabs are an ARIA tablist: arrow keys, Home and End all work. The selected tab is in the URL hash (`#renewals`, `#calendar`, `#planner`, ...), so links and reloads keep it. With no hash it opens on Overview. On a phone the tab bar sticks to the top and scrolls sideways.

1. **Overview** (default)
   - KPIs:
     - Known monthly total $452.23 (18 priced items).
     - Annual projection $5,426.76 (monthly x 12, annual plans at their monthly equivalent).
     - 17 active of 28.
     - Next renewal: iCloud+ on Dec 23, $9.99.
   - **Spend by category:** horizontal bars of known monthly spend for current items.
     - AI $239.99, AI coding $0, Streaming $89.96, Music $13, Storage $9.99, Apps $14.99, Health $15.99, Device cover $49.99, Membership $0, Hockey $18.32. These sum to $452.23.
     - "AI + storage" is grouped under AI, and "Streaming - hockey" under Hockey.
     - Each bar lists its unpriced items. Hover a bar for its breakdown.
   - **Next 30 days:** renewals and end dates through Jan 17, in date order. Known charges total $329.95, and 2 items have no price.
   - **Top 5 by monthly cost:** ChatGPT Pro, AppleCare One, the Disney bundle, X Premium, YouTube Premium Family.
   - **Status strip:** 17 active, 2 canceling or canceled, 4 expiring, 5 shared/included/linked, with the names behind each count.
   - **What the total does and doesn't include:**
     - The 9 unpriced items, by name.
     - The Plaid Dec 14 figures (Netflix $29.15/mo, Muse Power $20/mo), unverified.
     - Structured Pro and Lose It! with no billing period shown. If they are yearly, the total overstates by $28.40/mo.
     - An estimated corrected total of about $472.98/mo, which still excludes Sam's Club Plus and Walmart+.
2. **Subscriptions:** all 28, grouped by category with a known subtotal for each.
   - Search by name, provider or category, and filter by status (All / Active / Ending / Shared).
   - Each row shows: logo, name, a one-line plan description, price and period, renewal or end date, the card's last 4 digits where the screenshot showed them, and status.
   - Expand a row for the full detail: what's included, price breakdown, payment, links and duplicates (from `links`), notes, provider and source screenshot filename.
3. **Renewals:** a 12-month timeline (Dec 18, 2026 to Dec 17, 2027) grouped by month.
   - Each month shows a subtotal of known charges and a count of unpriced charges. The 12-month known total is $4,260.24.
   - Monthly plans repeat on the same day each month from the screenshot date, marked **Projected**.
   - Annual plans show once at their real annual amount, tagged **Annual** and in bold: FloHockey $119.88 in July, Hurricanes $99.99 in October. Sam's Club Plus shows in April, tagged Annual with no price.
   - Items whose period is not labeled (AppleCare One, Lose It!, Structured Pro) show once, tagged **Period not labeled**.
   - End and expiry dates show with "No charge".
   - Google AI Pro and Verizon Apple Music have no charge date in the screenshots. A note says so, and they are not placed on the timeline.
4. **Calendar:** a month grid of the same renewals and end dates, one month at a time, from the current month through the same month a year on (Dec 2026 to Dec 2027, 13 months). Added Dec 18, 2026 after Corey asked for a calendar or task-timeline view.
   - **Moving between months:** the arrow buttons step one month, and the strip of month pills jumps to any month. The arrows stop at Dec 2026 and Dec 2027.
   - **Day cells name every subscription.** Dots alone were rejected (Corey, Dec 18, 2026), so each renewal or end date in a day cell shows the subscription's logo tile and its short name, with the amount under it. At 1000px and wider each one is a mini-row (tile, name, amount) tinted in that subscription's brand colour with a colour bar on the left. On a phone it is the compact form: tile, name, amount stacked, with a hairline between two items on the same day.
   - **Consistent identity.** A subscription uses the same tile, colour and short name in every month, and the same tile as the list and the other tabs. Where there is no official logo the tile is the name's first letter in the grid and the wordmark in the list. The short names (for example "Disney+", "Prime Video", "Muse Code") are display labels only; the full names are in the list below.
   - **Amounts and flags.** An unpriced charge says "no price". An annual plan shows its real yearly amount with an "annual" flag. End dates say "ends" or "expires" in amber with an amber ring or bar; within 7 days of today they are red. A day with more than one priced charge shows the day's total at wide widths. Today is a green circle, and days before today are dimmed. A legend sits under the grid.
   - **Timeline list:** under the grid on a phone, beside it at 1000px and wider. It lists the shown month's entries in date order on a rail, grouped by day. Each row has the logo tile, name, a status pill, and the amount at its real billing amount. Annual plans show the full annual amount in bold with an **Annual** tag and "per year". Repeats of monthly plans are tagged **Projected**, and unlabeled periods **Period not labeled**, both exactly as on Renewals. End dates show "No charge" with an amber **Ends** or **Expires** tag, red with "tomorrow" or "in N days" when within 7 days.
   - **Tapping a day** highlights that day in the list and scrolls it into view. Tap it again to clear.
   - **Same events as Renewals.** Both tabs use one `buildEvents(end)` function. Renewals keeps its 12-month window (to Dec 17, 2027, still $4,260.24). The Calendar runs the same projection to the end of its last month (Dec 31, 2027), so December 2027 is a full month here and a partial one on Renewals.
   - Google AI Pro and Verizon Apple Music have no charge date in the screenshots, so they are not on the calendar. A note under the grid says so.
5. **Connections:** chains and pairs from `links`, each with its combined known cost.
   - Google AI Pro → YouTube Premium Lite → YouTube Premium Family, with the duplicate tagged ($36.98).
   - Sam's Club Plus → Walmart+ → Paramount+ ($0 known, 2 without price).
   - Verizon Apple Music → Apple Music ($13).
   - iCloud+ vs Google AI Pro ($19.98).
   - FloHockey vs Hurricanes ($18.32).
6. **Insights:** computed facts only, with no recommendations.
   - AI stack cost and usage (X weekly usage at 100%: Grok Bot 83%, Grok Build 17%; Muse Power 28% used).
   - Claude Max ends Dec 19, 2026.
   - Muse Code Power is canceled but active until Jan 8, 2027.
   - Google storage: 36.88 GB of 5 TB (0.74%).
   - Google AI Pro promo step-up: +$10/mo, which would make the total $462.23.
   - Hockey pair: $219.87/yr.
   - YouTube duplicate, with Google's notice quoted.
   - Streaming stack.
   - Amounts with no billing period label.
7. **Planner:** the v1 Keep/Cancel board and calculator, moved here unchanged in behavior.
   - Toggles default to current status. The calculator updates live.
   - Changes persist in `localStorage` under the same key as v1 (`subs-dashboard:toggles:v1`), so saved toggles carry over. "Reset to current" clears it.
   - The calculator is a bottom bar on a phone and a sticky sidebar on wide screens. It only appears on this tab.
   - Planning only. Nothing here cancels anything with a provider.

## Data rules

- The JSON was embedded unchanged. No prices were invented. Unpriced items say "Price not in screenshot" and are left out of every total.
- **The only figures not from the JSON** are the two Plaid amounts and the "Structured and Lose It! may be yearly" adjustment. Both are stated in `DASHBOARD-SPEC.md`. They are constants at the top of the script (`PLAID_UNVERIFIED`, `MAYBE_YEARLY`), appear only in the Overview's "doesn't include" box, are labeled unverified, and are never added to the main total, the timeline or the Planner.
- Projected renewal dates are computed from screenshot dates. They are not new data.
- There are no member numbers or subscriber IDs anywhere. The only email shown is the Muse Code account email, which the v1 spec allows. Screenshots are referenced by filename only.

## Design direction (v3 redesign, Dec 18, 2026)

Corey rejected the plain white, hairline-border look, so the visual design was redone from scratch. Content, numbers and behavior are the same as v2. `DASHBOARD-SPEC.md` still lists the old "plain Vercel/shadcn" style rule; that one line is superseded by this section, the rest of the spec stands.

**Direction: a warm ledger.** Paper-colored background, white cards with soft shadows and large radii, and one deep evergreen used for the things that matter most.

- **One hero, then detail.** The Overview opens on a dark green card with the monthly total set very large, and the other three KPIs sit inside it. The number Corey opens the page for is readable at arm's length on a phone. The Planner calculator reuses the same green so "the money" always looks the same.
- **Color comes from the brands.** Each real logo file sits as a white glyph on a tile in that brand's color, like an app icon, so a list is scannable by color before reading. The interface itself stays neutral plus green so the logos do not fight it. Items with no official logo get a neutral tile with the name as plain text.
- **Charts are one color.** Category bars and the monthly renewals chart show amounts, so they use a single green with the value written next to each bar. No rainbow palette, no legend to decode.
- **Status is a dot plus a word.** Green for active, amber for ending, blue for shared or included. Never color alone.
- **Honesty is designed, not buried.** The "what the total includes" box is a tinted card with the arithmetic laid out as four tiles (known total, plus Plaid, minus the yearly adjustment, estimated total) above the written caveats.
- **Built for a phone first.** Pill tabs stick to the top and scroll sideways. Rows put the name and price on the first line and everything else beneath. Renewal months collapse (the first two start open) and the chart above them jumps to a month. The Planner calculator is a bottom sheet on a phone and a sticky side card on wide screens.
- **Light and dark.** It follows the device setting. Dark mode has its own colors, not an inversion.
- **Type.** One family everywhere: Geist Sans (the variable font, loaded from the Fontsource CDN at `cdn.jsdelivr.net/npm/@fontsource-variable/geist@5`), then system sans fonts as fallback, then `sans-serif`. There is no serif anywhere. Hierarchy comes from weight and size only, with tabular figures for money. The family is set once in the `--font` variable. Changed Dec 18, 2026 at Corey's request.

Small content changes that came with the redesign: category bars are sorted by amount and show their share of the total; Insights cards lead with their key figure and draw usage as meters; the Renewals tab adds the month chart; the tax line reads "with tax".

## Logo sources

All logos are stored locally in `logos/`. The files are unchanged from v1. Each is shown as a white glyph (a CSS filter on the unmodified file) on a tile in the brand's color. Apple Music is the exception: its file is already a full app-icon shape, so it is tinted to the brand red instead.

| Used for | File | Source |
|---|---|---|
| Claude Max | claude.svg | Simple Icons |
| ChatGPT Pro | openai.svg | Simple Icons |
| X Premium | x.svg | Simple Icons |
| Google AI Pro | google.svg | Simple Icons |
| YouTube Premium Family / Lite | youtube.svg | Simple Icons |
| AppleCare One | apple.svg | Simple Icons |
| Apple Music | applemusic.svg | Simple Icons |
| Apple TV + Peacock bundle | appletv.svg | Simple Icons |
| iCloud+ | icloud.svg | Simple Icons |
| Netflix | netflix.svg | Simple Icons |
| Disney+/Hulu/HBO Max bundle | disneyplus.svg | Wikimedia Commons, `File:Disney+_logo.svg` |
| Hurricanes Hockey Network, Prime Video Ultra | primevideo.svg | Simple Icons |
| Sam's Club Plus | samsclub.svg | Simple Icons |
| Walmart+ | walmart.svg | Simple Icons |
| Verizon Apple Music | verizon.svg | Simple Icons |
| Paramount+ | paramountplus.svg | Simple Icons |

These files were downloaded but are not used: anthropic, googlegemini, hulu, hbomax, amazonprime, meta.

These items use a **plain text wordmark** because no official logo was found: Muse (Muse Power, Muse Code Power), FloHockey, Bear, Crouton, Dazz, Halide, Lose It!, Moonlitt and Structured. The Apple TV + Peacock bundle uses the Apple TV logo alone, because the only Peacock mark on Commons is NBC's.

## Checks run (v3, Dec 18, 2026)

- **Embedded data:** the JSON in `index.html` is byte-identical to `data/subscriptions.json` and parses.
- **Syntax:** the inline script was extracted and passed `node --check`.
- **jsdom headless run** (clock pinned to Dec 18, 2026):
  - No runtime errors. Overview is the default tab, six tabs present.
  - The KPIs, 10 category bars and honesty figures ($452.23, $5,426.76, 17 of 28, Dec 23 iCloud+ $9.99, 9 unpriced, $28.40, $472.98) match the spec.
  - 28 subscription rows. Search and status filters work.
  - 13 month buckets in the chart and the timeline, 12-month known total $4,260.24.
  - 5 connection groups, 9 insights, 28 Planner rows.
  - Planner toggles update the calculator, persist under `subs-dashboard:toggles:v1`, are restored on reload, and Reset clears them.
  - All 16 logo files resolve. Wordmark tiles contain text only.
  - No 8-plus-digit numbers in the rendered text. The only email is the Muse Code one.
- **Built-in Chromium**, every tab at 390x844 (iPhone) and 1280 wide, in light and dark:
  - No console errors, no broken images and no horizontal overflow on any tab.
  - All six tabs were looked at by eye at both widths in light mode. Dark mode was looked at on the Overview and Planner at phone width.
  - Fixed after looking: cramped subscription rows, month chart labels that pushed bars off the baseline, unstyled prices on Connections, section headings wrapping on a phone, and the hero's next-renewal block on desktop.
- **Not checked:** a real iPhone. The screenshots use this machine's fallback font, not San Francisco, so line breaks will differ slightly on the phone.

## Checks run (Calendar tab, Dec 18, 2026)

- **Embedded data:** still byte-identical to `data/subscriptions.json`. The JSON and the SPEC files were not edited.
- **Syntax:** the inline script passed `node --check`.
- **Headless Chromium** (the sandboxed build on this machine, driven over the DevTools pipe), Calendar tab at 390x844 and 1280 wide in light mode, plus 390 in dark and 820 wide:
  - No console errors, no broken images and no horizontal overflow. All seven tabs still open at 390 with no overflow.
  - Seven tabs, Calendar after Renewals. `#calendar` opens it directly.
  - All 13 months were stepped through. Month totals: Dec 2026 $44.98, Jan $379.94, Feb $329.95, Mar $329.95, Apr $329.95, May $345.94, Jun $329.95, Jul $449.83, Aug $329.95, Sep $329.95, Oct $429.94, Nov $344.94, Dec 2027 $329.95.
  - The Renewals tab is unchanged: 13 month buckets, 12-month known total $4,260.24.
  - Looked at by eye: December 2026, January, April and July 2027 on a phone, a selected day on a phone, December 2026 in dark, December 2026 and October 2027 on desktop, December 2027 at 820 wide.
  - Fixed after looking: the day total in the list repeated the row amount on single-charge days (now only shown when a day has more than one charge), the month summary line broke mid-phrase on a phone, and annual charges were not flagged in the grid cells.
  - No member numbers, IDs or emails in the Calendar tab's text.
- Screenshots: `screenshots-v3/lm-calendar.png`, `dm-calendar.png`, `ld-calendar.png`, `ld-calendar-oct.png`.
- **Not checked:** a real iPhone, keyboard arrow-key movement between day cells (days are reachable with Tab), and dark mode on desktop.

## Checks run (named calendar cells and Geist, Dec 18, 2026)

An earlier pass at these two changes was interrupted mid-edit, so the file was inspected from scratch before finishing.

- **Embedded data:** still byte-identical to `data/subscriptions.json`. The JSON and the SPEC files were not edited.
- **Syntax:** the inline script passed `node --check`.
- **Font:** the only font declaration is the `--font` variable. The word "serif" appears only inside `sans-serif`. In the rendered page every visible element on all seven tabs computes to Geist as its first family, and Geist was the only font loaded.
- **Headless Chromium** (the sandboxed build on this machine, over the DevTools pipe), all seven tabs at 390x844 in light and 1280 wide in dark: no console errors, no failed requests, no broken images, no horizontal overflow.
- **Calendar, all 13 months stepped through at 390 and 1280:** every entry in every day cell has a tile and a name, no name is clipped, and the grid and the list show the same number of entries each month. Month totals are unchanged: Dec 2026 $44.98, Jan $379.94, Feb $329.95, Mar $329.95, Apr $329.95, May $345.94, Jun $329.95, Jul $449.83, Aug $329.95, Sep $329.95, Oct $429.94, Nov $344.94, Dec 2027 $329.95. Today is marked once, in December 2026. Annual flags appear in April, July and October 2027. End dates are flagged in Dec 2026 (2), Jan (2), Aug (1) and Nov 2027 (1). The next arrow stops at December 2027.
- **Looked at by eye:** Calendar for December 2026 and January 2027 on a phone and on desktop, July 2027 on a phone in dark, and the Overview on a phone and on desktop.
- **Fixed after looking:** the month summary line left a separator dot hanging at the end of a line on a phone.
- **Screenshots** are in `screenshots-v4/`: `lm-calendar.png`, `lm-calendar-jan.png`, `lm-calendar-jul.png`, `dm-calendar-jan.png`, `ld-calendar.png`, `ld-calendar-jan.png`, `ld-calendar-oct.png`, `lm-overview.png`, `ld-overview.png`. The other tabs' pictures in `screenshots-v3/` predate Geist.
- **How the font was tested:** the sandboxed browser has no network, so the screenshots were taken from `.fonttest/`, a copy of the page with the stylesheet link pointed at a local copy of the same Fontsource Geist files. `app/index.html` itself links the CDN. The CDN URL returned 200 from this machine with `curl`, but the page was not loaded from the CDN in a real browser.
- **Not checked:** a real iPhone, keyboard arrow-key movement between day cells (days are reachable with Tab), and dark mode on desktop for the Calendar.
