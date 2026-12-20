# Logimu Shopping MCP

**Give Claude, ChatGPT, and any MCP client real shopping data.**

AI assistants are great at comparing products, and terrible at knowing today's price, what's actually in stock, and which "bestseller" is a relabeled generic. This MCP connector gives your assistant **product data from 15 Amazon marketplaces and Walmart US**. Get current prices, stock, ratings and ranked shortlists from a warehouse of 40M+ products, plus verified offers from shops in 241 countries.

- **11 Amazon marketplaces with full history** (US, UK, DE, CA, AU, FR, IT, ES, JP, MX, BR). These support price and sales rank history, stored search, shopping and matching, tracking, batches, seller, brand, category, market lists and keyword tools.
- **4 more read live** in the Netherlands (`nl`), Belgium (`be`), India (`in`) and Ireland (`ie`). All 15 support `product` with `mode=live` or `mode=auto`, `offers` and `serp`. Ireland also supports `bestsellers` and `deals`.

**Free, no signup: 5 shopping searches a day without an account. Every other tool needs a Logimu plan (plans from $19/month).**

```
https://api.logimu.com/mcp
```

## Quick start

| Client | How |
|---|---|
| **Claude** (claude.ai / desktop / mobile) | Settings → Connectors → Add custom connector → paste the URL above. **Authentication:** *Sign in now* if you have a Logimu plan (every tool, metered on your plan; OAuth, the connector never sees your key), or keep the pre-selected *No sign-in* for the free `shopping` tool only. **OAuth client:** keep *Use Claude's published identity*. Claude can't change this choice later: remove the connector and add it again. |
| **Claude Code** | `claude mcp add --transport http logimu https://api.logimu.com/mcp`, then `/mcp` to sign in when a paid tool asks, or `--header "Authorization: Bearer sk_live_…"` to pass the key directly |
| **ChatGPT** (developer mode), Cursor, VS Code, anything MCP | Add the same URL as a remote (Streamable HTTP) server. |

Then ask things like:

- *"Find me the best coffee maker under $80"* → ranked shortlists grouped by category or price tier
- *"Is ASIN B07YYJRXQR a good buy right now?"* → price, stock, buy box seller, 30-day price/stock changes, brand stats
- *"Well-rated dehumidifiers under $150 with 1,000+ reviews"* → structured warehouse filtering

## Tools

| Tool | Use when | Returns | Lane |
|---|---|---|---|
| `shopping` | "best X", "find me Y under $Z": a shortlist, or `match=true` for matches across the 11 Amazon marketplaces with full history and Walmart US | Ranked, grouped products (category or Budget/Mid/Premium tiers) with real ratings, prices, stock, `observed_at` stamps + brand facets (search in 200 ms); `ai=true` takes the request in plain words ("gift for my dad who loves grilling, around $40"): an AI model runs up to 3 catalogue searches and picks the products, each with a short reason (paid plans, 25 credits an answer with picks); `other_marketplaces=true` lists prices on other marketplaces (+0.5 credit when found); `match=true` matches by ASIN, barcode or supplier line | Free: 1 of 5 daily, without `detail`; paid plan: 2 credits, 5 with `detail` (`match=true`: 2 credits on high/medium match + any live searches/reads) |
| `product` | You have a specific ASIN, Walmart item ID or barcode: "good buy?", "price history?", "who sells this?" | Current snapshot + intelligence blocks: 30-day price/stock change events, all-seller offer table, seller feedback, brand stats, cross-marketplace barcode `matches` and `also_observed_on`, rating history and the rating breakdown by star with its per-day history from 2026-11-05 (percentages as Amazon prints them, counts approximate); on a live read, Amazon's own deal badge (`deal_badge`, e.g. "Lowest price in 30 days", and `deal_badge_kind`); price, rank and buy box histories on the 11 Amazon marketplaces with full history, or `history_only` for the series alone (0.05 credit). Live and auto reads cover all 15 Amazon marketplaces and Walmart US | Paid plan: 0.5 credit from cache, 1 live on Amazon (2 live on Walmart), 0.05 `history_only`; misses and partial reads free |
| `search` | Filtered structured lists: price, rating, review, BSR, FBA/FBM and seller-count filters, sorting | Up to 100 rows across all 11 tracked Amazon marketplaces plus Walmart US, with `seller_ratings` for Amazon buy box sellers | Paid plan: 1 credit per 25 rows; empty results free |
| `serp` | The live Amazon or Walmart search-results page for a query (all 15 Amazon marketplaces and Walmart US, with US 5-digit `zip` / Whole Foods or Fresh `store`) | Organic grid, sponsored and video blocks, refinements, pagination: a live fetch, seconds. Set `load_lazy_content=true` to scroll each page for additional cards, badges and ads | Paid plan: 1 credit per Amazon page fetched (Walmart: 2, up to 3 pages); blocked or empty free (except 1 credit for a verified empty page at a confirmed US `zip`) |
| `bestsellers` | What sells best in an Amazon category; Amazon's best-seller category tree (12 markets including Ireland) | Up to 100 products in Amazon's rank order, the category's breadcrumb name and its subcategories; a root URL or a country alone returns the top-level categories. A live fetch (seconds), cached up to 30 min (24 h for root) | Paid plan: 1 credit per page of 50 (top 100 = 2), root list free |
| `offers` | Who sells an Amazon product (all 15 Amazon marketplaces), at what price; the cheapest new or used offer; the current buy box winner | Every offer on Amazon's offers page (up to 10 pages): seller and seller id, price, shipping, condition, buy box, FBA / FBM / Amazon, Prime, delivery promise and seller feedback, by ASIN or barcode (optional US `zip`). A live fetch (seconds); a no-offers answer is confirmed by a second, independent fetch | Paid plan: 0.5 credit when an offer is listed; no offers, a miss or a failed fetch free |
| `deals` | What is on sale on Amazon (12 markets including Ireland): today's deals or lightning deals in a department, deals above a discount or under a price, coupon deals, deals ending today | Amazon's Today's Deals page, filtered as Amazon filters it (department, deal collection, % off where available, price, Prime Exclusive, rating, brand): deal and list price, % off, deal type and state, % claimed, countdown end, coupon, Amazon's deal badge with its kind (30-day / 365-day low, limited time, lightning, Prime); plus departments, collections, facets and `filter_check` (did Amazon apply each filter). Amazon Ireland has no percent-off filter. A live fetch (seconds a page), cached up to 15 min | Paid plan: 1 credit per page fetched (up to 120 deals a page); an empty page or a failed fetch free |
| `seller` | An Amazon seller id or name (11 markets): rating and feedback history, storefront, brands it was observed winning the buy box on, connected sellers | Stored profile (0.5) or live (1), +0.5 history; storefront pages 1 each; `brands` (+1 per page of 25) and `network` (+1) blocks | Paid plan |
| `brand` | Who sells an Amazon brand (11 markets), how contested / Amazon-dominated / FBA-heavy it is, its seller map | Brand dossier from observed buy box data (1), +0.5 history, +1 per sellers page, +1 for the network of brands sharing sellers | Paid plan |
| `category` | How big / competitive / Amazon-dominated an Amazon category is (11 markets), which brands lead it | Category landscape by id or `node_id` (1, +0.5 history); name lookup and taxonomy listing are free | Paid plan |
| `market_lists` | Discover rather than look up (11 Amazon markets): brands gaining or losing sellers, the biggest operators, categories ranked | 25 rows per page, 1 credit per page (empty page free) | Paid plan |
| `keywords` | Amazon's own autocomplete suggestion lists for a seed (11 markets): positions within each list, first/last observed, marketplaces observed in, related vocabulary; `history` = each list's observation record; `compare` = the seed across marketplaces | 1 credit per lookup or compare, +0.5 with history (unknown seed free) | Paid plan |
| `keyword_rankings` | Page 1 of Amazon search as last observed (about weekly, the 11 Amazon marketplaces with full history) for head search terms: organic order with product facts and latest buy box, sponsored units in the page HTML, Overall Pick holder, who holds the page by brand and seller, and changes since the previous observation; `history` = weekly observations. Dated observations, never volume figures | 1 credit a keyword, +0.5 with history (unknown keyword free) | Paid plan |
| `product_keywords` | Reverse ASIN across the 11 Amazon marketplaces with full history: every observed keyword a product shows up for on page 1, with its rank; `asins` (up to 10) compares it with competitors and `gaps` keeps keywords where they appear and it does not; `history` = rank over time. Head search terms and page 1 only | 1 credit per 25 keywords per ASIN, +0.5 with history (unseen ASIN free) | Paid plan |
| `web_offers` | Where else a product is sold online (Target, Best Buy, eBay, brand stores ...) in any of 241 countries (`market` two-letter code; `markets=any` adds shops abroad): price comparison or arbitrage check for an ASIN, Walmart item, barcode or brand + model | Offers read from up to 8 shops' own product pages, each confirmed as the same item by barcode or by name, brand, model, size and pack, with price, currency, availability and match confidence | Paid plan: 70 credits with a confirmed priced offer, 62 when the search ran and no shop matched; failed searches free (over-budget calls billed by actual usage) |
| `web_identify` | A barcode, supplier line or model number our records don't resolve: which product is it? | The product's identity (name, brand, model, size, pack) with evidence from the web, plus matching listings on Amazon and Walmart | Paid plan: 40 credits identified, 32 when the search ran and the web names no one product; failed searches free (over-budget calls billed by actual usage) |
| `web_product` | A product URL on a shop's own site (not Amazon or Walmart): its price and details, optionally matched to Amazon / Walmart (`match=true`) | Name, brand, model, barcode, price, currency, stock, condition, size, color, read from the page | Paid plan: 1, 4 or 15 credits for the page (up to +12 per extra browser try), +1 structured or +5 model read, +10 when matched; unread page free (over-budget calls billed by actual usage) |
| `web_page` | What one public web page says: a policy, a spec sheet, a press page | The page's visible text or HTML, title, final URL and `read_at` | Paid plan: 1, 4 or 15 credits a page delivered (15 in a browser, +12 per extra browser try, up to 2); unread page free (over-budget calls billed by actual usage) |
| `web_history` | How a product's price moved at other shops over time | One daily series per confirmed shop (or for one shop URL), from web offers searches and weekly re-reads | Paid plan: 2 credits when any point comes back; free when none held |
| `track_product` | Watch an Amazon product's price, buy box, sellers or sales rank more often (11 markets): every hour to every 7 days, single or bulk up to 10,000 ASINs (`track`, `stop`, `sync`) | Scheduled re-reads of the offers page, product page (for sales rank, 2 snapshots) or confirmed web shops (`read=web`, 24h+, 11 snapshots) with email / webhook alerts; every read lands in the product's history | Paid plan: 0 credits, draws the plan's daily tracked-snapshot allowance |
| `list_tracked` | What is being tracked, how much tracking room is left | Each tracking with its status, interval, last and next read, plus the plan's daily allowance | Paid plan: free |
| `batch` | More than a handful of ASINs, barcodes, terms, sellers or brands; a scheduled refresh; a CSV | Estimate, create, run, schedule (every 6 or 12 hours, daily, weekly, monthly) or delete any endpoint over a list, then fetch the results | Paid plan: estimate, status, results and list free; rows billed as the endpoint they run |
| `account` | Credits left, usage by endpoint, tracking room | The account's balance, plan, 30-day usage and tracking allowance | Paid plan: free |

For Amazon Ireland, use `country=ie` with `product`, `offers`, `serp`, `bestsellers` and `deals`. Prices are in EUR. Stored search, shopping and tracking exclude Ireland.

`tools/list` shows the whole catalog to every caller, and so does the stub. Without an account only `shopping` answers (5 shopping searches a day without an account); every other tool needs a Logimu account on a paid plan, by API key or by signing in when your client asks. Every derived figure is an observed count or share from Logimu's own data, never an estimate, and "observed since" is the data horizon, not a founding date. Keyword answers are Amazon's own suggestion ranking as observed: positions within one list, never volume figures; the observed page-1 positions of products are `keyword_rankings` and `product_keywords`.

Full REST API reference (same engine, same data): [api.logimu.com/docs/reference](https://api.logimu.com/docs/reference)

## Free lane and paid plans, honestly stated

| | Free (no signup) | Paid plan (sign-in or API key) |
|---|---|---|
| Queries | 5 `shopping` searches a day without an account | Credit-metered: plans from $19/month, one-time credit packs, unconditional 14-day money-back |
| Data | `shopping`: ranked shortlists from the 40M+ product warehouse (dated, observed), without `detail` | All 23 tools: `product` records with full history in 11 Amazon marketplaces, `search`, `shopping` `detail` and cross-marketplace `match`, live fetches (`product` `mode=live`, `serp`, `bestsellers`, `offers`, `deals`, including NL, BE, IN and IE for `product`, `offers` and `serp`, plus IE for `bestsellers` and `deals`), cross-shop web lookups in 241 countries (`web_offers`, `web_identify`, `web_product`, `web_page`, `web_history`), Amazon seller profiles, brand / category intelligence, market lists, keyword suggestions and rankings across 11 markets, scheduled tracking (`track_product`, `list_tracked`), `batch` jobs and `account` |
| Signup | None | [api.logimu.com](https://api.logimu.com) |

- Every record carries the time it was observed (`observed_at`, `searched_at`, or `read_at`), whether served from the warehouse or read live on request.
- We have **no affiliate or seller relationship** with anything the tools return. Nothing is ranked because someone paid for it.
- Failed requests and empty warehouse or marketplace results are never billed (completed `web_offers` and `web_identify` searches bill their no-match search rate of 62 and 32 credits when no shop or product matches, and `serp` at a US ZIP bills 1 credit for a verified empty page).

## What's in this repo

The live server is **hosted**: this repo carries the tool catalog, an introspection-only stdio stub (`logimu-mcp-stub`) so directory build harnesses can enumerate the tools without credentials, and the listing metadata. `tools/call` on the stub returns a pointer to the hosted endpoint.

```bash
pip install .
logimu-mcp-stub   # stdio MCP: initialize / tools/list work; tools/call points to the hosted server
```

## Agent skill (OpenClaw / ClawHub)

[`skills/logimu-amazon-data/SKILL.md`](skills/logimu-amazon-data/SKILL.md) is the same data as a plain agent skill: `curl` calls to the REST API with `LOGIMU_API_KEY`, and the keyless `shopping` search (5 a day) through the hosted MCP endpoint. Every call it shows was run against the live API on 2026-11-29.

## Links

- Product page: [logimu.com/shopping-mcp](https://www.logimu.com/shopping-mcp/)
- API console & plans: [api.logimu.com](https://api.logimu.com)
- Docs: [api.logimu.com/docs](https://api.logimu.com/docs)
- Privacy: [logimu.com/privacy-policy](https://www.logimu.com/privacy-policy/) · Terms: [logimu.com/terms](https://www.logimu.com/terms/) · Refunds: [logimu.com/refund-policy](https://www.logimu.com/refund-policy/)
- Support: support@logimu.com

---

© 2026 Logimu · A service of CP Development doo · Not affiliated with Amazon or Walmart.
