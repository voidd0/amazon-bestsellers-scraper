# Amazon Bestsellers Scraper: export to CSV or JSON with Python, Node.js or curl

Amazon bestsellers scraper for Amazon.com Best Sellers and New Releases lists by category link: rank, ASIN, title, price, star rating, ratings count, image and product link. Paste category links, pick the list, get one row per ranked product.

This repository has ready scripts for the [Amazon Bestsellers Scraper: New Releases | $1.00 per 1,000](https://apify.com/v0iddo/amazon-bestsellers-scraper) Actor on Apify. The Actor does the
fetching, paging and cleaning; the scripts here run it with your input and save the results as a CSV or JSON file.

## Quick start

1. Create an Apify account and copy your API token from
   [Console > Settings > Integrations](https://console.apify.com/settings/integrations).
2. Install the client and run the script with the example input:

```bash
pip install "apify-client>=2"
export APIFY_TOKEN=your_token
python run.py input.json -o results.csv --max-items 50
```

Edit `input.json` for your own run. You can also run the Actor in the browser on its
[Apify page](https://apify.com/v0iddo/amazon-bestsellers-scraper), schedule it there, and connect its output to Google Sheets, Slack, Zapier or Make.

## Input

The example input (`input.json`):

```json
{
  "categoryUrls": [
    "https://www.amazon.com/gp/bestsellers/electronics"
  ],
  "maxItems": 20
}
```

| Field | Type | What it does |
| --- | --- | --- |
| `categoryUrls` | array | Amazon.com Best Sellers category links, for example https://www.amazon.com/gp/bestsellers/electronics or a sub-category such as https://www.amazon.com/Best-S... |
| `listType` | string | Which Amazon list to read for every category link. |
| `maxPages` | integer | Page 1 gives ranks 1 to 30 and page 2 gives ranks 51 to 80 with all details. |
| `fillRankGaps` | boolean | Adds the ranks 31 to 50 and 81 to 100. |
| `subcategoryDepth` | integer | 0 reads only the links above. |
| `maxItems` | integer | The run stops after this many result rows. |

## Output

One row per result. A real row from a run of the example input (more in
[`examples/sample-output.json`](examples/sample-output.json)):

```json
{
  "rank": 1,
  "asin": "B08JHCVHTY",
  "title": "blink plus plan with monthly auto-renewal",
  "price": 11.99,
  "currency": "USD",
  "rating": 4.4,
  "ratingsCount": 283098,
  "image": "https://images-na.ssl-images-amazon.com/images/I/31YHGbJsldL._AC_UL900_SR900,600_.png",
  "url": "https://www.amazon.com/dp/B08JHCVHTY",
  "category": "Electronics",
  "categoryUrl": "https://www.amazon.com/gp/bestsellers/electronics",
  "listType": "bestsellers",
  "offersCount": null,
  "categoryPath": "Electronics",
  "subcategoryLevel": 0
}
```

Fields: `rank`, `asin`, `title`, `price`, `currency`, `rating`, `ratingsCount`, `image`, `url`, `category`, `categoryUrl`, `listType`, `offersCount`, `categoryPath`, `subcategoryLevel`.

## Node.js

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('v0iddo/amazon-bestsellers-scraper').call({"categoryUrls": ["https://www.amazon.com/gp/bestsellers/electronics"], "maxItems": 20});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

Full example: [`examples/node/run.mjs`](examples/node/run.mjs).

## Any language: one HTTP request

```bash
curl -X POST "https://api.apify.com/v2/acts/v0iddo~amazon-bestsellers-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"categoryUrls": ["https://www.amazon.com/gp/bestsellers/electronics"], "maxItems": 20}'
```

The response is the JSON array of results.

## Cost

The Actor is paid per result: **$1.00 per 1,000 results**, nothing per run. `maxItems` caps the rows, and so the cost, of one run. A new Apify account gets $5 of platform credit every month.

## License

MIT for the code in this repository. Made by [vøiddo](https://voiddo.com/?src=gh).
