URL:
`https://eucs32v2.ksearchnet.com/cs/v2/search`

Method: POST

Payload example:
```
{"context":{"apiKeys":["klevu-168180264665813326"]},"recordQueries":[{"id":"productList","typeOfRequest":"SEARCH","settings":{"query":{"term":"kipsplaat"},"typeOfRecords":["KLEVU_PRODUCT"],"limit":24,"priceFieldSuffix":"EUR-Default","fallbackQueryId":"productListFallback"},"filters":{"filtersToReturn":{"enabled":true,"rangeFilterSettings":[{"key":"klevu_price","minMax":"true"}]}}},{"id":"productListFallback","typeOfRequest":"SEARCH","isFallbackQuery":"true","settings":{"query":{"term":"*"},"typeOfRecords":["KLEVU_PRODUCT"],"limit":24,"searchPrefs":["excludeDescription"],"sort":"RELEVANCE","priceFieldSuffix":"EUR-Default"}},{"id":"noResultsFoundPopularProductList","typeOfRequest":"SEARCH","settings":{"query":{"term":"*"},"typeOfRecords":["KLEVU_PRODUCT"],"limit":24,"searchPrefs":["ignoreManualBoosting"],"priceFieldSuffix":"EUR-Default"}}]}
```

Response example:
```
{
    "meta": {
        "qTime": 86,
        "responseCode": 200
    },
    "queryResults": [
        {
            "id": "productList",
            "meta": {
                "qTime": 63,
                "noOfResults": 24,
                "totalResultsFound": 28,
                "typeOfSearch": "AND",
                "offset": 0,
                "debuggingInformation": {},
                "notificationCode": 1,
                "searchedTerm": "kipsplaat",
                "apiKey": "klevu-168180264665813326",
                "isPersonalised": false
            },
            "records": [
                {
                    "additionalDataToReturn": "{\"priceUnit\":\"leht\"}",
                    "discount": "5.91",
                    "hideGroupPrices": "",
                    "itemGroupId": "p13042",
                    "freeShipping": "",
                    "storeBaseCurrency": "EUR",
                    "price": "14.90",
                    "toPrice": "",
                    "imageUrl": "https://www.ehituseabc.ee/images/thumbs/012/0126004_kipsplaat-knauf-gkb13-2600-x-1200_415.jpeg",
                    "currency": "EUR",
                    "inStock": "yes",
                    "id": "p13042",
                    "imageHover": "",
                    "sku": "A001879",
                    "brand": "Knauf",
                    "basePrice": "8.99",
                    "startPrice": "",
                    "image": "https://www.ehituseabc.ee/images/thumbs/012/0126004_kipsplaat-knauf-gkb13-2600-x-1200_415.jpeg",
                    "deliveryInfo": "",
                    "hideAddToCart": "",
                    "salePrice": "8.99",
                    "swatchesInfo": "",
                    "weight": "",
                    "klevu_category": "KLEVU_PRODUCT;;Ehitusmaterjalid;Kergkonstruktsioon, ehitusplaadid;Standard kipsplaat;;REMONTIKA;Üldehitus;;Default;Registered;Business;BusinessD748ED59EC28C60945BB58C132BE22D631F1336A;Business15ACC470120C1B8A0035F925DAEBDC0873FE87A0;BusinessF8B06C077BF667EC9DA214AE90573375871D2CF6;BusinessC745564A13BF8A382E3C8CBCEC85683181AEC379;Business75DEC543F63E608CF4AA00D54C5D54D36B1AC2F5;Business5CAD64E8A35648161193E423838D8A10B998A2CB;BusinessE379794AB67F157517806733993317AD0B819F27;BusinessBEAFD626E55ACEBB77B6C8F00016F578B2C6DC42;Business42073D1C96DABE54CD94753E05E988F99CF8759A;Business96B27E6ADB899B1B93865EFFA7E1398685E4E2E4;Business8355A32D54B3F68E88F0A4CF731205E64ABB5BAD;Business5166E07A2BC400C0DE63857DC6AB7BD6673EE9CE;Business95B745DE79CA8156C890DEF82B0CA40D60CCFAF5;  @ku@kuCategory@ku@",
                    "totalVariants": 0,
                    "groupPrices": "",
                    "isCustomOptionsAvailable": "",
                    "url": "https://www.ehituseabc.ee/ee/kipsplaat-knauf-gkb13-2600x1200",
                    "tags": "",
                    "additionaDataToReturn": "",
                    "name": "KIPSPLAAT KNAUF GKB13 2600X1200",
                    "shortDesc": "",
                    "category": "Standard kipsplaat;;Üldehitus",
                    "typeOfRecord": "KLEVU_PRODUCT"
                },
            ],
            "filters": []
        }
    ]
}
```