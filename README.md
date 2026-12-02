# Shop Overview v1: Overview tab, matched to Visit Detail v6

Single-file local mock. `index.html` + `fonts/` + `icons/`. No CDN. v6 is untouched.

## Round 3 (tier artwork, Bronze default, Photos tile)
See the **Round 3** section at the bottom. Older sections below describe rounds 1-2; where they mention a Gold default, a "Not enrolled" state, an Enrol button, medal glyph icons or the 3-tile Visits summary, round 3 supersedes them.

## Run
```
open "index.html"
# or: cd shop-overview-v1 && python3 -m http.server 8000   then http://localhost:8000/?tier=gold
```
Query params: `?tier=bronze|silver|gold|platinum` (default **bronze**; every shop is enrolled, there is no "not enrolled" state any more), `&lang=ar`, `&state=loading|error`, `&phone=has` (sample data has no phone, so missing is the default), `&dev=1` (opens the mock-state panel, also reachable via the "Mock states" button).
New in round 2: `&visits=none` (shop with no visits, empty state), `&tab=visits` (deep link, rewritten to `#visits` on load), `&visit=ID`, `&more=1`, `&fu=1`, `&menu=1`, `&lightbox=N` (the last four apply to an open visit detail). The old Overview-only file is kept as `index.overview-only.bak.html`.

## Round 2: Visits is a real in-page tab
Feedback: switching to Visits must not navigate away. Now it does not. The banner (shop name, status, tier, quick actions, facts strip) and the tab bar are rendered once and never touched. Only the tab panel below them changes. The old link to `../visit-detail-v6` is gone (page and app bar). v6 is untouched; its detail markup and logic were ported in.

### Design decisions (mine)
- **List, not a timeline.** The Visits tab is a newest-first list of visit cards, because the useful scan is "which visits failed and why", not "when". Each card: date, visitor, start time, a verdict pill (Pass / Attention / Fail / No proof, v6 status icons and colours), "N of 5 checks passed", rating (star + n/5), photo count, chevron. Coloured left edge as in v6's check rows.
- **Summary row** on top: Total visits, Last visit, Pass rate (pass visits / all visits, so 4 of 7 = 57%).
- **Filter chips** All / Passed / Needs attention, each with a count. Needs attention = Attention + Fail + No proof. Filtering swaps only the list rows. A filter with no matches shows a small empty card with "Show all visits".
- **Empty state** for a shop with no visits (`?visits=none`): dashed card, icon, one line of explanation. No summary or chips.
- **Visit detail inside the page.** Click a card: the panel swaps to the detail with a "Back to visits" control, "Visit 1 of 7", newer/older buttons and the "..." menu (flag, escalate, export, share). Detail = visit header (date, visitor, time, verdict pill), the verdict statement with the gold Create follow-up button, 4 figures (Checks, Rating, Photos, Time on site; Tier dropped because the banner already shows it), Checks (worst first, thumbs), Photos grid, Comment with translate, More details disclosure with timeline, the follow-up dialog and the lightbox (arrow keys, RTL aware). Seven mock visits cover pass, attention, fail, and "completed but no proof" (which shows v6's empty photo/comment states).
- v6's verdict hero is not repeated: the banner is the hero here. v6 shadows, gradient, translucent fills and the dialog blur/dim were replaced with flat fills, 1px borders and a solid dialog backdrop to keep the hard rules.
- Mock data is labelled "Illustrative data" on the Visits panel. Visit ids, names and numbers are invented.

### Behaviour
- Tabs: `role=tablist` / `tab` / `tabpanel`, `aria-selected`, `aria-controls`, roving tabindex, automatic activation. Left/Right (mirrored in RTL), Home, End. Focus stays on the tab when switching; opening a visit moves focus to its heading; Back to visits returns focus to the card you opened.
- URL: `#overview`, `#visits`, `#visit=ID` via `history.pushState`; no page load, `location.pathname` never changes. Reload restores the same view; browser Back/Forward walk tabs, list and detail. Unknown ids fall back to the list. `?tab=visits` deep link works. The app-bar Visits link also switches in-page (the app-bar highlight stays on Shops, because Visits is a tab of the shop here; the real app-bar Visits would be a global list, not decided).
- Scroll: `scrollbar-gutter: stable` so the banner never shifts sideways when the page height changes; list scroll position is restored on Back; opening a visit from far down the list scrolls to the top of the tab content.
- Chips and the list are the only parts re-rendered on filter. The detail re-renders on its own actions only.

## What changed vs the current page
| Current | v1 |
|---|---|
| Name 18px-ish, subtitle repeats the name | Name 36px in Noto Sans Arabic. Subtitle dropped. Meta line is shop code + city |
| Active badge only | Active badge + **tier badge** (Bronze / Silver / Gold / Platinum, with the real tier artwork) in the header; crest emblem carries the tier medal |
| No key facts | Facts strip: Tier, Zone, District, Onboarded |
| 4 equal plain cards, Loyalty is one sentence | 4 grouped cards with icon tiles: **Loyalty and tier** (first), Location (map placeholder), Contact, Shop details |
| Loyalty Program card | Merged into **Loyalty and tier**: medal tile in the tier colour, points, progress bar to next tier, 4-step ladder. Labelled "Illustrative data" |
| Blank Phone | Dashed-icon row "No phone number yet" + "Add phone number" |
| Go to location / Change zone buried in Location | Quick actions in the header (Call or Add phone, Go to location, Change zone), repeated in context |
| Gold underline tab, plain page | Tabs with icons, gold 3px underline (same colour language as the v6 app bar); same app bar, wine-dark hero, crest watermark, radii, icon set |

## Layout rationale
- **Hero first** (same wine-dark panel and shield emblem as the v6 verdict): the page answers "which shop, is it live, what tier" before any detail. The emblem doubles as the tier mark.
- **Key facts strip** gives the four things people scan for without opening cards.
- **Tabs sit under the hero** so the identity block is shared by Overview and Visits, which is how the two screens read as one product.
- **Two columns, 7:5**. Left: what matters for the programme and the field (Loyalty and tier, Location with map). Right: reference data (Contact, Shop details). Single column below 1000px, order: Loyalty and tier, Location, Contact, Shop details.
- **One primary action** per state: gold *Call shop* in the header when a phone exists and the shop is enrolled; with no phone the header actions are all outlined, and in the not-enrolled state the only gold button is *Enrol in Super Stars* in the card.
- Hard rules honoured: nothing under 14px (labels 14, body 16), no eyebrows, no uppercase, no letter-spacing, Lucide icons >= 20px, flat fills and 1px borders, no shadow, filter, blur or translucent overlay (the v6 watermark and shadows were swapped for solid colours).

## Tier colours (mock)
Bronze #8a4b14 on #f8e3d2, Silver #475163 on #e8ecf2, Gold #7a5600 on #fcefc7, Platinum #3b4a8f on #e4e9fb. Illustrative thresholds: Silver 1,000, Gold 2,500, Platinum 5,000 pts.

## Checks (`fontcheck.json`, re-run in round 2)
Computed styles in Chromium (driven over CDP; Playwright is not installed here) over 3 widths (1440, 768, 390) x 14 states = 42 combos: overview, visits list, list filtered to Needs attention, visit (fail), visit (pass, More details open), visit (no proof, empty photos and comment), no visits (empty), AR visits, AR visit, menu open, follow-up dialog open, lightbox open, `?tab=visits` deep link, not-enrolled visits. Result: **0 violations**. Smallest font 14px, no uppercase, no letter-spacing, no visible icon under 20px, no box-shadow, filter or backdrop-filter, no horizontal overflow. The dev panel is excluded. Closed dialogs are skipped.

Behaviour script (same browser, EN and AR): banner element `.hero` is the same DOM node (identity, `isConnected`, identical outerHTML and bounding rect) after tab switch by click, arrow keys, Home/End, app-bar link, opening a card, Back control and history back/forward. `location.pathname` unchanged throughout. aria-selected, tabindex and panel `hidden` follow the tab. Deep links `?tab=visits`, `#visit=1041`, unknown id (falls back to list) and reload on `#visits` all verified. RTL arrow keys are mirrored.

## Screenshots (`screenshots/`)
Round 2 (new): `*-visits-list.png` at `desktop-1440-`, `tablet-768-`, `mobile-390-`; `desktop-1440-visit-attention.png` (visit detail), `-visit-pass-more-open`, `-visit-empty-noproof`, `-visits-none-empty`, `-visits-list-filter-attention`, `-visit-followup-dialog`, `-visit-lightbox`, `-ar-visits`, `-ar-visit`; tablet and mobile versions of the detail, AR and empty. Tab switch proof: `tabswitch-before-overview-1440.png` and `tabswitch-after-visits-1440.png` (same banner, same position, only the tab and the content below change).
Round 1 (Overview states, unchanged): `desktop-1440-*`, `tablet-768-*`, `mobile-390-*` for default, bronze, silver, gold, platinum, none, phone, loading, error, ar, ar-none, dev, plus `side-by-side-overview-vs-visit-v6.png`. Not regenerated, Overview content is unchanged.

## Not verified
- Round 2: I looked at desktop visits list, desktop visit detail, mobile AR visits list, mobile visit detail, and the tab-switch "after" shot. Others by script only. No screen reader pass; keyboard behaviour was tested with synthetic key events. Known gaps: the app-bar Visits link only switches the shop tab (a real global Visits page is not designed); after using it focus stays on the previously focused tab; the list has no pagination or search; the app-bar nav is hidden under 520px (inherited from v1); `src.html` is the round-1 source and was not updated; Arabic strings are new and unreviewed; visit data, ids and the pass rate are mock; "Needs follow-up" counts a "Not assessed" check as needing attention, as v6 does.
- I looked at: desktop default, desktop not-enrolled, mobile AR, side-by-side. The other screenshots were checked by script only (no overflow, sizes).
- Only Chromium was used. No Safari/Firefox, real device, screen reader or keyboard-only pass.
- Arabic strings are illustrative and need native review.
- Tier name, points and thresholds are **mock data**. The real tier field and programme rules were not confirmed. Coordinates and phone number are also mock. The map is a placeholder drawing, not a real map.
- The live superstars site `/ar/` was not reviewed. Contrast was checked by design pairing, not with an external tool.
- Actions (call, change zone, add phone) only show a toast.
- Icons added beyond v6's set were pulled from lucide-static 0.468.0 (ISC) and saved locally: phone, navigation, map, pencil, plus, hash, arrow-left, arrow-right, users, trending-up, building-2, map-pinned, lock-open.


## Round 3: real tier artwork, Bronze default, Photos tile
Backup of the previous page: `index.pre-tier-icons.bak.html`.

### 1. Tier artwork (real, from the Superstars site) - `tiers/`
Found in the HTML of https://superstars.petrolubegroup.com/ (WordPress; the "Tier showcase" and "Ranks" sections; the `/ar/` page uses the same files). Downloaded with curl on 2 Dec 2026 and saved unmodified, then renamed.

| Tier | Used in page | Source URL (all under `https://superstars.petrolubegroup.com/wp-content/uploads/2026/09/`) | Format |
|---|---|---|---|
| Bronze | `tiers/bronze.svg` | `Frame-27-1.svg` (tier showcase card); raster twin `div.medal-1.png` kept as `tiers/bronze.png` | SVG 90x90 viewBox (24 KB) |
| Silver | `tiers/silver.svg` | `div.medal-2.svg` (tier showcase card); raster twin `div.medal-2.png` kept as `tiers/silver.png` | SVG (23 KB) |
| Gold | `tiers/gold.png` | `div.medal-4.png` (used in both sections). **No SVG exists on the site**: `div.medal-4.svg` and `div.medal-3.svg` return 404. | PNG 90x90 RGBA (9 KB) |
| Platinum | `tiers/platinum.svg` | `Frame-27-2.svg` (tier showcase card); raster twin `Frame-27.png` kept as `tiers/platinum.png` | SVG (22 KB) |

Notes
- Nothing was redrawn or recoloured. Gold is the only raster in use: it is 90x90, so it is shown at 80px or smaller (52px in tiles, 32px in the badge) to stay sharp at 1x; on 2x screens it will be slightly soft. A Gold SVG should be requested from the Superstars team.
- `Frame-27-3.svg` looked like a Gold candidate by name; I rendered it and it is a second **Bronze** badge, so it was discarded. Trust the render, not the file name.
- The SVGs are Figma exports (conic gradient inside `foreignObject`). They render in Chromium. Safari/Firefox rendering of `foreignObject` inside `<img>` was **not tested**; the PNG twins in `tiers/` are the fallback if it fails.
- The art carries its own tier word (BRONZE, SILVER...) in the artwork; the page still prints the tier name next to it (alt text is empty because the adjacent text names the tier).
- Licence / permission: these are Petrolube / Petromin Superstars brand assets. No licence is published on the site. Permission is **assumed** because this is the client's own programme and an internal design mock; confirm before any external use.
- Colours were sampled from the artwork: Bronze #C27638 / #E09E6B / #F1BC94, Silver #9DA5B2 / #B0B9C7 / #C6CCD6, Gold #E6B103 / #F5E6A3 (taken from the site card CSS, not sampled from the PNG pixels), Platinum #B5B5B5 / #E5E4E2. The header badge background uses the light sample of each (Bronze #f1bc94, Silver #c6ccd6, Gold #f5e6a3, Platinum #e5e4e2) with #1c1c1c text. Progress-bar fills are the artwork hue darkened only where needed for 3:1 against the white card (Bronze #b8651f, Silver #6b7688, Gold #a67c00, Platinum #7d7b78). Platinum was blue in round 2; it is now the neutral grey of the artwork.

Where the artwork is used: hero crest (90px, replaces the shield + medal glyph), header badge (32px), facts-strip Tier tile (52px), Loyalty and tier card (80px) and its ladder (56px each, all four tiers), and a new Tier figure in the Visit detail summary (52px).

### 2. Bronze by default, no "Not enrolled"
- `?tier=` accepts bronze (default), silver, gold, platinum. Anything else, including the old `none`, falls back to bronze.
- Removed: the Not-enrolled hero state, its card (perks list), the gold *Enrol in Super Stars* button, the dev-panel "None" option, the `enrol` toast and the related Arabic strings and CSS.
- Sample shop: Bronze, 120 points, 12% towards Silver (1,000). All data is still mock.
- Visit detail now carries a **Tier** figure (the round-2 note said Tier was dropped because the banner shows it; the brief asked for it, so it is back as the 5th tile showing the shop's current tier, Bronze by default). Figures are 5 across on desktop, 3 on tablet, 2 on mobile.

### 3. Photos tile + gallery (Visits tab)
- The Visits summary row now has 4 tiles: Total visits, Last visit, Pass rate, **Photos** (camera icon, "20" = sum of photos over the 7 mock visits, label "Photos", link text "View all"). 4 across on desktop, 2x2 at 1000px and below (tiles stack icon over text on mobile).
- **My call: the tile opens a gallery view**, not a scroll strip. It is a real link (`#photos`), so Back/Forward, reload and deep links work like visits do. The panel swaps (banner and tabs stay): "Back to visits", title, "20 photos from 6 visits", then one section per visit (newest first) with the date, an "Open visit" link, and a 4-column grid (2 on tablet/mobile). Every photo has a caption with its visit date and its title. Clicking a photo opens the existing lightbox with **all** the shop's photos (arrows, thumbnails, RTL aware); its caption now also shows the visit date.
- The tile is a link, so it is focusable and gets the default focus ring; Back returns focus to the Photos tile.
- **Photos tile in visit DETAIL**: it was present in the port (the figures row has Photos with a camera icon, from v6). Confirmed in the screenshots; not dropped. It hides only for "no proof" visits, which have no figures at all (as in v6).

### Checks (`fontcheck.json`)
Computed styles in Chromium over CDP: 3 widths (1440, 768, 390) x 27 states = 81 combos (default, bronze, silver, gold, platinum, phone, loading, error, dev panel, AR, visits list, filtered list, gallery, gallery lightbox, visit fail, visit pass with More open, no-proof visit, no visits, menu, follow-up dialog, visit lightbox, deep link, AR visits, AR visit, AR gallery, platinum visit, silver visits list). Result: **0 violations**: smallest text 14px, no uppercase, no letter-spacing, no visible icon under 20px, no box-shadow, filter or backdrop-filter, no horizontal overflow, every tier image loaded (`naturalWidth > 0`). The tier images themselves are excluded from the 20px icon rule (artwork). Dev panel excluded. Contrast was checked by colour pairing, not with a tool.

### Screenshots
Regenerated for all 27 states at `desktop-1440-`, `tablet-768-`, `mobile-390-` (default = bronze, each tier, `visits-list` with the Photos tile, `photos-gallery`, `photos-gallery-lightbox`, visit detail, AR). Removed: the `*-none` (not enrolled) shots, `side-by-side-overview-vs-visit-v6.png` and `tabswitch-*.png` (stale, they showed the old Gold/3-tile page).

### Known gaps
- Gold is raster only (90x90). SVG rendering is Chromium-verified only (see above).
- Tier artwork permission is assumed, not confirmed.
- Tier thresholds, points and the Tier shown on past visits are mock (the detail Tier figure shows the shop's current tier, not the tier at the time of the visit).
- I viewed 5 images (desktop default, desktop gallery, desktop visit detail, mobile visits list full and a zoom of it); the rest were checked by script only. Arabic additions ("View all", "Open visit", photo count) are unreviewed.
- Dead CSS for the old `.embw .glyph` remains; harmless.
