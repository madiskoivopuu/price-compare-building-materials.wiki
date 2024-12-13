# Bauhof.ee API Documentation

### Base URL
https://www.bauhof.ee/api/klevu/search

### Header

No header required

### Request Body Parameters

```json
{
    "context": {
        "apiKeys": ["---protected---"]
    },
    "recordQueries": [
        {
            "id": "search",
            "typeOfRequest": "SEARCH",
            "settings": {
                "query": {
                    "term": "<search_term>"
                },
                "id": "search",
                "limit": 100,
                "typeOfRecords": ["KLEVU_PRODUCT"],
                "offset": 0,
                "sort": "RELEVANCE"
            }
        }
    ]
}
```
### Response structure
```json
{
    "meta": {
        "qTime": "<query_time>",
        "responseCode": "<status_code>"
    },
    "queryResults": [
        {
            "id": "search",
            "meta": {
                "noOfResults": "<results_returned>",
                "totalResultsFound": "<total_results>",
                "searchedTerm": "<searched_term>",
                "offset": "<offset>"
            },
            "records": [
                {
                    "id": "<string>",
                    "sku": "<string>",
                    "name": "<string>",
                    "shortDesc": "<string>",
                    "price": "<string>",
                    "basePrice": "<string>",
                    "currency": "<string>",
                    "price_tiers_*": {
                        "discount-discount_off": "<string>",
                        "discount-amount_off": "<string>",
                        "cust_group": "<string>",
                        "price_group_type": "<string>",
                        "finale_price-value": "<string>"
                    },
                    "salePrice": "<string>",
                    "startPrice": "<string>",
                    "discount": "<string>",
                    "freeShipping": "<string>",
                    "inStock": "<string>",
                    "deliveryInformation_*": {
                        "name": "<string>",
                        "from": "<string>",
                        "flagFrom": "<string>"
                    },
                    "imageUrl": "<string>",
                    "imageHover": "<string>",
                    "url": "<string>",
                    "url_key": "<string>",
                    "category": "<string>",
                    "categorySlug": "<string>",
                    "klevu_category": "<string>",
                    "unit_id": "<string>",
                    "weight": "<string>",
                    "max_sale_qty": "<string>",
                    "min_sale_qty": "<string>",
                    "qty_increments": "<string>",
                    "storeBaseCurrency": "<string>",
                    "swatchesInfo": "<string>",
                    "totalVariants": "<integer>",
                    "typeOfRecord": "<string>"
                }
            ],
            "filters": []
        }
    ]
}


```

