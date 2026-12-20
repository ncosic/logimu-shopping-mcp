---
name: logimu-amazon-data
description: Logimu API data for 15 Amazon marketplaces (11 with full history, 4 read live) and Walmart US. Look up a product by ASIN, UPC/EAN or product link with its price, buy box, sellers, sales rank and the observed price, rank and seller history; ranked product search; live offers, search pages, Best Sellers and Today's Deals. Without a key, 5 ranked product searches a day; with LOGIMU_API_KEY (plans from $19/month), every endpoint.
version: 1.0.0
metadata:
  openclaw:
    homepage: https://www.logimu.com/
    emoji: "🛒"
    requires:
      bins:
        - curl
    primaryEnv: LOGIMU_API_KEY
    envVars:
      - name: LOGIMU_API_KEY
        required: false
        description: Logimu API key (sk_live_...) from https://api.logimu.com/ . Without it only the free product search works (5 a day).
---

# Logimu Amazon & Walmart product data

Use this skill when the user asks about an Amazon or Walmart product: its price, who sells it, the buy box, its sales rank, how its price or rank changed, its barcode (UPC/EAN), the same product on another Amazon marketplace, or a shortlist of products for a search. Logimu returns data it observed on Amazon's and Walmart's pages, each answer stamped with when it was read.

Use `country=walmart` for Walmart US. The 11 Amazon marketplaces with full history use `country=us`, `uk`, `de`, `ca`, `au`, `fr`, `it`, `es`, `jp`, `mx` and `br`. Use these 11 for Amazon stored search, shopping, matching, tracking, batches, seller, brand, category, market lists and keyword tools.

For live reads, also use the Netherlands (`nl`), Belgium (`be`), India (`in`) and Ireland (`ie`). All 15 support `/v1/product` with `mode=live` or `mode=auto`, `/v1/offers` and `/v1/serp`. Ireland also supports `/v1/bestsellers` and `/v1/deals`.

## Without a key: 5 ranked product searches a day

The hosted MCP endpoint answers the `shopping` tool without a key, 5 searches a day:

```bash
curl -s https://api.logimu.com/mcp \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"shopping","arguments":{"q":"usb c flash drive 128gb","country":"us"}}}'
```

Every other call below needs `LOGIMU_API_KEY`. If it is not set and the user needs more than a search, tell them they need a Logimu plan (https://api.logimu.com/, from $19/month, 14-day money-back guarantee) instead of guessing data.

## With a key

Base URL `https://api.logimu.com`. Send the key as `X-API-KEY: $LOGIMU_API_KEY` (or `Authorization: Bearer $LOGIMU_API_KEY`). Calls are billed in credits from the plan; a lookup that finds nothing, an empty result and a failed fetch are not billed.

### One product by ASIN or barcode

```bash
# the stored record: every observed seller, page content, price / rank / buy-box history (0.5 credit)
curl -s "https://api.logimu.com/v1/product?asin=B07YYJRXQR&country=us" -H "X-API-KEY: $LOGIMU_API_KEY"

# by barcode: UPC, EAN, GTIN or ISBN-13 (same price); other listings with the barcode are in gtin_matches
curl -s "https://api.logimu.com/v1/product?gtin=619659177201&country=us" -H "X-API-KEY: $LOGIMU_API_KEY"

# the price, rank and Buy Box history alone (0.05 credit)
curl -s "https://api.logimu.com/v1/product?asin=B07YYJRXQR&country=us&history_only=true" -H "X-API-KEY: $LOGIMU_API_KEY"

# read the product page from Amazon now (1 credit; Walmart 2); mode=auto reads it only when we hold nothing
curl -s "https://api.logimu.com/v1/product?asin=B07YYJRXQR&country=us&mode=live" -H "X-API-KEY: $LOGIMU_API_KEY"
```

From a product link, take the ASIN after `/dp/` and the marketplace from the domain (amazon.de is `de`).

### Search and shortlists

```bash
# ranked, grouped shortlist from stored data (2 credits); match=true finds one product across marketplaces and Walmart
curl -s "https://api.logimu.com/v1/shopping?q=coffee+maker&country=us&max_price=80" -H "X-API-KEY: $LOGIMU_API_KEY"

# the products initially shown on the live Amazon search page (1 credit per page fetched)
curl -s "https://api.logimu.com/v1/serp?q=coffee+maker&country=us" -H "X-API-KEY: $LOGIMU_API_KEY"

# scroll for additional product cards, badges and ads
curl -s "https://api.logimu.com/v1/serp?q=coffee+maker&country=us&load_lazy_content=true" -H "X-API-KEY: $LOGIMU_API_KEY"
```

Omit `load_lazy_content` for Walmart and for searches with a ZIP or store. [Live search reference](https://api.logimu.com/docs/reference#serp-load-lazy-content)

### Sellers, Best Sellers, deals

```bash
# every offer on the listing right now: seller, price, condition, buy box, FBA / FBM (0.5 credit when an offer is listed)
curl -s "https://api.logimu.com/v1/offers?asin=B07YYJRXQR&country=us" -H "X-API-KEY: $LOGIMU_API_KEY"

# the top 100 of a Best Sellers category, by its amazon URL (1 credit per 50 products); country alone lists the top categories, free
curl -s "https://api.logimu.com/v1/bestsellers?country=us" -H "X-API-KEY: $LOGIMU_API_KEY"

# Today's Deals, filtered as Amazon filters them (1 credit per page fetched)
curl -s "https://api.logimu.com/v1/deals?country=us&min_discount=30" -H "X-API-KEY: $LOGIMU_API_KEY"
```

## How to answer

- Quote prices with their currency and the time they were read (`observed_at`, `as_of`); say when a value is older than a day.
- Use only the numbers the API returned. A sales estimate is a modelled figure, not an Amazon number; Amazon's "bought in past month" badge is Amazon's own rounded figure.
- A 404 means Logimu holds no such product on that marketplace; `found_on` lists where it does. Try `mode=auto` to read it from Amazon.
- For a list of products, use a batch (CSV or JSON) instead of a loop of single calls: https://api.logimu.com/docs/reference#batch

## Using the data

Logimu licenses its data under its terms (https://www.logimu.com/terms/). Whether a given use complies with Amazon's or Walmart's terms and with applicable law is for the user to check.

## Links

- Docs: https://api.logimu.com/docs (OpenAPI: https://api.logimu.com/openapi.json)
- Free ASIN lookup in the browser: https://www.logimu.com/asin-lookup/
- Plans: https://www.logimu.com/pricing-plans/
- MCP server for Claude, ChatGPT and other MCP clients: https://www.logimu.com/shopping-mcp/
