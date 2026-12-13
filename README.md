# Xgo Shopping Hub — v1.3

## Changelog
- v1.3 (13 Dec 2026): Peak Performance upgrade — Top 10 and category chips are built once (later renders only flip the active chip class); all 50 rows / 10 local rows render from one innerHTML build instead of 50× createElement with ~150 listeners; a single delegated click listener per list handles star / compare / row-detail (and Top 10, chips and local rows); search is debounced 150 ms and logs once per settled query (was a log entry + full re-render per keystroke); lowercase search text is precomputed once per app instead of 3× toLowerCase per app per keystroke; all element lookups cached at init; cards use content-visibility to skip off-screen paint. All features, demo log (capped 30, "Demo log · simulated entries only") and honest limits unchanged; no price change; nothing published to GitHub or Gumroad.
- v1.2 (13 Dec 2026): 2027-spec polish — glassy rounded cards (18px, soft shadows, backdrop blur), tighter header with SVG shopping-bag icon, tabular numbers, neat SVG stars replacing ★/☆, 44px touch targets, focus-visible outlines, responsive phone/desktop layout, light/dark (`prefers-color-scheme`, `color-scheme: light dark`), and a capped (30) on-screen demo log ("Demo log · simulated entries only", with Clear button) logging view switches, searches, favourites, detail opens and compares. Added explicit local-only privacy note. Demo warnings and honest limits unchanged; no price change; nothing published to GitHub or Gumroad.

An original directory app listing the Top 50 shopping apps from the Business of Apps chart Joel shared — Temu, Shein, Amazon, Shop, AliExpress, Vinted, Klarna, Alibaba, Walmart, Whatnot, eBay, Etsy, Lidl, Nike, Capital One Shopping, IKEA, Target, Costco, DHgate, Zara, Depop, H&M, Zalando, Afterpay, Fetch, Sam's Club, Adidas, Wayfair, Poshmark, OfferUp, Hacoo, Home Depot, Affirm, Best Buy, StockX, Bath & Body Works, Sephora, Lowe's, Walgreens, JD, Dollar General, Back Market, Ulta, Decathlon, Groupon, Dick's, Payback, GOAT, Rewe and Asos.

Text names only — no brand logos or brand assets are copied or shown.

## Features

- **Top 10 highlight** — the top 10 by the chart ranking, tap one for detail.
- **Search** — by app name, category or what it is good for.
- **Filter by category** — Marketplace, Fashion, Grocery, Grocery & General, Electronics, Beauty, Home, Second-hand, Payments, Savings, Sport, Handmade & Vintage.
- **Sort** — by rank or by name A–Z.
- **Detail panel** — tap any app: rank, category, what it is good for, and a link out to its official site.
- **My favourites** — star apps; saved locally in the browser only (`xgo_shopping_hub_favs_v1`), with a favourites-only view.
- **Compare** — tick up to 3 apps and compare them side by side (rank, category, good-for, official site link).
- **Local — Sunshine Coast Fresh (v1.1)** — a second view listing 10 local fresh-produce businesses and markets: Suncoast Fresh, Erbacher's Fruit & Vegetables (131-141 David Low Way, Diddillibah), Coolum Farm Fresh (17 Heathfield Road, Coolum Beach), Matilda Fruit Barn (840 Steve Irwin Way, Glass House Mountains), Sunshine Coast Farm at Bamboo Park (Valdora), Kandanga Farm Store (Mary Valley), Noosa Farmers Market, Eumundi Markets, Kawana Farmers Market and Yandina Country Market. Searchable with the same search box; category chips, sort, favourites and compare are national-only and hidden in the Local view. Only the addresses, hours, prices and sites given in the brief are shown — nothing invented. Markets with no website given show no site link. Note in the app: "Check hours and availability with each business before you go — details can change."

## Honest limits

Directory / comparison demo only. Xgo is not affiliated with, endorsed by, or connected to any app listed. No prices, stock, shopping or checkout are shown or handled in the app — prices and availability change constantly, so the app links out to each app's official site instead. Rankings are a snapshot from the chart Joel shared (based on app installs in Tier-1 West countries), not a live chart. Categories are Xgo's plain-English groupings, not the companies' own claims.

## Files

- `index.html` — the whole app, single file, works offline. Open it in a browser.
- `README.md` — this file.

## Test

jsdom tests (see test script): page loads with 50 rows, Top 10 renders, search, category filter, sort, detail panel, favourites add/remove/persist, compare up to 3 with a 4th blocked, official-site links present. Re-tested after v1.2 (13 Dec 2026): 25/25 jsdom checks pass, 0 JS errors; `node --check` PASS on the extracted inline script. Re-tested after v1.3 Peak Performance upgrade (13 Dec 2026): 16/16 pass, 0 errors — including debounced search (amazon → 1 row, no-match empty state), Fashion filter 7 apps, name sort (Adidas first), delegated row/star/compare clicks, compare cap at 3, local view (10 rows, coolum → 2) and demo-log cap 30 / clear.

Suggested price if listed on Gumroad: US$19. Suggested GitHub repo (private, after approval): `Xgo-Shopping-Hub`.
