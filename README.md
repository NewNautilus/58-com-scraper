[58 Com Scraper](https://apify.com/fatihtahta/58-com-scraper?fpr=data)

## Overview

58.com is one of China’s largest classified marketplaces, spanning residential real estate, rentals, jobs, vehicles, services, and more. This actor automates the collection of publicly available property listing details—bringing together pricing, layout, location hints, and publication timing in a structured dataset. By delegating the heavy lifting to a proven workflow, you get dependable coverage of fresh listings without manual copy-paste work or inconsistent results.

The scraper is tuned for reliability, handles large batches with minimal supervision, and keeps results organized so you can plug them into your internal tools immediately. Whether you are tracking market shifts or building a custom property catalogue, it keeps data pipelines running smoothly and saves countless hours of repetitive browsing.

## Why Use This Actor

- **Market researchers & analysts** can monitor price movements, inventory changes, and neighborhood trends in near real-time.
- **Investment and brokerage teams** receive structured feeds for prospecting, comp analysis, and lead routing.
- **Developers & product teams** can enrich apps, dashboards, or alerts with normalized listing data straight from 58.com.
- **Data vendors & directory builders** can refresh portfolios, map supply across districts, and surface new opportunities quickly.

Common use cases include lead generation, market intelligence reporting, product tracking, territory planning, portfolio enrichment, and building localized directories. The actor focuses on consistency and scale so you can trust every run to deliver actionable records.

## Input Parameters

| Parameter | Type | Description | Default |
| --- | --- | --- | --- |
| `startUrls` | Array of strings | One or more 58.com listing pages to initiate the crawl (city, district, or filtered result URLs). | — |
| `limit` | Number | Maximum number of listings to save from all processed pages. Set this to control output size. | — |
| `proxyConfiguration` | Object | Configure how the actor connects to 58.com. Supports Apify Proxy settings including group selection. | `{"useApifyProxy": true, "apifyProxyGroups": ["RESIDENTIAL"]}` |

## Example Input

```
{
  "startUrls": [
    "https://bj.58.com/changping/ershoufang/j4/?PGTID=0d200001-0000-18af-35be-f0d43d7bec82&ClickID=1"
  ],
  "limit": 50000,
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"]
  }
}
```

## Example Output

```
{
  "id": "4252893323897865",
  "title": "龙凤山语 2室2厅1卫2阳台 独立客厅 落地窗",
  "url": "REDACTED",
  "mobileUrl": "REDACTED",
  "imageUrl": "REDACTED",
  "unitPriceYuanPerSqm": 29750,
  "areaSqm": 87.06,
  "floorLevel": "中层(共7层)",
  "postedAt": "2025-09-27T07:33:55.000Z",
  "bedrooms": 2,
  "livingRooms": 2,
  "bathrooms": 1,
  "communityName": "龙凤山语",
  "communityAddress": "REDACTED",
  "latitude": 40.206031,
  "longitude": 116.260383,
  "locationSummary": "龙凤山语",
  "sourcePage": "REDACTED"
}
```

Each record represents a single property listing, combining identifiers, descriptive text, pricing per square meter, size, floor information, publication timestamp, inferred room layout, community metadata, and geo hints. The `sourcePage` field keeps track of where the listing originated so you can reference or revisit the original page when needed.

## Notes & Limitations

- Always review and respect 58.com’s terms of service and applicable laws before collecting or using data.
- Data availability can vary by city, category, or time of day; consider scheduling recurring runs for full coverage.
- Ensure that any downstream usage of personal or location information complies with privacy regulations in your jurisdiction.

## Support

Questions or custom needs? Open an issue on the **Issues** tab of the actor page in Apify Console and it will be resolved around the clock.

Happy Scraping,

- Fatih