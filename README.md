# VIGO · The Complete Bath landing page

Static landing page for VIGO bath sets in one finish (example: The Complete Bath in Matte Black).
Built in the current vigoindustries.com style: black header and footer, condensed uppercase headings, black square buttons, bordered product cards, outlined "save" badge.

## Structure

- `index.html` — the page (responsive, no build step). The set is sold in Matte Black only for now; Matte Brushed Gold and Stainless Steel are shown as "coming soon" with a "Notify me" button.
- `pro/` — VIGO Pro (B2B) mockup: `index.html` trade program page, `cabinet.html` contractor account overview, `project.html` project page; client quote marked "Coming soon" ("With prices / No prices" toggle works).
- `images/` — product and interior photos from vigoindustries.com, VIGO logo.
- `analytics/` — marketing and sales dashboard (snapshot 12.11.2026, data 1 Aug – 11 Nov 2026): `index.html` page, `data.js` data from Shopify, GA4, Google Ads and Meta Ads. No build step; charts use d3 from cdnjs.

## Open locally

Open `index.html` in a browser.

## Before production

- Fonts: the live site uses DIN Condensed and Helvetica Neue LT Pro (licensed). This page uses close Google Fonts (Barlow Condensed, Inter); swap in the site fonts.
- Photos: images are screen captures (up to ~1300 px). Replace with originals from VIGO's library; the hero is the Bathroom category photo — ideally a shot of the exact set.
- Placeholders in square brackets: prices and photos for other finishes, customer photos (UGC rights needed).
- Set price: door at current price, −10% on the shower panel and sink set; promo codes do not apply to sets. Check against MAP.
- Prices as on vigoindustries.com, 06.11.2026 (before BFCM). On 09.11 the Elan Hart Matte Black door was already $919.90: recalculate all set prices after BFCM. "If bought separately" must use current selling prices.
- Finishes (Shopify, 09.11.2026): Montauk sink sets exist only in Matte Black; Ellington comes in Matte Black, Matte Brushed Gold and Stainless Steel (no Chrome). Other finishes need a different sink model from VIGO.
- Confirmed on vigoindustries.com (09.11.2026): 3/8 in. tempered glass on Elan Hart (product page), 1,359 Elan reviews (home page), limited lifetime warranty for residential installations (FAQ), returns within 30 days (refund policy effective Dec 9, 2026: truck freight items — return freight + 10% restocking; parcel items — return shipping + 20%) (Shipping & Returns).
- Delivery: VIGO is removing the $99 oversized surcharge (decision 09.11.2026). Update Shipping & Returns and the checkout before this page goes live, since the page promises free delivery for doors and panels.
- Still to confirm with VIGO: whether the BFCM "Extra 7% Off" applies to sets.

## Sets page (sets/): exclusive sets + all VIGO sets

Live: https://nastyaderkach-dev.github.io/vigo-bath-sets-landing/sets/

One page with every set sold on vigoindustries.com, loaded live in the browser from the store's Shopify collections (products.json is CORS-open): Shower Door Sets, Tub Door Sets, Shower Enclosure Sets, Shower Screen Sets, Tub Screen Sets, Bathroom Sink Sets, Kitchen Faucet Set. On 03.12.2026: 411 sets, 320 in stock (matte black 140, chrome 106, brushed gold 90, brushed nickel 66).

- Project picker with counts and from-prices, finish filter, "In stock only" (on by default), sort, "Show more" by 24.
- Each card: photo, finish, short name, "Set includes: …" (hardware set, linear drain, soap dispenser or sink + faucet + drain), price; "Save $X" only where vigoindustries.com shows a compare-at price (sink sets, kitchen faucet sets). Door kits (K4/K5) are priced below the sum of their parts ($39.90–49.90), but VIGO presents the extra piece as "included", so no savings are shown for them until VIGO agrees.
- Cards link to the product on vigoindustries.com. Builder: `sets_hub.py` (outside the repo).
- Exclusive sets pinned on the hub (gold frame, live prices = sum of current part prices): The Whole Bathroom, The Complete Shower, Bath Refresh, Vessel Sink Refresh. Tub & Shower (panel needs a tub filler — Bowery VG08023MB) and Kitchen Refresh (weaker than VIGO's own Edison K2 at $184.90) are on hold.
- One page: the 4 exclusive sets on top (full cards with pickers, gifts, cart; built by `sets_build6.py`), then the live "All VIGO sets" catalog (`sets_hub.py`), merged by `merge_sets.py`. `sets/only-at-vigo/` redirects to `sets/`. "Fits, or we replace it" removed until VIGO confirms.

## Only at VIGO: complete sets (sets/only-at-vigo/)

Live: https://nastyaderkach-dev.github.io/vigo-bath-sets-landing/sets/only-at-vigo/

Lenny's idea (Dec 1): sets sold only on vigoindustries.com, in different combinations. Each set is a separate SKU not listed at retailers.

**v6 (Dec 3): 6 sets, 24 combinations — only combinations retailers don't sell as kits.** Web check, Dec 3: VIGO door + bath hardware kits (K3/K4/K6, incl. tub doors at Ferguson), faucet + soap dispenser kits (K2 at Home Depot, Lowe's, Ferguson, KB Authority) and vessel sink + faucet + drain sets (Walmart, Build, Houzz) are already sold elsewhere. Not found as kits: door + shower panel, tub door + shower panel, faucet + bath hardware set, and the whole bathroom (door + panel + faucet + hardware). Kitchen Set removed (it undercut the Edison K2 at Home Depot, $244.90).

| Set | Pieces you pick | Free | Price | Free value | Margin / order | Margin % | Main piece alone |
|---|---|---|---|---|---|---|---|
| The Whole Bathroom | door (Elan / E-Class) + panel (Ellington / Rector) + faucet (Noma / Davidson) + Satro hardware | shower drain, sink drain, deck plate | $1,729.60–1,984.60 | $104.70–109.70 | $689–881 | 40–44% | $381–519 (door) |
| The Complete Shower | door + panel | shower drain | $1,549.80–1,749.80 | $49.90 | $605–745 | 39–43% | $381–519 |
| Tub & Shower | E-Class tub door ($949.90) + panel | Satro 4-piece hardware set | $1,449.80 | $79.90 | $513–515 | 35% | $301 |
| Bath Refresh | Noma / Davidson + Satro / Elan hardware | sink drain + deck plate | $179.80–244.80 | $54.80–59.80 | $64–126 | 35–51% | $26–76 |
| Vessel Sink Refresh | Davidson Vessel / Olus wall mount + hardware | pop-up or grid drain | $214.80–279.80 | $34.90–39.90 | $108–141 | 49–52% | $62–89 |
| Kitchen Refresh | Parsons pull-down faucet VG02031MB (clearance) | silicone sink grid for 24 or 30 in. sinks (clearance, not listed on vigoindustries.com) | $194.90 | $34.90–49.90 (Home Depot price) | $57–58 | 29–30% | $71 |

Prices re-checked on vigoindustries.com on 03.12.2026 (BFCM prices ended: Elan door $1,249.90, E-Class $1,049.90, panels $499.90, tub door $949.90, deck plate $19.90). VIGO's own site already sells door + Meridian hardware (K4) and door + linear drain (K5) kits at $1,289.90 (Elan) / $1,089.90 (E-Class); no door + panel kits found there.

Contribution per order before ads (cost file; fees 2.9% + $0.30). Shipping: doors LTL $345, panels $55, small pieces one box $23; in the shower and tub sets the drain / hardware ship separately (+$20). Bathroom sets earn 1.4–2.8× the main piece alone. Kitchen Refresh has one paid piece, so the grid is a clearance gift-with-purchase: it costs $13–14 per faucet order and is meant to move both clearance items (Parsons faucet and grids), not to raise margin. Not used: a kitchen sink + grid set — VIGO's own sinks already ship with a bottom grid and strainer, and sink + faucet + grid + strainer + dispenser kits are sold at Rona. Kitchen faucet + dispenser (K2) is sold at Home Depot, so the dispenser is not a gift. Deck plate VG17000MB is clearance stock (LC $4.75, $34.90 at Faucet.com): free while it lasts, then sets keep the drain only. Its photo on the page is an illustration.

UX/CRO in v6: "What are you updating?" project picker with from-prices; filters Whole bathroom / Shower / Tub / Sink; option pickers per set (prices hidden on mobile); "$X if bought separately" + "You get $X free" on every set; finish row reduced to one line; trust line under every Add to cart (fits-or-replace, limited lifetime warranty on doors, panels and faucets); cart cross-sell ("Complete the bathroom") that suggests a sink set after a shower/tub set and a shower set after a sink set.

Other clearance matte black items checked: Braddock soap dispenser VGSD004MB and sink bottom grids VGSG…MB (kitchen only — no kitchen set now), Gardenia retrofit panel VG08016MB (possible cheaper panel option; needs VIGO price and photo). Test Jan 5 – Feb 1; metric: share of buyers of the main piece who take a set. Prices from 27.11.2026; compatibility, gifts, guarantee wording, set SKUs and January prices to confirm with VIGO.

## Matte Black Collection (collections/matte-black/)

New concept replacing the 3-piece set: a collection page per finish (room tabs: All, Bathroom, Kitchen) with a progressive discount.

- Copy: "One finish. Start to finish." (remodel theme), planned for a January–February launch.
- Discount: highest-priced piece at full price; 2nd piece 3% off, 3rd 7% off, 4th and every next piece 10% off. Pieces under $50 count but aren't discounted. Collection savings don't combine with promo codes.
- Profitability (cost file + 814 site orders, Aug–Nov 2026, BFCM prices): about $3.2 per order (0.7% of revenue) given to customers who already buy several pieces; pays back if 1 in 13–21 orders adds one more piece. Every collection item keeps a positive margin at 10% off (tub doors lowest, ~6%).
- 18 matte black products, prices as on vigoindustries.com 27.11.2026 (BFCM); photos from VIGO's site in `images/p/`.
- Before production: recalculate on January prices; decide on the 10% site codes (TAKE10, VIGOTAKE10, EARLY10) during the launch; Shopify needs a discount function or app for "every next piece costs less"; matte black sinks from VIGO.

## VIGO Pro mockup (pro/)

- Levels, discounts (Pro 10%, Pro Plus 12% from $10,000/yr, Partner by quote), 1-business-day approval and Pro desk contacts are a BASE proposal, to be confirmed by VIGO.
- Names, companies and totals in the account are demo data. Placeholders in square brackets need VIGO input.
- Account features map to Shopify B2B (company profiles, catalogs). VIGO is on Shopify Plus; as of 2026-11-09 its B2B catalogs show -5% but fixed prices equal retail, so the -10% Pro price still needs to be set up.
- Launch scope from Dec 1 (MVP): application, 1-business-day approval, Pro price (10% off the site price, Pro Plus 12%), free delivery. Marked "Coming soon": client quotes, picking a delivery date, Find a VIGO Installer. Net-30 removed.
- Returns follow the site policy (14 days, 15% restocking fee). Free delivery for oversized items depends on VIGO removing the $99 surcharge.
- Elan Hart price is the site price on 2026-11-09 ($919.90); other prices in the account are demo data.

## VIGO Pro v3 (pro-v3/): Wayfair Professional structure, bath + kitchen

Lenny named Wayfair Professional as the example to follow (Dec 2026). v3 follows its block order (hero → brands/projects strip → 4 benefits → selection: bath and kitchen in one finish → Pro pricing → who it is for → support → testimonials → FAQ → join: 3 steps + form); copy is written for VIGO (no shared phrases with Wayfair).
- Scope: bath and kitchen. Hero "Showers, faucets and sinks for every job, from one brand"; "One supplier for the wet areas of the job".
- One program, no public levels and no discount percentage (Pro price shows after sign-in). Bigger jobs: "Project quote" (fixture schedule → one quote; payment terms and phased deliveries only as "ask the Pro desk").
- Finishes: full bath + kitchen match only in Matte Black and Matte Brushed Gold (catalog check: no Chrome shower panels, no Stainless Steel bath faucets); Chrome, Stainless Steel and Brushed Nickel "on many pieces".
- Only claims confirmed on vigoindustries.com or kept by Nastya's decision: free delivery (kept, but the Shipping Policy still lists a $99 oversized surcharge — VIGO to update), limited lifetime warranty for residential installations, returns within 30 days (refund policy effective Dec 9, 2026: truck freight items — return freight + 10% restocking; parcel items — return shipping + 20%), damage reported within 48 hours, spec sheets and installation manuals on product pages.
- Removed until VIGO confirms: finish samples, CAD files, measuring guides, approval within 1 business day, 90-day price hold, Net 30, account manager, delivery 5–8 days, team access, sale-price rule, Marriott.
- To confirm with VIGO / Ihor: Pro price level, project quote process, tax-exempt setup in Shopify B2B, dealer path, hotel names (Hilton, Warwick, Hard Rock, Hotel Indigo appear on vigoindustries.com), testimonials, Pro desk contacts. Account pages still link to pro-v2.
