# Quiverama

**One search across the world's surf shops.** Live at **[quiverama.com](https://quiverama.com)**.

Quiverama is a metasearch for surf gear and surfboard-shaping supplies. It reads the catalogues of 460 online surf shops in 24 countries (for a visitor in Portugal, 159 of them deliver), so you can search once and compare prices, stock and delivery instead of opening dozens of shops. It also lists 700+ surfboard shapers and 40 by-quote suppliers, and can email several of them one quote request.

> The application code is private. This repository describes the project and how it works.

![Home: ask in plain language, shops that deliver to your country](docs/screenshot-home.png)
![Shapers directory with request-a-quote](docs/screenshot-shapers.png)

## What it does

- **Natural-language search ("The Local").** Ask "a 4/3 wetsuit for Porto in winter" and get a short answer with real products, plus the normal results grid.
- **Same product, many shops.** Listings are grouped when they describe the same product, so you can compare.
- **Delivery-aware.** Each shop records where it really ships. Results show only shops that deliver to your country, with delivery cost estimates where known.
- **Shapers and suppliers.** A directory of 700+ shapers, and one email draft to several suppliers at once.
- **8 languages:** English, Portuguese (Portugal and Brazil), Spanish, French, German, Italian, Japanese. The default follows the visitor's location.
- **Connector for AI assistants (MCP).** A read-only connector that works in Claude and Gemini.

## Tech stack

| Area | What |
|---|---|
| Server | Node.js 18+, **no npm dependencies** (about 8k lines), 240+ automated tests |
| Front end | Vanilla JavaScript modules, hand-written CSS |
| Hosting | Google Cloud Run (Madrid), built and deployed by Cloud Build on every push |
| Edge | Cloudflare Worker: caching, origin lock, rate limits, bot rules |
| Nightly job | Cloud Scheduler starts a Cloud Build crawl at 03:17 |
| AI | Cloudflare Workers AI (Llama 3.1 8B and Gemma 4 26B) on the free tier |
| Analytics | Cookie-free own log, plus GA4 after consent |

## Architecture

```mermaid
flowchart LR
  V[Visitor] --> W[Cloudflare Worker<br/>edge cache, rate limits]
  W -->|origin secret| R[Cloud Run<br/>Node.js server]
  R --> S[(Nightly catalogue copy<br/>baked into the image)]
  R --> A[Workers AI<br/>The Local]
  C[Cloud Scheduler<br/>03:17] --> B[Cloud Build crawl]
  B -->|reads catalogues politely| Shops[460 shop sites]
  B -->|new copy, tests, deploy| R
  AI[AI assistants<br/>Claude, Gemini] -->|MCP| W
```

## Interesting problems

### Not getting blocked by shops
Querying dozens of shops on every search got the server's IP rate-limited (HTTP 429) by Shopify, which hosts most of the shops. So visitors' searches no longer reach the shops at all. A nightly job reads each catalogue slowly and saves a copy; searches run against that copy. The crawler follows robots.txt, waits between requests, sends an honest User-Agent, stops a shop for the night on a 429 or 403, and keeps the previous copy. It refuses to publish if the new copy has fewer than 70% of the previous night's products, so a broken crawl can't wipe the catalogue.

### Reading a dozen shop platforms
Shopify, WooCommerce, Magento, VTEX, Tray, PrestaShop, Odoo, Squarespace, BigCommerce, Wix and JSON-LD pages each expose catalogues differently (JSON feeds, REST and GraphQL APIs, category pages). Each has its own adapter behind one interface. Platforms run side by side, one shop at a time per platform.

### Matching the same product across shops
Titles differ in word order, language, colour and boilerplate. Listings are normalised (accent folding, stemming, synonym groups such as "fato" and "wetsuit") and clustered by word overlap. Sizes and wetsuit thicknesses must match exactly, so a 4/3 never merges with a 3/2, and Medium never merges with Large. It's automatic and can be wrong, so the site tells people to check the shop page.

### Knowing what a product is
Keyword lists mistake a "thermo insulated tumbler" for a wetsuit. Product type now comes from a small text classifier trained offline on the nightly copy (title, word pairs, vendor, tags), with its weights stored as int8 in a JSON file. It was measured on a hand-labelled set against live searches.

### An AI answer that can't invent products
The AI only returns search filters. The results, lowest price and deals are computed in code, and every sentence of the answer is checked against them before it is sent. A two-model setup keeps it fast: a small model extracts filters, a larger one writes the answer. A daily cap keeps it inside the free tier, and a test set covers language, refusals and prompt-injection attempts.

### Prices in many currencies
Shops price in their own currency (16 in the catalogue). Approximate rates to USD are used only to sort and compare, with a review date. The page always shows the shop's own price too, and says the converted ones are approximate.

### Keeping scrapers out without a big bill
The service only answers requests that carry a secret added by the Cloudflare Worker. Public API fields are limited, contact details are loaded in small batches, and rate limits apply per visitor, so copying the directory is slow and costly.

## Links

- Live site: **https://quiverama.com**
- Built by [Sergio Rossi](https://github.com/sergioprossi), Portugal
