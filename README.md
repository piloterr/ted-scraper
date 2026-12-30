<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=ted-scraper"><img src="images/banner.png" alt="TED (EU tenders) Scraper API by Piloterr – scrape TED (EU tenders) data as JSON" width="100%"></a>
</p>

# TED (EU tenders) Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=ted-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr TED (EU tenders) Scraper API** lets you extract public data from TED (EU tenders) as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **TED Notice API** — Read one recent TED procurement notice by publication number or URL: buyer, deadline, value, description, lots, award winners and documents.
- **TED Search API** — Search the latest TED (Tenders Electronic Daily) procurement notices by keyword, buyer, country, place or CPV code, for EU tender monitoring.

Use it for lead generation, CRM enrichment, market mapping, investment research or job market analytics.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [TED Notice API](#ted-notice-api) | `/v2/ted/notice` | 100 | Read one recent TED procurement notice by publication number or URL |
| [TED Search API](#ted-search-api) | `/v2/ted/search` | 100 | Search the latest TED (Tenders Electronic Daily) procurement notices by keyword, buyer, country, place or CPV code, for EU tender monitoring. |

## Table of contents

- [How it works](#how-it-works)
- [TED Notice API](#ted-notice-api)
- [TED Search API](#ted-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=ted-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## TED Notice API

Read one recent TED procurement notice by publication number or URL: buyer, deadline, value, description, lots, award winners and documents.

`GET | POST https://api.piloterr.com/v2/ted/notice` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Publication number or TED notice URL of a notice from the latest published issue. A keyword or a search URL returns 400. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/ted/notice",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "903429-2026",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type TedNotice = {
  cpv?: string[];
  url?: string;
  lots?: {
    title?: string;
    description?: string;
  }[];
  oj_s?: string;
  place?: string;
  title?: string;
  awards?: unknown[];
  currency?: unknown;
  deadline?: unknown;
  documents?: string[];
  languages?: string[];
  procedure?: string;
  buyer_name?: string;
  description?: string;
  legal_basis?: string;
  notice_type?: string;
  buyer_country?: string;
  dispatch_date?: string;
  value_display?: unknown;
  estimated_value?: number;
  publication_date?: string;
  publication_number?: string;
};

const params = new URLSearchParams({
  "query": "903429-2026",
});

const response = await fetch(`https://api.piloterr.com/v2/ted/notice?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as TedNotice;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/ted/notice
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "903429-2026"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "cpv": [
    "72000000",
    "72224000"
  ],
  "url": "https://ted.europa.eu/en/notice/-/detail/903429-2026",
  "lots": [
    {
      "title": "MOE EXSYCC Enedis - Lot 1 – PILOTAGE",
      "description": "Les prestations de pilotage ont pour objet d’apporter à ENEDIS un appui opérationnel, méthodologique et stratégique dans le pilotage de s…"
    },
    {
      "title": "MOE EXSYCC Enedis - LOT 2 : BUILD ET INTEGRATION SI",
      "description": "Le lot couvre la conception, la réalisation, l’intégration, la qualification, le déploiement et la mise en service de solutions et d’évol…"
    }
  ],
  "oj_s": "251/2026",
  "place": "FRZZZ",
  "title": "France – IT services: consulting, software development, Internet and support – Marché MOE pour la Direction Technique et le pôle EXSYCC d…",
  "awards": [],
  "currency": null,
  "deadline": null,
  "documents": [
    "https://pha2.edf.com"
  ],
  "languages": [
    "bul",
    "ces"
  ],
  "procedure": "oth-mult",
  "buyer_name": "EDF SA",
  "description": "Marché d'une durée de 8 ans maximum (3 ans fermes + 5 options de 12 mois) pour les prestations de MOE pour la Direction Technique et le p…",
  "legal_basis": "32014L0025",
  "notice_type": "cn-standard",
  "buyer_country": "FRA",
  "dispatch_date": "2026-12-24",
  "value_display": null,
  "estimated_value": null,
  "publication_date": "2026-12-28",
  "publication_number": "903429-2026"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `cpv` | string[] | CPV classification codes. |
| `url` | string | URL of the notice on TED. |
| `lots[]` | object[] | Lots with title and description, either of which can be null. |
| `lots[].title` | string |  |
| `lots[].description` | string |  |
| `oj_s` | string | Official Journal supplement issue. |
| `place` | string | Place of performance code. |
| `title` | string | Title of the notice. |
| `awards` | any[] | Winners named in the notice, each with a name. Empty when none is published. |
| `currency` | null | Currency of the value, or null. |
| `deadline` | null | Submission deadline, or null. |
| `documents` | string[] | Links to the tender documents. |
| `languages` | string[] | Language codes available for the notice title. |
| `procedure` | string | Procedure type code, such as open or neg-w-call. |
| `buyer_name` | string | Name of the buyer. |
| `description` | string | Description of the procurement. |
| `legal_basis` | string | Identifier of the legal basis, such as 32014L0024. |
| `notice_type` | string | Notice type code, such as cn-standard or can-standard. |
| `buyer_country` | string | Buyer country, ISO three letter code. |
| `dispatch_date` | string | Date the notice was sent for publication. |
| `value_display` | null | Value followed by its currency, or null. |
| `estimated_value` | number | Estimated or total value, or null. |
| `publication_date` | string | Publication date. |
| `publication_number` | string | TED publication number. |

## TED Search API

Search the latest TED (Tenders Electronic Daily) procurement notices by keyword, buyer, country, place or CPV code, for EU tender monitoring.

`GET | POST https://api.piloterr.com/v2/ted/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | — | Keyword searched in the full text, publication number, TED expert query containing =, or TED search URL. Optional when a filter is set. |
| `notice_type` | string | — | TED notice type code, such as cn-standard or can-standard. |
| `country` | string | — | Buyer country as a two or three letter ISO code. A country name returns 400. |
| `place` | string | — | Place of performance: country code or NUTS code. |
| `cpv` | string | — | CPV code, or a prefix ending with a star. |
| `buyer` | string | — | Buyer name, matched as a phrase. |
| `page` | number | — | Page number from 1. A page past the last one returns 404. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/ted/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "software",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type TedSearch = {
  results?: {
    cpv?: string[];
    url?: string;
    place?: string;
    title?: string;
    currency?: unknown;
    deadline?: string;
    buyer_name?: string;
    notice_type?: string;
    buyer_country?: string;
    value_display?: unknown;
    estimated_value?: unknown;
    publication_date?: string;
    publication_number?: string;
  }[];
  pagination?: {
    next?: unknown;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "software",
});

const response = await fetch(`https://api.piloterr.com/v2/ted/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as TedSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/ted/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "software"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "cpv": [
        "72200000",
        "72263000"
      ],
      "url": "https://ted.europa.eu/en/notice/-/detail/903851-2026",
      "place": "DEF06",
      "title": "Germany – Software programming and consultancy services – Vereinigte Stadtwerke wg. Beschaffung energie- und wasserwirtschaftliches IT-Sy…",
      "currency": null,
      "deadline": "2027-01-22",
      "buyer_name": "Vereinigte Stadtwerke Netz GmbH",
      "notice_type": "cn-standard",
      "buyer_country": "DEU",
      "value_display": null,
      "estimated_value": null,
      "publication_date": "2026-12-28",
      "publication_number": "903851-2026"
    },
    {
      "cpv": [
        "48219300",
        "72263000"
      ],
      "url": "https://ted.europa.eu/en/notice/-/detail/903882-2026",
      "place": "DEA36",
      "title": "Germany – Administration software package – Beschaffung eines Fachverfahrens für den Fachdienst Umwelt",
      "currency": null,
      "deadline": null,
      "buyer_name": "Kreis Recklinghausen, Der Landrat",
      "notice_type": "veat",
      "buyer_country": "DEU",
      "value_display": null,
      "estimated_value": null,
      "publication_date": "2026-12-28",
      "publication_number": "903882-2026"
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 20,
    "total_pages": 1,
    "total_results": 7
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Notice cards with publication_number, title, notice_type, url, publication_date, deadline, buyer_name, buyer_country, place, cpv, estimated_value, currency and  |
| `results[].cpv` | string[] |  |
| `results[].url` | string |  |
| `results[].place` | string |  |
| `results[].title` | string |  |
| `results[].currency` | null |  |
| `results[].deadline` | string |  |
| `results[].buyer_name` | string |  |
| `results[].notice_type` | string |  |
| `results[].buyer_country` | string |  |
| `results[].value_display` | null |  |
| `results[].estimated_value` | null |  |
| `results[].publication_date` | string |  |
| `results[].publication_number` | string |  |
| `pagination` | object | page, per_page (20), total_results, total_pages and next, a TED search URL for the following page or null. |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | TED Notice | TED Search |
|---|---|---|
| cURL (Bash) | [`notice`](examples/curl/notice.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`notice`](examples/php/notice.php) | [`search`](examples/php/search.php) |
| C# | [`notice`](examples/csharp/Notice.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`notice`](examples/go/notice.go) | [`search`](examples/go/search.go) |
| Java | [`notice`](examples/java/NoticeExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`notice`](examples/ruby/notice.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`notice`](examples/nodejs/notice.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Lead generation** — Build target account lists from public company data.
- **CRM enrichment** — Keep firmographics, websites and descriptions up to date.
- **Market mapping** — Map competitors and segments across countries and industries.
- **Investment research** — Screen companies, funding and signals for deal flow.
- **Job market analytics** — Track hiring, roles and salaries where available.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — TED (EU tenders) plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=ted-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape TED (EU tenders)?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/ted/notice` **100**, `/v2/ted/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=ted-scraper) for plans.

### What data does the TED (EU tenders) API return?

Each endpoint returns structured JSON: **TED Notice** — `cpv`, `url`, `lots[]`, `lots[].title`, `lots[].description`, `oj_s`; **TED Search** — `results[]`, `results[].cpv`, `results[].url`, `results[].place`, `results[].title`, `results[].currency`.

### How do I paginate TED (EU tenders) results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I target a specific country or language?

Yes, use `country` — see the parameter tables above for accepted values.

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

- [Capterra Scraper API](https://github.com/piloterr/capterra-scraper)
- [ClearedJobs Scraper API](https://github.com/piloterr/clearedjobs-scraper)
- [Company Database Scraper API](https://github.com/piloterr/company-data-api)
- [Crunchbase Scraper API](https://github.com/piloterr/crunchbase-scraper)
- [Europages Scraper API](https://github.com/piloterr/europages-scraper)
- [Fiverr Scraper API](https://github.com/piloterr/fiverr-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=ted-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=ted-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=ted-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=ted-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>TED (EU tenders) is a trademark of its respective owner. This repository is not affiliated with or endorsed by TED (EU tenders). Examples are released under the MIT license.</sub>
