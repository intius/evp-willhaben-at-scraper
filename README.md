# Willhaben.at Scraper & Unofficial API (Python, Node.js, MCP)

[Run Willhaben.at Scraper - Austrian Marketplace Data on Apify](https://apify.com/evpp/willhaben-at) to export Willhaben.at data as clean JSON, CSV, Excel, or an API feed. This repository is a developer quick-start kit with working Python and Node.js clients, an MCP configuration, a real sample dataset, and an n8n automation template.

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-orange)](https://apify.com/evpp/willhaben-at)

[Open the documentation and crawlable sample explorer](https://intius.github.io/evp-labs-data-extractors/actors/willhaben-at/) for quick inputs, integration links, real sample rows, and ready-made task examples.

## Why use this Willhaben.at scraper?

- Export Willhaben.at data without building or maintaining a custom scraper
- Get flat, schema documented JSON ready for analytics, lead generation, market research, and AI agents
- Run manually, on a schedule, through the Apify API, or through MCP compatible AI tools
- Use the included 25+ row sample dataset to prototype before running the live Actor

Built for Austrian real-estate agencies, car dealers, regional lead-gen, price monitors.

## Quick start on Apify

Open [https://apify.com/evpp/willhaben-at](https://apify.com/evpp/willhaben-at) and use this input:

```json
{
  "section": "immobilien",
  "region": "",
  "maxItems": 10,
  "proxyConfiguration": {
    "useApifyProxy": true
  }
}
```

## Python

```bash
pip install -r requirements.txt
export APIFY_TOKEN=your_apify_token
python python/run.py
```

On Windows PowerShell, use `$env:APIFY_TOKEN="your_apify_token"` instead of `export`.

## Node.js

```bash
npm install
export APIFY_TOKEN=your_apify_token
node node/run.mjs
```

## MCP and AI agents

Add the hosted Apify MCP server from `mcp-config.json` to your MCP client:

```json
{
  "mcpServers": {
    "apify": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=evpp/willhaben-at"
    }
  }
}
```

Then ask your agent to run `evpp/willhaben-at`, inspect the output schema, or export the latest dataset. The direct MCP URL is `https://mcp.apify.com/?tools=evpp/willhaben-at`.

For multi-source public data agents, use the [EVP Public Data MCP server](https://github.com/intius/evp-public-data-mcp). It is published in the Official MCP Registry as `io.github.intius/evp-public-data-mcp` and is also available as a one-click Claude Desktop MCPB release.

## n8n automation

Import `n8n-workflow.json` into n8n, select your Apify credential, replace the webhook placeholder, and activate the schedule. The workflow runs the Actor every morning and posts fresh dataset items to your webhook.

## Output schema

| Field | Type | Description |
|---|---|---|
| `id` | string | Numeric Willhaben ad ID |
| `title` | string | Ad heading |
| `url` | string | Canonical URL of the ad on willhaben.at |
| `price` | number | Numeric asking price (absent when the ad has no fixed price) |
| `priceCurrency` | string | Currency of the price, always EUR on Willhaben (present only when price is set) |
| `priceLabel` | string | Price as displayed on the site |
| `section` | string | Marketplace section the ad was scraped from (immobilien, auto or kaufen-und-verkaufen) |
| `city` | string | Town/city where the item is located |
| `region` | string | Austrian Bundesland where the item is located |
| `postcode` | string | Postal code of the item location |
| `address` | string | Street address when published by the seller (mostly classifieds) |
| `district` | string | District label when provided |
| `publishedAt` | string | Publication timestamp of the ad (ISO 8601, UTC) |
| `imageUrl` | string | CDN URL of the first ad photo |
| `imagesCount` | integer | Number of photos attached to the ad |
| `latitude` | number | Latitude of the item location when published |
| `longitude` | number | Longitude of the item location when published |
| `description` | string | Ad body text trimmed to about 400 characters (mainly classifieds ads) |
| `highlights` | string | Teaser chips shown on the listing card, joined with ' \| ' (e.g. size, rooms, extras) |
| `sellerType` | string | private or dealer advertiser |
| `sellerName` | string | Dealer/organisation or contact name when shown |
| `param_area_m2` | number | Living area in m² (property ads) |
| `param_rooms` | number | Number of rooms (property ads) |
| `param_property_type` | string | Property type label, e.g. Erdgeschoßwohnung (property ads) |
| `param_price_per_sqm` | string | Price per square meter as displayed (property ads) |
| `param_outdoor_space` | string | Outdoor space type, e.g. Balkon, Terrasse, Garten (property ads) |
| `param_year` | number | Model year (car ads) |
| `param_mileage_km` | number | Odometer reading in km (car ads) |
| `param_make` | string | Vehicle make (car ads) |
| `param_model` | string | Vehicle model (car ads) |
| `param_fuel` | string | Fuel type (car ads) |
| `param_transmission` | string | Transmission type (car ads) |
| `param_power` | string | Engine power (car ads) |
| `param_doors` | number | Number of doors (car ads) |
| `param_seats` | number | Number of seats (car ads) |
| `param_condition` | string | Condition label when provided (Neu, Sehr gut, Gebraucht, ...) |
| `param_warranty` | string | Warranty label when provided (car ads) |

## Real sample output

The first sanitized row from the included sample dataset:

```json
{
  "id": "1696146702",
  "title": "60m²-WOHNUNG im Süden von LINZ",
  "url": "https://www.willhaben.at/iad/immobilien/d/mietwohnungen/oberoesterreich/linz/60m-wohnung-im-sueden-von-linz-1696146702/",
  "price": 847.6,
  "priceCurrency": "EUR",
  "priceLabel": "€ 847,60",
  "section": "immobilien",
  "city": "Linz",
  "region": "Oberösterreich",
  "postcode": "4030",
  "publishedAt": "2026-12-04T14:02:08Z",
  "imageUrl": "https://cache.willhaben.at/mmo/2/169/614/6702_-352529937_hoved.jpg",
  "imagesCount": 3,
  "latitude": 48.25528,
  "longitude": 14.29952,
  "description": "Umbau und Totalsanierung 2022 - bezugsfertige Wohnung Verfügbar ab sofort bzw. ab Dezember 2026 RAUMAUFTEILUNG Vorzimmer, Bad mit Badewanne und WC, Küche mit Essbereich, Wohnzimmer und Schlafzimmer. Eigenes verschließbares Kellerabteil. AUSSTATTUNG IHRER...",
  "highlights": "60 m² | 2 Zimmer",
  "sellerType": "dealer",
  "param_area_m2": 60,
  "param_rooms": 2,
  "param_property_type": "Erdgeschoßwohnung",
  "param_price_per_sqm": "€ 14,13",
  "param_floor": "2",
  "param_location_id": "107078"
}
```

## Files in this kit

| File | Purpose |
|---|---|
| `python/run.py` | Working Python Apify API example |
| `node/run.mjs` | Working Node.js Apify API example |
| `mcp-config.json` | MCP server configuration for AI agents |
| `sample-output.json` | First five sanitized sample rows |
| `dataset-snapshot.csv` | 25+ row evaluation snapshot |
| `DATASET_CARD.md` | Dataset documentation and provenance |
| `n8n-workflow.json` | Scheduled n8n automation template |

## Fresh data

This repository contains a static evaluation sample. For current data, run the live Actor: https://apify.com/evpp/willhaben-at

## Responsible use

The Actor reads public data from `willhaben.at`. Review the source site's terms and applicable privacy rules before production use.
