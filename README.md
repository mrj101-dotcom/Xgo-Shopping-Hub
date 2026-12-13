# Xgo Shopping Hub — v100.0

## Changelog

### Milestone v2.0 — Accessibility (13 Dec 2026)
- Skip link ("Skip to directory") jumping to the main content.
- Top 10 tiles are keyboard-operable (`role="button"`, `tabindex="0"`, Enter/Space opens detail).
- Escape closes the detail panel and focus returns to whatever opened it.
- Favourite star buttons report `aria-pressed`; result counts are `aria-live="polite"` so screen readers hear them.
- `prefers-reduced-motion` is respected: smooth scrolling becomes instant scrolling.

### Milestone v5.0 — Search & discovery (13 Dec 2026)
- Search matches are highlighted with `<mark>` in app names and "good for" text.
- Clear search button restores the full list and refocuses the search box.
- Recent searches (up to 5, saved in this browser only) appear as tap-to-re-run chips.

### Milestone v10.0 — Favourites & compare (13 Dec 2026)
- Favourites count badge on the "Show favourites only" button.
- Export favourites as a JSON download; clear-all favourites (with confirm).
- Add to / remove from compare directly from the detail panel, with the button label showing compare state.
- Each compare box has a "Remove from compare" button.
- Copy official link button in the detail panel (clipboard with fallback); for local businesses without a site it copies the business name and location.

### Milestone v25.0 — Local Sunshine Coast Fresh (13 Dec 2026)
- Filter local businesses by type (Farmers market, Farm shop, Market, etc.) with chips.
- Sort local businesses by name A–Z or as listed.
- Local detail panel keeps favourite/compare hidden (local-only controls stay national-only) but keeps the copy button.

### Milestone v50.0 — Phone & print polish (13 Dec 2026)
- Both tables wrapped in horizontal-scroll containers so nothing overflows at 375px phone width.
- Print stylesheet: controls, chips, demo log and buttons hidden; the full directory prints cleanly.
- Meta description and `theme-color` added; version badge in the header.

### Milestone v100.0 — Consolidation (13 Dec 2026)
- Version bumped to v100.0 everywhere: page title, header badge, footer (with "directory snapshot 13 Dec 2026").
- All earlier milestones re-tested: 50/50 jsdom checks pass, 0 JS errors; `node --check` PASS on the extracted inline script. Directory-only scope unchanged — no prices, stock, checkout, crypto or merges; nothing published to GitHub, Drive or Gumroad.

### Top 50 alignment (14 Dec 2026, v100.0 kept)
- The directory already contained all 50 apps from the Business of Apps chart; the names were aligned exactly to Joel's screenshot, in rank order 1–50: Alibaba → Alibaba.com, Capital One Shopping → Capital One, DHgate → DHgate.com, Dick's → Dick's Sporting Goods, Rewe → REWE, Asos → ASOS (Temu, Shein, Amazon, Shop, AliExpress, Vinted, Klarna, Walmart, Whatnot, eBay, Etsy, Lidl, Nike, IKEA, Target, Costco, Zara, Depop, H&M, Zalando, Afterpay, Fetch, Sam's Club, Adidas, Wayfair, Poshmark, OfferUp, Hacoo, Home Depot, Affirm, Best Buy, StockX, Bath & Body Works, Sephora, Lowe's, Walgreens, JD, Dollar General, Back Market, Ulta, Decathlon, Groupon, Payback, GOAT unchanged).
- Hacoo's official domain was not verified with confidence, so it now has no outbound link — the detail panel and compare box hide the link instead of guessing a URL. Capital One's link is now capitalone.com.
- Footer snapshot date updated to 14 Dec 2026. Re-tested: **22/22 jsdom checks pass, 0 JS errors** — exact 1–50 name/order match, 50 rows, Top 10, search, category filter, rank/name sort, detail for #50 ASOS, Hacoo no-link handling, favourites add/remove, compare cap at 3; `node --check` PASS. Nothing published to GitHub or Gumroad.

### Earlier versions
- v1.3 (13 Dec 2026): Peak Performance upgrade — Top 10 and category chips are built once (later renders only flip the active chip class); all 50 rows / 10 local rows render from one innerHTML build instead of 50× createElement with ~150 listeners; a single delegated click listener per list handles star / compare / row-detail (and Top 10, chips and local rows); search is debounced 150 ms and logs once per settled query (was a log entry + full re-render per keystroke); lowercase search text is precomputed once per app instead of 3× toLowerCase per app per keystroke; all element lookups cached at init; cards use content-visibility to skip off-screen paint. All features, demo log (capped 30, "Demo log · simulated entries only") and honest limits unchanged; no price change; nothing published to GitHub or Gumroad.
- v1.2 (13 Dec 2026): 2027-spec polish — glassy rounded cards (18px, soft shadows, backdrop blur), tighter header with SVG shopping-bag icon, tabular numbers, neat SVG stars replacing ★/☆, 44px touch targets, focus-visible outlines, responsive phone/desktop layout, light/dark (`prefers-color-scheme`, `color-scheme: light dark`), and a capped (30) on-screen demo log ("Demo log · simulated entries only", with Clear button) logging view switches, searches, favourites, detail opens and compares. Added explicit local-only privacy note. Demo warnings and honest limits unchanged; no price change; nothing published to GitHub or Gumroad.

An original directory app listing the Top 50 shopping apps from the Business of Apps chart Joel shared — Temu, Shein, Amazon, Shop, AliExpress, Vinted, Klarna, Alibaba.com, Walmart, Whatnot, eBay, Etsy, Lidl, Nike, Capital One, IKEA, Target, Costco, DHgate.com, Zara, Depop, H&M, Zalando, Afterpay, Fetch, Sam's Club, Adidas, Wayfair, Poshmark, OfferUp, Hacoo, Home Depot, Affirm, Best Buy, StockX, Bath & Body Works, Sephora, Lowe's, Walgreens, JD, Dollar General, Back Market, Ulta, Decathlon, Groupon, Dick's Sporting Goods, Payback, GOAT, REWE and ASOS.

Text names only — no brand logos or brand assets are copied or shown.

## Features

- **Top 10 highlight** — the top 10 by the chart ranking, tap one for detail.
- **Search** — by app name, category or what it is good for; matches are highlighted, with a clear-search button and up to 5 recent searches as tap-to-re-run chips (saved in this browser only).
- **Filter by category** — Marketplace, Fashion, Grocery, Grocery & General, Electronics, Beauty, Home, Second-hand, Payments, Savings, Sport, Handmade & Vintage.
- **Sort** — by rank or by name A–Z.
- **Detail panel** — tap any app: rank, category, what it is good for, and a link out to its official site; add to favourites, add to compare, or copy the official link from the panel. Closes with Escape, and focus returns to what opened it.
- **My favourites** — star apps; saved locally in the browser only (`xgo_shopping_hub_favs_v1`), with a favourites-only view, a count badge, JSON export and clear-all.
- **Compare** — tick up to 3 apps and compare them side by side (rank, category, good-for, official site link), or add from the detail panel; each compare box has a remove button.
- **Accessibility** — skip link, keyboard-operable Top 10 tiles, `aria-pressed` stars, `aria-live` result counts, reduced-motion support.
- **Local — Sunshine Coast Fresh (v1.1, extended v25.0)** — a second view listing 10 local fresh-produce businesses and markets: Suncoast Fresh, Erbacher's Fruit & Vegetables (131-141 David Low Way, Diddillibah), Coolum Farm Fresh (17 Heathfield Road, Coolum Beach), Matilda Fruit Barn (840 Steve Irwin Way, Glass House Mountains), Sunshine Coast Farm at Bamboo Park (Valdora), Kandanga Farm Store (Mary Valley), Noosa Farmers Market, Eumundi Markets, Kawana Farmers Market and Yandina Country Market. Searchable with the same search box; filter by type and sort by name A–Z; category chips, sort, favourites and compare are national-only and hidden in the Local view. Only the addresses, hours, prices and sites given in the brief are shown — nothing invented. Markets with no website given show no site link. Note in the app: "Check hours and availability with each business before you go — details can change."

## Honest limits

Directory / comparison demo only. Xgo is not affiliated with, endorsed by, or connected to any app listed. No prices, stock, shopping or checkout are shown or handled in the app — prices and availability change constantly, so the app links out to each app's official site instead. Rankings are a snapshot from the chart Joel shared (based on app installs in Tier-1 West countries), not a live chart. Categories are Xgo's plain-English groupings, not the companies' own claims.

## Files

- `index.html` — the whole app, single file, works offline. Open it in a browser.
- `README.md` — this file.

## Test

jsdom tests (see test script): page loads with 50 rows, Top 10 renders, search, category filter, sort, detail panel, favourites add/remove/persist, compare up to 3 with a 4th blocked, official-site links present. Re-tested after v1.2 (13 Dec 2026): 25/25 jsdom checks pass, 0 JS errors; `node --check` PASS on the extracted inline script. Re-tested after v1.3 Peak Performance upgrade (13 Dec 2026): 16/16 pass, 0 errors — including debounced search (amazon → 1 row, no-match empty state), Fashion filter 7 apps, name sort (Adidas first), delegated row/star/compare clicks, compare cap at 3, local view (10 rows, coolum → 2) and demo-log cap 30 / clear. Re-tested after v100.0 (13 Dec 2026): **50/50 jsdom checks pass, 0 JS errors** — covering the v2.0 accessibility work (skip link, keyboard tiles, Escape close, aria-pressed, aria-live), v5.0 search (highlight, clear, recent searches), v10.0 favourites/compare (count badge, export, detail compare, per-box remove, copy link), v25.0 local type filter + sort, v50.0 phone table wrappers + version strings everywhere, and the v100.0 consolidation.

Suggested price if listed on Gumroad: US$19. Suggested GitHub repo (private, after approval): `Xgo-Shopping-Hub`.

---
© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.
