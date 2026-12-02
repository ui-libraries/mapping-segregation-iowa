# Accessibility Changes: Mapping Segregation in Iowa (county map pages)

**Files updated:** `index.html` (landing page, see section 6), `index-bhc.html`, `index-jc.html`, `index-lc.html`, `index-pc.html`, `index-dbq.html`, `index-sc.html`
**Target standard:** WCAG 2.1 Level AA (the benchmark commonly used for ADA Title II/III compliance)

> **Important caveat.** I can't certify legal ADA compliance. These changes address the WCAG 2.1 AA failures I found by reading the code. I validated the HTML structure and JavaScript syntax and tested the new data-table logic against sample records. I could **not** load the real GeoJSON data or test in a browser or screen reader, so please do a manual pass (see "Recommended testing" at the end).

---

## 1. Summary of what was wrong and what changed

| # | Problem found | WCAG criterion | Fix |
|---|---|---|---|
| 1 | No viewport meta tag (breaks mobile zoom/reflow) | 1.4.4, 1.4.10 | Added `<meta name="viewport" content="width=device-width, initial-scale=1">` (zoom not disabled) |
| 2 | `index-dbq.html` and `index-sc.html` had the title "…Polk County" | 2.4.2 Page Titled | Titles now match each page's county |
| 3 | No skip link; no `<main>` or `<nav>` landmarks | 2.4.1, 1.3.1 | Added "Skip to map" link, `<main id="main-content">`, `<nav aria-label="Main">` |
| 4 | Menu labels were `<h2>` headings; popups used `<h3>`, slider used `<h5>`; headings chosen for styling, not structure | 1.3.1, 2.4.6 | Page now has one `<h1>` (the county title). Menu labels are buttons/links, popup text uses styled `<div>`s, the data panel uses `<h2>` |
| 5 | Dropdown menus were `<a href>` links with `preventDefault`, no state, no Escape, and DOM order was the **reverse** of the visual order (floats) | 2.1.1, 2.4.3, 4.1.2 | Rebuilt as proper disclosure menus: `<button aria-expanded aria-controls>`, a real `<ul>` of links, Escape closes and returns focus, closes when focus or click leaves. DOM order now matches visual order. Current page marked `aria-current="page"` |
| 6 | Hover effects used inline `onmouseover` JavaScript; no keyboard focus styling anywhere | 2.4.7, 1.4.1 | Removed inline handlers. Added CSS `:hover` (underline plus color) and strong `:focus-visible` outlines on links, buttons, slider, map, popups |
| 7 | Header text contrast was 3.9:1 (white-ish on `#ac6853`); skyblue hover was 2.5:1 | 1.4.3 | Gradient start darkened to `#8a4b38` (6.1:1); hover is white plus underline |
| 8 | Map, slider and legend had no accessible names | 1.1.1, 4.1.2 | Map is `role="region"` with `aria-label` and keyboard help via `aria-describedby`. Slider has a label, description and a group label |
| 9 | Slider's "Year" readout was only visual | 4.1.3 Status Messages | Added a polite live region announcing "Showing N covenant records filed in or before YEAR." (debounced) |
| 10 | **All record details were available only on mouse hover**; map polygons can't be focused by keyboard | 1.1.1, 2.1.1, 1.4.13 | Added a **"Data table view"** toggle (see section 2). Popups still open on hover but persist and close with Escape or the close button |
| 11 | Color alone distinguished covenant types (red/orange/blue). Red vs. orange is indistinguishable for many color-blind users | 1.4.1, 1.4.11 | Switched to a color-blind-safe palette (below), added borders to legend swatches, and text equivalents via the table |
| 12 | Legend text `#555` on 70%-transparent white over a map | 1.4.3 | Legend backgrounds raised to 94% opacity, text `#1a1a1a`, restructured as a labelled group with a real list; swatches hidden from screen readers |
| 13 | Popup link text "Click here to see the covenant." opened a new tab with no warning; global `a {color:#f7f4ea}` rule | 2.4.4, 3.2.5 | Link text is now "View scanned covenant", with hidden text "(opens in a new tab)", plus `rel="noopener noreferrer"`. Link color set explicitly (8.4:1) |
| 14 | Fixed 60px header, `position:fixed` slider at 30% width, pixel font sizes (12-14px) | 1.4.4, 1.4.10 | Header now wraps (flexbox), slider scales to the screen, fonts use `rem`, text bumped to at least 14px |
| 15 | Navigation and button targets were small | 2.5.8 (WCAG 2.2) | Menu buttons at least 44px tall, menu links padded, range input at least 24px |
| 16 | Layer-control checkbox groups and popup close button unnamed (Leaflet 1.6) | 4.1.2 | Added `role="group"`/`aria-labelledby` to layer groups and `role="button"`/`aria-label="Close popup"` to the popup close button at runtime |
| 17 | No message if JavaScript or data fails | 3.3.1 | Added `<noscript>` message and a visible `role="alert"` error if a data file fails to load |
| 18 | Animations ignore user preference | 2.3.3 (AAA, cheap to add) | Map zoom/fade animation disabled when `prefers-reduced-motion` is set |
| 19 | Google Fonts requested only light (300) weights | 1.4.3 / legibility | Now loads regular and bold weights so body text and `<b>` render properly instead of faux-bold light |

## 2. New: Data table view (text alternative to the map)

A **"Data table view"** button (`aria-pressed`) sits above the map. It opens a panel over the map containing a real `<table>` with a caption, `<th scope="col">` headers, and one row per covenant record filed in or before the slider year. The slider stays usable below the panel, so the table updates as the year changes. Escape closes the panel and returns focus to the button; the map is made `inert` while the panel is open so focus can't get lost behind it.

Columns by file:

| File | Table columns |
|---|---|
| `bhc` | Type, Lot (legal description), Recorder's number, Date filed, Scanned document link |
| `jc` | Type, Current address, Subdivision, Year filed, Scanned document link. **Plus** a second table of African-American and Latin-American households |
| `lc` | Type, Subdivision, Year filed |
| `pc` | Type, Subdivision, Date filed, plus a one-line text summary of the dot-density layer |
| `dbq` | Type, Subdivision, Date filed, plus dot-layer summary |
| `sc` | Type, Subdivision, Year filed, Book/page, plus dot-layer summary |

All values are HTML-escaped; empty values read "Not available".

## 3. Things that now behave differently (please review)

1. **Color palette.** Petition: red → `#D55E00`; Subdivision: orange → `#009E73`; Parcel: blue → `#0072B2` (Okabe-Ito color-blind-safe set). In `jc`, Latin-American households: brown `#8B4513` → `#CC79A7`. To revert, edit the colors in `getColorRestrictive` / `getColorPoc`.
2. **`index-jc.html` household popups** used to close on mouse-out and had no close button. They now stay open until dismissed (Escape, close button, or map click), which is needed for WCAG 1.4.13 (hoverable, persistent).
3. **`index-bhc.html` bug fix.** The code built `'../' + rel_path` and then compared it to `'absent'`, which could never match, so every record got a link, including those with no document. It now checks `rel_path` itself. In `jc`, a link is only shown when `weblink` exists.
4. **Layout.** The header is no longer fixed-height/fixed-position. The page is now a flex column (header, toolbar, map). Visually it is close to the original, with a slim toolbar row added above the map.
5. **Popup/tooltip markup.** `<h3>` became `<div class="popup-text">`; same look, no false headings.
6. Dot-density and census code, GeoJSON file names and field names, map bounds, and slider ranges are **unchanged**.

## 4. Not fixed / needs your attention

- **Map polygons are still not keyboard-focusable.** Leaflet 1.6.0 vector layers can't take focus. The data table is the accessible equivalent. Upgrading Leaflet (1.9.x) would add built-in improvements (zoom/popup button labels), but I didn't change library versions without being able to test against your data.
- **Town-name tooltips** (hover only) have no keyboard equivalent. They label boundaries only and aren't in the table.
- **Dot-density layer** (`pc`, `dbq`, `sc`): dots are placed randomly on every update and can't be read individually; the panel gives a total per census year instead.
- **Possible data problem (not changed):** `index-dbq.html` and `index-sc.html` load `DSM_Census_1920/1930/1940.geojson` (Des Moines enumeration districts) and carry a "NEED TO CHECK" comment. The new dot summary reports whatever that layer holds, so verify those files are right for Dubuque and Scott counties.
- **Commented-out code** in `pc`/`dbq`/`sc` (old link code) and `jc` (county search block) still contains old patterns such as "Click here". It is inactive; delete it or fix it if you ever re-enable it.
- **Third-party basemap and Leaflet attribution** colors are outside this page's control.
- **Other pages** (`introduction.html`, `deedcovs.html`, `demo-*.html`, `seg-*.html`, `restr-*.html`, etc.) were not provided and should get the same review. Linked scanned-covenant PDFs also need to be accessible (tagged or with a text version); that's a separate remediation.
- The `fullscreenControl` option is set, but no fullscreen plugin is loaded, so it does nothing. Left as is.

## 5. Recommended testing

1. Keyboard only: Tab through the skip link, menus (Enter/Space opens, Escape closes), map (arrow keys, +/−), layer checkboxes, slider (arrow keys), Data table view toggle.
2. Screen reader (NVDA/JAWS with Firefox or Chrome, VoiceOver with Safari): confirm the slider announces "Year", the live status updates, and the table reads correctly.
3. Zoom to 200% and 400% (and a 320px-wide window) and check nothing is cut off.
4. Run axe DevTools or WAVE on each page with real data loaded.
5. Check the new colors with a color-blindness simulator.

---

## 6. Landing page (`index.html`)

The same fixes from section 1 were applied to the Iowa county-selection page (viewport tag, skip link, landmarks, one `<h1>`, disclosure-pattern menus with correct focus order, no inline `onmouseover`, header contrast, focus outlines, rem font sizes, reflowing header, legend as a labelled list with bordered swatches, reduced-motion support, `<noscript>` message, visible error if the county data fails to load). Menu links keep their `pages/…` paths. Page-specific changes:

| Problem | WCAG | Fix |
|---|---|---|
| Counties could only be opened by **clicking the map** (mouse-only); map shapes aren't focusable | 2.1.1, 1.1.1 | Added a **"County list view"** toggle that opens a panel listing every county with data as a real link (sorted alphabetically). Escape closes it and the map is made `inert` while it is open |
| County tooltips (`<h3>`) were hover-only and used false headings | 1.3.1, 1.4.13 | Tooltip text now uses a styled `<div>`; the list view carries the same information |
| County search box (leaflet-search) had no label; its buttons had no names | 4.1.2, 3.3.2 | Added `aria-label`s at runtime: "Search for a county with map data", "Search", "Clear search" |
| Legend ("Data Availability") relied on color and tiny text | 1.4.1, 1.4.3 | Rebuilt as a labelled group and list; swatches have a visible border |
| Map had no name or instructions | 1.1.1 | `role="region"`, `aria-label`, and `aria-describedby` help text |

Not changed: the county search results dropdown comes from the leaflet-search plugin. It supports arrow keys, but I could not test it, so please verify it with a keyboard and screen reader. The county list view is the guaranteed alternative.

## 7. CARTO basemap API key (all seven pages)

CARTO now requires a free API key on its raster basemaps; without one, tiles show an "API KEY REQUIRED" watermark. Per CARTO's documentation, the key is added to the tile URL as a `key` parameter. On every page, the tile URL is now:

```js
const cartoApiKey = 'cb1_3m8z_3_fadcc487240da45ef8d0e320';
L.tileLayer('https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}{r}.png?key=' + cartoApiKey, { ... })
```

The key lives in one `cartoApiKey` constant near the basemap code on each page, so it is easy to rotate. Notes:

- **The key is visible in the page source** (unavoidable for client-side maps). In the CARTO Basemaps dashboard (dashboard.basemaps.carto.com) you can restrict the key to your website's domain. Be aware that a `same-origin`-only restriction breaks Leaflet image tiles, and `file://` pages send no origin, so test locally with an unrestricted key or a local web server.
- If you still see the watermark after deploying, force-refresh; browsers and CARTO's CDN both cache tiles.
- The free tier covers 5 million tile requests per month.
- I kept the existing `{r}` retina suffix and `{s}` subdomains. If tiles ever fail to load, try the plain `{z}/{x}/{y}.png` form from CARTO's docs.

---

## 8. Round 2: scanner findings (font size, target size, line height, image alt, label mismatch)

A follow-up scan flagged five issues. Most came from **Leaflet's own default stylesheet**, which the first round didn't override. Fixes were applied to all seven pages.

| Scanner finding | Cause | Fix |
|---|---|---|
| **Font size is fixed** (44) | Leaflet's CSS sets fixed `px` fonts on the map container, popups, tooltips, attribution, zoom buttons, scale and layer control; the search plugin does too | Overrode each of these with `rem` sizes. No fixed-`px` font sizes remain in the pages' own CSS |
| **Line height is below minimum value** (19) | Leaflet popups (1.4), my legend/header/popup text (1.2-1.4) | All text now has a line height of at least 1.5, including popups, tooltips, legend, header, search box and tables |
| **Interactive element does not meet enhanced size** (92), WCAG 2.5.5 (AAA), 44 x 44 px | Leaflet zoom buttons (30px), popup close button (18px), layer-control checkboxes, menu links, toolbar button, slider, scanned-covenant links, search box/buttons | Zoom buttons 44px; popup close button 44px; **layer-control checkboxes now have a 44 x 44 hit area** (custom-drawn 22px box with a checkmark, still a real `<input type="checkbox">`); every menu link, toolbar button, site-title link, skip link, table link and popup link is at least 44px tall; slider is 44px tall; search input, search and clear buttons and result rows are 44px |
| **Image missing a text alternative** (1) | None of the seven pages contains an `<img>` in its own markup, so this is probably an image Leaflet creates at runtime or an image on a page I haven't seen | Map tiles are now created with `alt=""`, and a small observer adds `alt=""` and `role="presentation"` to any other image Leaflet adds inside the map |
| **Visible label and accessible name do not match** (4) | Not identified with certainty (see below) | On the landing page the search box's visible placeholder and its accessible name are now the same text ("Search for a county") |

**Still needs your input.** I can't tell from the summary screenshot which elements the "image missing a text alternative" and "label and name do not match" findings point to. If they persist, open **View all issues** in the scanner, expand those two findings, and send me the page URL plus the element/selector or HTML snippet shown. A likely suspect for the label finding is the zoom buttons (visible "+"/"−" with names "Zoom in"/"Zoom out"), and the image may be on one of the site pages I haven't received (for example `introduction.html`).

**Visual changes to expect.** The zoom buttons, layer-control rows and legend are larger, and the checkboxes in the layer control are custom-drawn. The 44px minimum is WCAG 2.5.5 (Level AAA); the Level AA requirement (2.5.8) is 24px, so this goes beyond what is strictly required. The tiny attribution links ("OpenStreetMap", "CARTO") are inline text links and were left at text size.

---

## 9. Round 3: why the scanner still shows issues

**The live site has not been updated.** The public pages (for example `/pages/index-jc.html`) still serve the original code, with `<h2>` menu items, an unlabeled slider, an `<h5>` year readout and no skip link. The server reports the landing page as last modified **Sep 22, 2026**. None of the fixes from sections 1-8 (made Nov 6) or this round have been deployed, so the scanner is grading the old code. **These files need to be committed, pushed and published before the scanner can reflect any of this work.**

How the old live code explains the current findings:

| Scanner finding | Cause in the live (old) code | Status in local files |
|---|---|---|
| Text not included in an ARIA landmark (927, 20 pages) | No `<header>`/`<nav>`/`<main>` landmarks | Fixed on the 7 map pages (and the skip link is now inside `<header>`). The 12 content pages still need it |
| Headings are not structured (18) | `<h1>` site name, `<h2>` menu items, `<h5>` slider readout | Fixed on the 7 map pages; content pages not yet reviewed |
| Content missing after heading (7) | Menu `<h2>`s contain only a link, with no content after them | Fixed on map pages (menus are buttons now) |
| Form field missing a label (6) | Year slider `<input type="range">` had no label (exactly the 6 county map pages) | Now a visible `<label for="year-slider">`. Layer checkboxes also get explicit `for`/`aria-labelledby` |
| Empty headings (3) | `<h5><span id="span"></span></h5>` is empty until data loads | Readout is now a label that always contains "Year" |
| Visible label and accessible name do not match (4, 2 pages) | Zoom "+"/"−" buttons and popup "×" carry an `aria-label` that differs from the visible symbol | Symbol is now `aria-hidden` and the name comes from hidden text ("Zoom in", "Zoom out", "Close popup") |
| Interactive element does not meet minimum size nor spacing (2) | Small inline attribution links in the map corner | Attribution links are now at least 24px tall (WCAG 2.5.8) |
| Image missing a text alternative (1) | Not on the map pages (all map images get `alt=""`). Most likely on one of the 12 content pages | Not yet fixed |

### Round 3 code changes (all 7 map pages)

1. Skip link moved inside `<header>` so it sits in the banner landmark.
2. Year slider: the "Year: ####" readout is now a real `<label for="year-slider">`. `aria-label="Year"` was removed so the name matches the visible text.
3. Zoom buttons and popup close button: `<span aria-hidden="true">+</span><span class="visually-hidden">Zoom in</span>` pattern instead of an `aria-label`.
4. Layer-control checkboxes: explicit `id`, `label for` and `aria-labelledby`, re-applied if the control re-renders.
5. Attribution links: `min-height: 24px`.
6. `index-jc.html` data table: "Households of people of color" is a real `<h3>` again (an earlier find-and-replace had turned it into a `<div>`).

Checked in a local browser: the new markup renders as intended and there are no script errors. Data files were not available locally because they are OneDrive online-only, so popups and tables were not exercised.

(Later rechecked with the real data loaded: `index-jc.html` shows 553 records in the data table, the slider's name reads "Year: 1947", and each layer checkbox is named after its layer.)

---

## 10. Round 3b: the 12 text pages

**Files updated:** `introduction`, `deedcovs`, `lawcovs`, `mattercovs`, `other`, `resources`, `restr-bhc`, `restr-jc`, `seg-bhc`, `seg-jc`, `demo-bhc`, `demo-jc` (all in `pages/`).

These pages had never been remediated. They now use the same header, navigation, CSS and menu script as the map pages, so the whole site behaves the same way.

| Problem | WCAG | Fix |
|---|---|---|
| No landmarks; all text outside `<header>`/`<nav>`/`<main>` | 1.3.1 | Skip link ("Skip to main content") inside `<header>`, `<nav aria-label="Main">`, page content in `<main id="main-content">` |
| `<h1>` site name, `<h2>` page subtitle and `<h2>` menu items, then an all-caps `<h4>` page title | 1.3.1, 2.4.6 | One `<h1>` per page: the page title, in normal case and shown in capitals with CSS. Site name and subtitle are plain text. `resources.html` sub-headings are `<h2>` |
| Menus were `<a href>` links with `preventDefault`, no state, reversed focus order, inline `onmouseover` | 2.1.1, 2.4.3, 4.1.2 | Same disclosure-button menus as the map pages; current page marked `aria-current="page"` |
| `demo-bhc.html` chart image had no `alt` | 1.1.1 | Descriptive alt text summarizing the chart's trend (values are approximate, read from the chart; please check them) |
| Link `aria-label`s differed from the visible link text (e.g. `restr-jc` "other than the Caucasian race…" was named "...to any other parties than those belonging to the Caucasian race...") | 2.5.3 | `aria-label`s removed; the visible text is the name, with hidden text "(opens in a new tab)" added to every link that opens a new tab (some had none) |
| Data tables used `<td>` for the header row | 1.3.1 | `<thead>` with `<th scope="col">`, a `<caption>`; `demo-jc` row labels are `<th scope="row">`; tables scroll sideways on narrow screens |
| `seg-bhc.html` iframe titled "Data Visualization" | 4.1.2 | Title "Interactive Tableau chart: Black Hawk County race restrictions, 1900 to 1950" |
| No viewport tag; fixed 60px header and fixed-position scrolling text box; `px` font sizes (including inline 14px on `other.html`) | 1.4.4, 1.4.10 | Viewport tag, reflowing header, normal page scrolling, `rem` font sizes |
| Header text contrast 3.9:1 | 1.4.3 | Same darker gradient as the map pages |

**Behavior changes to review:** every page's menus now list all six county maps (some old menus listed only some of them). Pages scroll normally instead of inside a fixed box, and the header no longer stays pinned at the top.

**Not changed:** the embedded Tableau chart on `seg-bhc.html` is a third-party visualization, and its accessibility depends on Tableau. The restrictions table on `restr-bhc.html` and the Black Hawk map's data table carry the same information as text. The linked PDF scans still need their own review (tagging or a text version).

Checked in a local browser: `restr-jc`, `demo-bhc` and `seg-bhc` render correctly, the menus open and close, no text sits outside a landmark, and each page has exactly one `<h1>`.

### Still to do

- **Deploy** all updated files (`index.html` and everything in `pages/`), then rescan. The scanner keeps reporting the old code until then.
- After the rescan, send any remaining findings with their page URL and element details.

## 11. Fix: map control display bugs (introduced in round 3)

- **Zoom-out button showed garbled characters instead of the minus sign** (and the popup close button had the same problem with its "×"). The script that edited the pages saved these two symbols with the wrong text encoding. They are stored correctly now on all 7 map pages.
- **Search button showed two magnifying glasses.** The leaflet-search icon is a sprite sheet (several icons stacked in one image). Round 2 enlarged the button to 44px for touch-target size, which exposed the next icon in the sheet. The button now draws a single centered magnifier (inline SVG) at the same 44px size, and the cancel button shows its own "⊗" symbol without the sprite.
- leaflet-search is now pinned to version 4.0.0 (the version unpkg was already serving) so a future plugin release can't change the control unexpectedly.
- **Zoom and search buttons changed on mouse hover.** Leaflet's stylesheet has a `.leaflet-bar a:hover` rule that sets the buttons to 26px, and the search add-on has a `:hover` rule that brings back its stacked icon image. Both are more specific than the round 2 overrides, so they won while the mouse was over a button. The overrides now also cover `:hover` and `:focus`. Buttons stay 44 x 44 and only the background turns light gray (#f4f4f4) on hover.