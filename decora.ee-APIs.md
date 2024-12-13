# Search API
## Request
Method: POST

Request URL: `https://decoracsv2.ksearchnet.com/cs/v2/search`

Parameters sent: through request body

Request body example:
```json
{
  "context": {
    "apiKeys": [
      "klevu-159479682665411675"
    ]
  },
  "recordQueries": [
    {
      "id": "productList",
      "typeOfRequest": "SEARCH",
      "settings": {
        "query": {
          "term": "kipsplaat"
        },
        "typeOfRecords": [
          "KLEVU_PRODUCT"
        ],
        "limit": 12,
        "offset": 0,
        "typeOfSearch": "AND",
        "searchPrefs": [
          "searchCompoundsAsAndQuery"
        ],
        "sort": "RELEVANCE",
        "fallbackQueryId": "productListFallback"
      },
      "filters": {
        "filtersToReturn": {
          "enabled": true,
          "rangeFilterSettings": [
            {
              "key": "klevu_price",
              "minMax": "true"
            }
          ]
        },
        "applyFilters": {
          "filters": [
            {
              "key": "category",
              "values": [
                "Kipsplaadid"
              ],
              "settings": {
                "singleSelect": "false"
              }
            }
          ]
        }
      }
    },
    {
      "id": "productListFallback",
      "typeOfRequest": "SEARCH",
      "isFallbackQuery": "true",
      "settings": {
        "query": {
          "term": "*"
        },
        "typeOfRecords": [
          "KLEVU_PRODUCT"
        ],
        "limit": 12,
        "searchPrefs": [
          "excludeDescription",
          "searchCompoundsAsAndQuery"
        ],
        "sort": "RELEVANCE"
      },
      "filters": {
        "filtersToReturn": {
          "enabled": true
        }
      }
    }
  ]
}
```

**Request quick reference documentation**
| JSONPath | Example value | Comments & Notes |
| - | - | - |
| $.recordQueries[0].settings.query.term | kipsplaat | The query for the search |
| $.recordQueries[0].applyFilters.filters[0].values | ["Kipsplaadid"] | decora.ee categories, multiple can be used to filter products. We need to map ematerjal.ee cat to decora.ee cat |
| $.recordQueries[0].settings.limit | 12 | Limit for the amount of results the API returns.<br>From some API testing request, it seems that the limit can be increased up to 100 |
| $.recordQueries[0].settings.offset | 0 | The number of products to skip over, it's basically the page nr |

## Response
Response type: application/json

Response example:

```json
{
    "meta": {
        "qTime": 78,
        "responseCode": 200
    },
    "queryResults": [
        {
            "id": "productList",
            "meta": {
                "qTime": 76,
                "noOfResults": 12,
                "totalResultsFound": 24,
                "typeOfSearch": "AND",
                "offset": 0,
                "debuggingInformation": {},
                "notificationCode": 1,
                "searchedTerm": "kipsplaat",
                "apiKey": "klevu-159479682665411675",
                "isPersonalised": false
            },
            "records": [
                {
                    "discount": "",
                    "hideGroupPrices": "",
                    "itemGroupId": "",
                    "freeShipping": "",
                    "storeBaseCurrency": "EUR",
                    "price": "19.2",
                    "toPrice": "",
                    "imageUrl": "https://media.decora.ee/klevu_images/200X200/e/9/1/3/e9130e40a66163f192972cfe32d4d79de534a9ca_4443812.jpg",
                    "construction": "Erikõva",
                    "inStock": "yes",
                    "currency": "EUR",
                    "id": "119643",
                    "use_directo_stock": "Yes",
                    "imageHover": "",
                    "sku": "131226",
                    "basePrice": "19.2",
                    "startPrice": "19.2",
                    "image": "https://media.decora.ee/klevu_images/200X200/e/9/1/3/e9130e40a66163f192972cfe32d4d79de534a9ca_4443812.jpg",
                    "deliveryInfo": "",
                    "product_discount": "No",
                    "hideAddToCart": "",
                    "salePrice": "19.2",
                    "swatchesInfo": "",
                    "weight": "60.000000",
                    "klevu_category": "KLEVU_PRODUCT;;Ehitusmaterjalid;Ehitusplaadid;Kipsplaadid  @ku@kuCategory@ku@",
                    "totalVariants": 0,
                    "brand_name": "Gyproc",
                    "groupPrices": "",
                    "url": "https://www.decora.ee/kipsplaat-gek-eritugev-12-5x1200x2600",
                    "unit": "plaat",
                    "name": "Kipsplaat GEK eritugev 12,5x1200x2600",
                    "shortDesc": "Kipsplaat GEK 13mm on tugevdatud kipsplaat. Sobib kasutada seinakonstruktsioonidesse, milledelt nõutakse suuremat mehhaanilist vastupidavust. Näiteks lasteaiad, koolimajad, ühiskondlike hoonete koridorid jne.",
                    "category": "Kipsplaadid",
                    "typeOfRecord": "KLEVU_PRODUCT"
                },
[.......................]
                {
                    "discount": "",
                    "hideGroupPrices": "",
                    "itemGroupId": "",
                    "freeShipping": "",
                    "storeBaseCurrency": "EUR",
                    "price": "21.6",
                    "toPrice": "",
                    "imageUrl": "https://media.decora.ee/klevu_images/200X200/3/3/a/5/33a53a09b4c7bcc5c1dd7136aff7df26eb03cc05_4435092.jpg",
                    "construction": "Niiskuskindel",
                    "inStock": "yes",
                    "currency": "EUR",
                    "id": "119678",
                    "use_directo_stock": "Yes",
                    "imageHover": "",
                    "sku": "1811",
                    "basePrice": "21.6",
                    "startPrice": "21.6",
                    "image": "https://media.decora.ee/klevu_images/200X200/3/3/a/5/33a53a09b4c7bcc5c1dd7136aff7df26eb03cc05_4435092.jpg",
                    "deliveryInfo": "",
                    "product_discount": "No",
                    "hideAddToCart": "",
                    "salePrice": "21.6",
                    "swatchesInfo": "",
                    "weight": "80.000000",
                    "klevu_category": "KLEVU_PRODUCT;;Ehitusmaterjalid;Ehitusplaadid;Kipsplaadid  @ku@kuCategory@ku@",
                    "totalVariants": 0,
                    "brand_name": "Gyproc",
                    "groupPrices": "",
                    "url": "https://www.decora.ee/9961-kipsplaat-gkbi-niiskuskindlam-125x1200x3000",
                    "unit": "plaat",
                    "name": "Kipsplaat GKBI niiskuskindlam 12,5x1200x3000",
                    "shortDesc": "Kasutatakse lühiajaliselt suurema õhuniiskusega ruumides, vannitubade ja dushiruumide seinte ning lagede ehituseks.",
                    "category": "Kipsplaadid",
                    "typeOfRecord": "KLEVU_PRODUCT"
                },
                {
                    "discount": "",
                    "hideGroupPrices": "",
                    "itemGroupId": "",
                    "freeShipping": "",
                    "storeBaseCurrency": "EUR",
                    "price": "29",
                    "toPrice": "",
                    "imageUrl": "https://media.decora.ee/klevu_images/200X200/2/d/b/6/2db6a3c71e977d633c91978fc2a3b2e9b6ed5e67_gfl.jpg",
                    "construction": "Tuletõkke",
                    "inStock": "yes",
                    "currency": "EUR",
                    "id": "153234",
                    "use_directo_stock": "Yes",
                    "imageHover": "",
                    "sku": "86928",
                    "basePrice": "29.0",
                    "startPrice": "29",
                    "image": "https://media.decora.ee/klevu_images/200X200/2/d/b/6/2db6a3c71e977d633c91978fc2a3b2e9b6ed5e67_gfl.jpg",
                    "deliveryInfo": "",
                    "product_discount": "No",
                    "hideAddToCart": "",
                    "salePrice": "29.0",
                    "swatchesInfo": "",
                    "weight": "80.000000",
                    "klevu_category": "KLEVU_PRODUCT;;Ehitusmaterjalid;Ehitusplaadid;Kipsplaadid  @ku@kuCategory@ku@",
                    "totalVariants": 0,
                    "brand_name": "Gyproc",
                    "groupPrices": "",
                    "url": "https://www.decora.ee/kipsplaat-gyproc-gfl-tuletokke-15x1200x3000mm",
                    "unit": "plaat",
                    "name": "Kipsplaat Gyproc GFL tuletõkke 15x1200x3000mm",
                    "shortDesc": "Armeeritud, kipsipõhine tuletõkkeplaat vahelagede ja püstakute tuletõkkekonstruktsioonidesse.",
                    "category": "Kipsplaadid",
                    "typeOfRecord": "KLEVU_PRODUCT"
                }
            ],
            "filters": [
                {
                    "key": "category",
                    "label": "Kategooria",
                    "type": "OPTIONS",
                    "options": [
                        {
                            "count": 24,
                            "name": "Kipsplaadid",
                            "value": "Kipsplaadid",
                            "selected": true
                        },
                        {
                            "count": 1,
                            "name": "Montaaživahud",
                            "value": "Montaaživahud",
                            "selected": false
                        },
                        {
                            "count": 1,
                            "name": "Pahtlid",
                            "value": "Pahtlid",
                            "selected": false
                        },
                        {
                            "count": 1,
                            "name": "Teibid",
                            "value": "Teibid",
                            "selected": false
                        }
                    ]
                },
                {
                    "key": "brand_name",
                    "label": "Kaubamärk",
                    "type": "OPTIONS",
                    "options": [
                        {
                            "count": 17,
                            "name": "Gyproc",
                            "value": "Gyproc",
                            "selected": false
                        },
                        {
                            "count": 3,
                            "name": "Knauf",
                            "value": "Knauf",
                            "selected": false
                        }
                    ]
                },
                {
                    "key": "klevu_price",
                    "label": "klevu_price",
                    "type": "SLIDER",
                    "min": "10.8",
                    "max": "29",
                    "start": null,
                    "end": null
                }
            ]
        }
    ]
}
```

**Documentation for mapping response to ProductDto fields**
| ProductDto field | JSONPath | Example value (first one if JSONPath selects multiple) |  Comments & Notes |
| - | - | - | - |
| Store store | - | DECORA | Constant value |
| String name | $.queryResults[0].records[*].name | Kipsplaat GEK eritugev 12,5x1200x2600 | - |
| Double price | $.queryResults[0].records[*].price | 29 | - |
| Unit unit | $.queryResults[0].records[*].unit | plaat |
| StockInLocationsDto stock | - | - | Can't be fetched from the search API, have to use another API |
| String linkToProduct | $.queryResults[0].records[*].url | https://www.decora.ee/kipsplaat-gek-eritugev-12-5x1200x2600 | - |
| String linkToPicture | $.queryResults[0].records[*].imageUrl | [click](https://media.decora.ee/klevu_images/200X200/e/9/1/3/e9130e40a66163f192972cfe32d4d79de534a9ca_4443812.jpg) | - |

# Stock API
## Request
Method: GET

Example URL: `https://www.decora.ee/stockavailability/load/stock/`
Parameters sent: via query string `https://www.decora.ee/stockavailability/load/stock/?product_sku=...&_=...`

**Parameter documentation**
| Parameter name | Example value | Comments & Notes |
| - | - | - |
| product_sku | 131226 | SKU of the product, returned by search API |
| _ | 1730191782447 | Unix timestamp for the time the request is sent |

## Response
**Fills StockInLocationsDto stock field**

Response type: application/json, but with HTML in it lol

Success response example:
```json
{
  "html": "\r\n    <tbody>\r\n            <tr class=\"store-row\">\r\n            <td class=\"store-name\">Jõgeva, Puiestee 38</td>\r\n            <td class=\"store-stock\">47</td>\r\n        </tr>\r\n            <tr class=\"store-row\">\r\n            <td class=\"store-name\">Pärnu, Suur-Jõe 57/1</td>\r\n            <td class=\"store-stock\">45</td>\r\n        </tr>\r\n            <tr class=\"store-row\">\r\n            <td class=\"store-name\">Tallinn, Laki põik 4</td>\r\n            <td class=\"store-stock\">233</td>\r\n        </tr>\r\n            <tr class=\"store-row\">\r\n            <td class=\"store-name\">Tartu, Riia 193</td>\r\n            <td class=\"store-stock\">52</td>\r\n        </tr>\r\n            <tr class=\"store-row\">\r\n            <td class=\"store-name\">Viljandi, Leola 53</td>\r\n            <td class=\"store-stock\">157</td>\r\n        </tr>\r\n            <tr class=\"store-row\">\r\n            <td class=\"store-name\">Võru, Lepa 2</td>\r\n            <td class=\"store-stock\">52</td>\r\n        </tr>\r\n        </tbody>\r\n",
  "error": false
}
```
To get stock for every location, you have to loop over each row, then get the store-name and store-stock. Use JSoup.

No stock response example:
```json
{
  "html":"\r\n    <span>Ladudest otsas<\/span>\r\n",
  "error":false
}
```