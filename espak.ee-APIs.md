# Search API
## Request
Method: GET

Request URL: `https://utkuha7jt0-dsn.algolia.net/1/indexes/*/queries?x-algolia-agent=Algolia%20for%20JavaScript%20(4.10.5)%3B%20Browser%20(lite)%3B%20autocomplete-core%20(1.17.7)%3B%20autocomplete-js%20(1.17.7)&x-algolia-api-key=b9c55a35ad2799389ce3d4584a5f9def&x-algolia-application-id=UTKUHA7JT0`

Parameters sent: via request body as JSON

Request body example:
```json
{
  "requests": [
    {
      "indexName": "vwwm_posts_product",
      "query": "a",
      "params": "page=1&hitsPerPage=100&highlightPreTag=__aa-highlight__&highlightPostTag=__%2Faa-highlight__&clickAnalytics=true&facetFilters=%5B%22stock_status%3Ain-stock%22%2C%20%22taxonomies.product_cat%3Akipsplaat%22%5D&attributesToSnippet=%5B%22post_title%3A10%22%2C%22description%3A35%22%5D&snippetEllipsisText=%E2%80%A6"
    }
  ]
}
```

**Request quick reference documentation**
| JSONPath | Example value(s) | Comments & Notes |
| - | - | - |
| $.requests[0].query | a | The search query |
| $.requests[0].params, facetFilters query string | **URL DECODED**<br>["stock_status:in-stock", ["taxonomies.product_cat:kipsplaat", "taxonomies.product_cat:vineer"]] | Allows us to filter products by category. The format is more specifically documented [here](https://www.algolia.com/doc/api-reference/api-parameters/facetFilters/), but [[c, b], a] basically translates to the filter (c OR b) AND a |

## Response
Response JSON: [example](https://gist.github.com/madiskoivopuu/3bba4f1071381011cf0d978080f7054f)

**Documentation for mapping response to ProductDto fields**
| ProductDto field | JSONPath | Example value | Comments & Notes |
| - | - | - | - |
| Store store | - | ESPAK | Constant value |
| String name | $.results[0].hits[0].post_title | KIPSPLAADI TIHENDUSTEIP GYPROC GTS 9 100M*50M | - |
| Double price | $.results[0].hits[0].regular_price | 77.7 | Regular price for customers who don't have a discount card |
| Unit unit | - | - | API does not contain unit data, has to be scraped from product page |
| StockInLocationsDto stock | - | - | ESPAK never contains store data. When purchasing from webshop, you can always go and fetch the product from Tallinn. |
| String linkToProduct | $.results[0].hits[0].permalink | https://espak.ee/epood/toode/kipsplaat-gyproc-4pro-1251220/ | Absolute link to product page |
| String linkToPicture | $.results[0].hits[0].images.thumbnail.url | https://espak.ee/epood/wp-content/uploads/2022/04/GTS-9-3-150x150.jpg | Image link is in the 'src' attribute |

# Specific product page
## Request
Method: GET

Example URL: `https://espak.ee/epood/toode/kipsplaat-gyproc-4pro-1251220/`

## Response
HTML page: [example](https://gist.github.com/madiskoivopuu/3bba4f1071381011cf0d978080f7054f)

Documentation for ProductDto fields that were not covered by the search API.
| ProductDto field | CSS selector | Example value | Comments & Notes |
| - | - | - | - |
| Unit unit | div.unit | RULL | - |
| StockInLocationsDto stock | - | - | No location data returned. From CS, we know that the webshop reflects the product's stock in Tallinn physical store. So if a product is in stock in the webshop, it is available to be purchased from ESPAK Tallinn |