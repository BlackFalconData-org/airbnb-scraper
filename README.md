# Airbnb Scraper

Scrape Airbnb stays — listings with price, ratings, amenities, host info, photos, GPS and full filters; full-city coverage past the search cap; optional reviews and detail enrichment; incremental NEW/UPDATED/EXPIRED tracking.

**[Airbnb Scraper on Apify →](https://apify.com/blackfalcondata/airbnb-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Multiple input modes** — listings or reviews or listing urls. Switch modes without re-scraping.

**Detail enrichment** — Fetch full job descriptions, structured metadata for each listing.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired, cross-run repost detection across runs. Build audit trails of how listings evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Result cap** — Stop after N listings. Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from the source on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from the source.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired listings. Perfect for price-tracking, churn analysis, and alerting pipelines.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "searchLocations": [
    "New York, NY"
  ],
  "includeDetails": false,
  "maxResults": 5
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `mode` | enum | `"listings"` | Listings (default) returns full listing records. Reviews returns flat review rows for the resolved listings. URLs returns just the listing URLs (cheapest, for discovery). |
| `searchLocations` | array | — | One or more places: a city, a neighborhood, or "City, ST" (e.g. "New York, NY"). Each is searched independently. Leave empty if you only use Start URLs. |
| `startUrls` | array | — | Paste Airbnb room URLs (e.g. https://www.airbnb.com/rooms/12345678) or search-result URLs. Room URLs target a specific listing (used by Reviews / URLs mode); search URLs read their location from the URL and the filters below still apply. |
| `maxResults` | integer | `100` | Maximum records to return (0 = full coverage). Full coverage works even for very large cities. |
| `maxQueries` | integer | — | Optional hard ceiling on how much work full-coverage runs do. Leave empty for the default. Lower it to cap cost on very dense areas. |
| `priceMin` | integer | — | Minimum nightly price. |
| `priceMax` | integer | — | Maximum nightly price. |
| `roomTypes` | array | `[]` | Restrict to one or more room types. Leave empty for all. |
| `minBedrooms` | integer | — | Minimum number of bedrooms. |
| `adults` | integer | — | Number of guests (adults) to price for. |
| `checkin` | string | — | Optional stay start date (YYYY-MM-DD). Use with Check-out to price a specific stay. |
| `checkout` | string | — | Optional stay end date (YYYY-MM-DD). |
| `centerLat` | string | — | Optional radius filter — center latitude (decimal, e.g. 40.7128). Combine with Center Longitude + Radius to keep only listings within the radius. |
| `centerLng` | string | — | Radius filter — center longitude (decimal, e.g. -74.0060). |
| `radiusKm` | integer | — | Keep only listings within this many kilometres of the center point. |
| `includeDetails` | boolean | `false` | Fetch each listing's full host description and amenity list. Off by default — turn on for richer records (billed per enriched listing). |
| `includeReviews` | boolean | `false` | Attach the top reviews to each listing record (listings mode). Billed per review. |
| `reviewsMaxPerListing` | integer | `10` | Cap the number of reviews fetched per listing (used by Attach Reviews and Reviews mode). |
| `reviewSort` | enum | `"best"` | How to order reviews. |
| `physicalDedupeKey` | boolean | `false` | Also drop physically-identical listings (same coordinate + name), not only exact-id duplicates. |
| `excludeEmptyFields` | boolean | `false` | Drop null / empty-string / empty-array fields from each record. |
| `compact` | boolean | `false` | Output only core comparison fields (for AI-agent / MCP workflows). |
| `incrementalMode` | boolean | `false` | Track new / changed / removed listings across runs. Requires a State Key. |
| `stateKey` | string | — | Stable identifier for this tracking universe (e.g. "nyc-entire-homes"). |
| `emitUnchanged` | boolean | `false` | When incremental, also emit listings that have not changed. |
| `emitExpired` | boolean | `false` | When incremental, also emit listings no longer found. These markers are always tracked so change detection stays complete — they are not subject to Max Results. |
| `skipReposts` | boolean | `false` | When incremental, skip listings that are reposts of previously seen (now removed) listings. |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID where alerts are sent. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. |
| `whatsappPhoneNumberId` | string | — | WhatsApp Business phone number ID from Meta Business Manager. |
| `whatsappAccessToken` | string | — | Meta Cloud API access token with whatsapp_business_messaging scope. |
| `whatsappTo` | string | — | Recipient phone number in E.164 format (e.g. +14155551234). |
| `webhookUrl` | string | — | Universal escape hatch for n8n / Make / Zapier / custom HTTP backends. Receives a JSON POST per run. |
| `webhookHeaders` | object | — | Additional HTTP headers sent with the generic webhook POST. |
| `notificationLimit` | integer | `5` | Maximum number of records included in each notification message (1–20). |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only notify for NEW and UPDATED listings. |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results. A run-summary is written to the connected app; support is best-effort as Apify expands its connector catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

Every listing returns the same 15-field schema. Missing values are `null` — never omitted.

- `listingId`
- `listingUrl`
- `name`
- `title`
- `roomType`
- `price`
- `avgRating`
- `reviewCount`
- `coordinate`
- `images`
- `badges`
- `description`
- `amenities`
- `scrapedAt`
- `contentHash`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "listingId": "53502855",
  "listingUrl": "https://www.airbnb.com/rooms/53502855",
  "name": "Sunny Brooklyn loft with skyline view",
  "title": "Entire rental unit in Brooklyn",
  "roomType": "Entire rental unit",
  "price": {
    "amount": 184,
    "originalAmount": 230,
    "label": "$184 night, originally $230",
    "qualifier": "night",
    "currency": "USD"
  },
  "avgRating": 4.92,
  "reviewCount": 318,
  "coordinate": {
    "lat": 40.71235,
    "lng": -73.95678
  },
  "images": [
    "https://a0.muscache.com/im/pictures/miso/Hosting-53502855/original/aa11bb22.jpeg",
    "https://a0.muscache.com/im/pictures/miso/Hosting-53502855/original/cc33dd44.jpeg"
  ],
  "badges": [
    "Superhost"
  ],
  "description": "Bright top-floor loft a short walk from Prospect Park, with a full kitchen, fast Wifi, and a private balcony overlooking the skyline. Self check-in and dedicated workspace."
}
```

*Truncated — full records contain 15 fields. See Output fields for the complete schema.*

**[Try Airbnb Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/airbnb-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.005 |
| Listing | $0.0048 |
| Detail enrichment | $0.0032 |
| Review | $0.004 |
| Listing URL | $0.004 |

See the [actor on Apify](https://apify.com/blackfalcondata/airbnb-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Airbnb Scraper](https://apify.com/blackfalcondata/airbnb-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 06*
