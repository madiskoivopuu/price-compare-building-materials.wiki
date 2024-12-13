# Search API
## Query search API
### Request
NOTE: This does not allow filtering by category. This also does not return categories for products. Another method will be used for categories.

Method: GET

Example URL: `https://puumarket.ee/?s=nae&src=product`

Parameters sent: via query string

Parameter documentation
| Parameter name | Example value | Comments & Notes |
| - | - | - |
| s | nael | Query string, must be at least 3 chars long, otherwise search wont work |
| src | product | Search result filter. We want products, since then no pagination is needed. |

### Response
HTML page: [example](https://gist.github.com/madiskoivopuu/7c4acf0af2fe967f3555b11a53e7b361)

This page has to be scraped for data. All product HTML elements for product data can be fetched with the query selector `.grid > div.item`, some items in there might be categories, but can be filtered out if "tootekategooria" is found in a link.

**Documentation for mapping HTML elements to ProductDto fields**
| ProductDto field | CSS selector | Example value | Comments & Notes |
| - | - | - | - |
| Store store | - | PUUMARKET | Constant value |
| String name | .product-title > a | Liistunael 1,7x32mm peitpea (100tk) valge | Value: text content of the <a> tag |
| Double price | .text-primary > .amount > bdi | €8.90 | Text content of the bdi tag. Currency symbol needs to be replaced in the string, could probably be done by getting the currency with ".amount > .woocommerce-Price-currencySymbol" |
| Unit unit | .product-price > .text-primary > .badge | karp | - |
| StockInLocationsDto stock | li.d-flex.m-0 | `<li class="d-flex justify-content-between m-0"><span><i class="icon-stock text-accent"></i> <strong>Mustamäe</strong></span> <span>3 karp</span></li>` | Selector returns multiple elements, so all of them have to be accounted for |
| String linkToProduct | .product-title > a  | [https://puumarket.ee/toode/ehitusnael-25x60mm-1kg/](https://puumarket.ee/toode/ehitusnael-25x60mm-1kg/) | href attribute value of the <a> tag |
| String linkToPicture | img | `https://cdn.puumarket.ee/upload/256/106034-256x256.webp` | Value: src attribute of the <img> tag |

## Category listings API
### Request
Method: GET

Example URL: `https://puumarket.ee/tootekategooria/puit/sisevoodrilauad/servamata-sisevoodrilauad/`

No params needed

### Response
It's basically the same as Search API, products are listed in the same way. No extra work needed to parse info to ProductDto.