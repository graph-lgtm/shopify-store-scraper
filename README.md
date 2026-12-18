# Shopify Store Scraper: Products & Collections

This Shopify product scraper reads the public JSON endpoints of any Shopify store and returns every product with its variants, prices, stock flag, images, tags and, optionally, its collections. Give it a store domain, a collection URL or a product URL, and download the dataset as JSON, CSV or Excel or pull it through the Apify API. No login, no Shopify API key and no proxies are needed for most stores.

It is built for price monitoring, competitor catalog tracking, product research across many stores and feed building. One row is one product with its identity, vendor, type, tags, price range, compare-at price, stock flag, options, images, dates, descriptions and all variants with SKU, price and availability. Switch on `oneRowPerVariant` and every size or color becomes its own row.

**Where it runs:** [https://apify.com/graphphd/shopify-store-scraper](https://apify.com/graphphd/shopify-store-scraper) on the Apify platform. **Price:** $1 per 1,000 products, plus $0.001 per run; the same on every Apify plan, and the free plan's monthly credit is enough for a first run. You pay for rows saved to the dataset, nothing else.

**Availability (December 2026):** the Store page opens in mid-January 2027, because Apify lets a new account publish five Actors per month and the first five went ahead of this one. Until then the Actor runs by invitation: [open an issue](https://github.com/graph-lgtm/shopify-store-scraper/issues/new) with the email of your Apify account and I will share the Actor with you. The examples below work unchanged once you have access.

This repository holds ready-to-run examples for calling the Actor from Python, Node.js, curl and a schedule, plus example inputs and a redacted sample of the output. The Actor's own documentation (every field, FAQ, limits) is on the Store page.

## Quick start

1. Create a free Apify account and copy the API token from **Settings → API & Integrations**.
2. Put the token in the `APIFY_TOKEN` environment variable.
3. Run one of the examples. Each one reads [`input.example.json`](input.example.json), starts the Actor, waits for it to finish and prints the first rows.

**Python**

```bash
pip install apify-client
python examples/run.py
```

**Node.js**

```bash
cd examples && npm install
node run.mjs
```

**curl** (one call that runs the Actor and returns the dataset as CSV):

```bash
bash examples/run.sh
```

No code: open the [Store page](https://apify.com/graphphd/shopify-store-scraper), paste the same input into the form and press **Start**. The results appear under **Storage → Dataset**, downloadable as JSON, CSV or Excel.

## Example input

```json
{
  "storeUrls": [
    "https://www.allbirds.com/collections/mens",
    "gymshark.com"
  ],
  "maxProductsPerStore": 100,
  "includeDescription": false,
  "maxResults": 200
}
```

### Input fields

| Field | Type | Default | What it does |
|---|---|---|---|
| `storeUrls` (required) | list | prefilled: `["https://www.allbirds.com"]` | Shopify store domains (e.g. allbirds.com), collection URLs (.../collections/sale) or product URLs (.../products/handle). |
| `maxResults` | integer | `1000` | Stop after this many products across all stores. You pay per product saved. |
| `maxProductsPerStore` | integer | `10000` | Cap per store, useful for sampling a large catalog. |
| `oneRowPerVariant` | boolean | `false` | Output every variant (size, color) as its own row with its SKU and price. |
| `includeDescription` | boolean | `true` | Add plain-text and HTML product descriptions. |
| `fetchCollections` | boolean | `false` | Also read every collection and add a 'collections' list to each product. |

`proxyConfiguration` (Apify Proxy settings) is also accepted; the Store page says when it helps.

## Output

One row per product. Fields in the sample: `available`, `collection`, `compareAtPriceMax`, `createdAt`, `description`, `descriptionHtml`, `featuredImage`, `handle`, `id`, `images`, `options`, `priceMax`, `priceMin`, `productType`, `publishedAt`, `store`, `tags`, `title`, `updatedAt`, `url`, `variants`, `variantsCount`, `vendor`.

[`output.sample.json`](output.sample.json) holds a few real rows from a recent run, with personal fields blanked and long texts shortened.

## Run it on a schedule

In Apify Console open the Actor, choose **Schedules**, pick the interval and save the input. Add a webhook or an integration (Slack, email, Google Sheets, Make, Zapier, n8n) under **Integrations** to get the new rows where you work. The [Apify integrations docs](https://docs.apify.com/platform/integrations) list the options.

## Notes

- Source: the public JSON endpoints every Shopify store exposes. Use the data in line with the source's terms and the law that applies to you.
- Questions and problems: open an issue in this repository or use the **Issues** tab on the Store page.
- More Actors by the same author: [github.com/graph-lgtm](https://github.com/graph-lgtm) and [apify.com/graphphd](https://apify.com/graphphd).

## License

The examples in this repository are MIT licensed. The Actor itself runs on Apify and is not part of this repository.
