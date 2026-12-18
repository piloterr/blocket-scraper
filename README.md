<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="Blocket Scraper API by Piloterr – scrape Blocket data as JSON" width="100%"></a>
</p>

# Blocket Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Blocket Scraper API** lets you extract public data from Blocket as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Blocket Ad API** — One Blocket classified.
- **Blocket Search API** — Search Blocket Till salu, the general for-sale marketplace on Blocket, by keyword or results URL with paging.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Blocket Ad API](#blocket-ad-api) | `/v2/blocket/ad` | 100 | One Blocket classified. query is the full ad URL from a search result. |
| [Blocket Search API](#blocket-search-api) | `/v2/blocket/search` | 200 | Search Blocket Till salu, the general for-sale marketplace on Blocket, by keyword or results URL with paging. Mobility, including cars, is not searched. |

## Table of contents

- [How it works](#how-it-works)
- [Blocket Ad API](#blocket-ad-api)
- [Blocket Search API](#blocket-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Blocket Ad API

One Blocket classified. query is the full ad URL from a search result.

`GET | POST https://api.piloterr.com/v2/blocket/ad` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Full ad URL. Example: https://www.blocket.se/recommerce/forsale/item/28139555 |
| `return_page_source` | boolean | — | Return the page HTML instead of the parsed ad |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/blocket/ad",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.blocket.se/recommerce/forsale/item/28139555",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type BlocketAd = {
  url?: string;
  date?: string;
  image?: string;
  price?: number;
  title?: string;
  currency?: string;
  location?: string;
  description?: string;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "https://www.blocket.se/recommerce/forsale/item/28139555",
});

const response = await fetch(`https://api.piloterr.com/v2/blocket/ad?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as BlocketAd;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/blocket/ad
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.blocket.se/recommerce/forsale/item/28139555"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "url": "https://www.blocket.se/recommerce/forsale/item/28139555",
  "date": "2026-11-10",
  "image": "https://images.blocketcdn.se/dynamic/default/item/28139555/c6b04927-aa66-49af-b85f-9738b6a23d23",
  "price": 1800,
  "title": "Batavus cykel 12 månaders garanti",
  "currency": "SEK",
  "location": "21376 Malmö",
  "description": "Svart Batavus, bekväm och pålitlig elcykel som fungerar felfritt och är i fint skick.",
  "price_display": "1 800 kr"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `url` | string |  |
| `date` | string |  |
| `image` | string |  |
| `price` | integer |  |
| `title` | string |  |
| `currency` | string |  |
| `location` | string |  |
| `description` | string |  |
| `price_display` | string |  |

## Blocket Search API

Search Blocket Till salu, the general for-sale marketplace on Blocket, by keyword or results URL with paging. Mobility, including cars, is not searched.

`GET | POST https://api.piloterr.com/v2/blocket/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword or a full results URL. Example: cykel |
| `page` | number | — | Page number, starting at 1. Example: 2 |
| `return_page_source` | boolean | — | Return the page HTML instead of the parsed listing |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/blocket/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "cykel",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type BlocketSearch = {
  results?: {
    url?: string;
    date?: string;
    image?: string;
    price?: number;
    title?: string;
    currency?: string;
    location?: string;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "cykel",
});

const response = await fetch(`https://api.piloterr.com/v2/blocket/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as BlocketSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/blocket/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "cykel"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "url": "https://www.blocket.se/recommerce/forsale/item/28139555",
      "date": "2026-11-30",
      "image": "https://images.blocketcdn.se/dynamic/default/item/28139555/c6b04927-aa66-49af-b85f-9738b6a23d23",
      "price": 1800,
      "title": "Batavus cykel 12 månaders garanti",
      "currency": "SEK",
      "location": "Malmö",
      "price_display": "1 800 kr"
    }
  ],
  "pagination": {
    "next": "https://www.blocket.se/recommerce/forsale/search?q=cykel&page=2",
    "page": 1,
    "per_page": 53,
    "total_pages": 50,
    "total_results": 20587
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].url` | string |  |
| `results[].date` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].title` | string |  |
| `results[].currency` | string |  |
| `results[].location` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object |  |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Ad | Search |
|---|---|---|
| cURL (Bash) | [`ad`](examples/curl/ad.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`ad`](examples/php/ad.php) | [`search`](examples/php/search.php) |
| C# | [`ad`](examples/csharp/Ad.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`ad`](examples/go/ad.go) | [`search`](examples/go/search.go) |
| Java | [`ad`](examples/java/AdExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`ad`](examples/ruby/ad.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`ad`](examples/nodejs/ad.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Blocket plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Blocket?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/blocket/ad` **100**, `/v2/blocket/search` **200**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the Blocket API return?

Each endpoint returns structured JSON: **Blocket Ad** — `url`, `date`, `image`, `price`, `title`, `currency`; **Blocket Search** — `results[]`, `results[].url`, `results[].date`, `results[].image`, `results[].price`, `results[].title`.

### How do I paginate Blocket results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Automobile.tn Scraper API](https://github.com/piloterr/automobiletn-scraper)
- [Autoplius Scraper API](https://github.com/piloterr/autoplius-scraper)
- [AutoScout24 Scraper API](https://github.com/piloterr/autoscout24-scraper)
- [Autotalli Scraper API](https://github.com/piloterr/autotalli-scraper)
- [Autotrader Scraper API](https://github.com/piloterr/autotrader-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Blocket is a trademark of its respective owner. This repository is not affiliated with or endorsed by Blocket. Examples are released under the MIT license.</sub>
