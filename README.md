[Lagerhaus Scraper](https://apify.com/studio-amba/lagerhaus-scraper?fpr=data)

# Lagerhaus Scraper

Scrapes products from Lagerhaus.se, a Swedish home decor and gift shop. Think candles, kitchenware, seasonal decorations, and cozy Scandinavian design.

## Input

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `categoryUrls` | Array | No | One or more Lagerhaus category page URLs |
| `searchQuery` | String | No | Search keyword (default: `"ljus"` -- candles) |
| `maxResults` | Integer | No | Cap results (default: 100) |
| `proxyConfiguration` | Object | No | Proxy settings |

## What gets scraped

The scraper visits listing pages, finds product cards, enqueues detail pages, and extracts structured data from each product page using `itemprop` attributes and common CSS selectors.

## Output

| Field | Type | Example |
| --- | --- | --- |
| `name` | String | `"Blockljus 15 cm"` |
| `brand` | String | `"Lagerhaus"` |
| `price` | Number | `49` |
| `originalPrice` | Number | `69` |
| `currency` | String | `"SEK"` |
| `sku` | String | Product SKU |
| `inStock` | Boolean | `true` |
| `rating` | Number | `4.5` |
| `imageUrl` | String | Image URL |
| `description` | String | Product description |
| `category` | String | Last breadcrumb item |

```
{
    "name": "Blockljus 15 cm",
    "brand": "Lagerhaus",
    "price": 49,
    "currency": "SEK",
    "inStock": true,
    "category": "Ljus & Ljusstakar",
    "url": "https://www.lagerhaus.se/blockljus-15-cm",
    "scrapedAt": "2026-03-16T10:00:00.000Z"
}
```

## Limitations

- Lagerhaus.se is a Swedish-only site; all content is in Swedish
- Product card parsing on listing pages yields only basic data (name, price, link); full details require visiting each product page