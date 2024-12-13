# K-rauta
## Search API
The search API is actually used for multiple purposes on k-rauta.ee. The API response gives you search suggestions, category suggestions, category specific fields (maybe we could use this later on) and finally, the product results.

The request has some fields that are the same throughout every use of the API, but some of them change. Some of them seem hard-coded. Only the most important fields have been listed here, that are required for the web scraper to work.

The response can have a lot of different fields. Again, only the most important fields are covered in the documentation, however, if extra attributes are needed for the web scraper, they will be added here.

### SEARCH REQUEST
Method: GET

URL: `https://sd.searchnode.net/v1/query/docs`

Parameters sent: via query string `https://sd.searchnode.net/v1/query/docs?a=...&b=...`, values are url encoded

Parameter documentation (custom values are denoted between parentheses)
| Parameter name | Example value | Comments & notes |
| - | - | - |
| query_key | NSykN7XLeh4CPAauPZ4TAvVuFUjPt7QY | A predetermined alphanumeric 32 character long string. <br><br> **HuQ9pJL4qJyhK89J8UMM0fDcNbaBTJxG** is to get category recommendations for query_search. <br> **8JqhLkK7jU7JJLduQLKbvqWkZS7kImGC** is for getting products that match the query_string (closely enough) |
| search_query | kipsplaat | Search query as string. |
| filters.attr_(*).exclude.(NR) | Dr. Rimpler | Filters for removing excluding any amount of values for an attribute. <br> (*) is a base64 encoded attribute name <br> (NR) is the iterator if we want to filter the same attribute and give multiple values <br> **Important: Hardcoded values are used in k-rauta.ee!** |
| filters.id.exclude.(NR) | product-ru-1366323 | Excludes products pased on their ID. <br> (NR) is the iterator for this filter if we want to exclude multiple products <br> **Important: hardcoded values are used in k-rauta.ee!** |
| facet_filters.categories(NR) | Ehitus ja remont//Kipsplaadid ja paigaldussüsteemid//Kipsplaadid | The category under which the product should be searched for <br> (NR) should be set to the number of the category depth (basically its something like `len(string.split("//"))+1`

Since some attributes are always hardcoded, we will need to use them in our API. Otherwise, the search API might include results that a k-rauta.ee user won't see, but ematerjal.ee user will see. We do not want that.
<details>
  <summary>Hardcoded attributes</summary>
filters.attr_S2F1YmFtw6Ryaw==.exclude.0: Dr. Rimpler

filters.attr_S2F1YmFtw6Ryaw==.exclude.1: Isabelle Lancray

filters.attr_WsSrbW9scw==.exclude.0: Dr. Rimpler

filters.attr_WsSrbW9scw==.exclude.1: Isabelle Lancray

filters.attr_UHJla8SXcyB0aXBhcw==.exclude.0: Dr. Rimpler

filters.attr_UHJla8SXcyB0aXBhcw==.exclude.1: Isabelle Lancray

filters.attr_UHJla8SXcyDFvmVua2xhcw==.exclude.0: Dr. Rimpler

filters.attr_UHJla8SXcyDFvmVua2xhcw==.exclude.1: Isabelle Lancray

filters.id.exclude.0: product-lt-559723

filters.id.exclude.1: product-et-252488

filters.id.exclude.2: product-et-555840

filters.id.exclude.3: product-et-602002

filters.id.exclude.4: product-et-521204

filters.id.exclude.5: product-et-521213

filters.id.exclude.6: product-et-522031

filters.id.exclude.7: product-et-617661

filters.id.exclude.8: product-et-617670

filters.id.exclude.9: product-lt-53157

filters.id.exclude.10: product-lt-275391

filters.id.exclude.11: product-lt-319036

filters.id.exclude.12: product-lt-345168

filters.id.exclude.13: product-lt-261240

filters.id.exclude.14: product-lt-261430

filters.id.exclude.15: product-lt-261441

filters.id.exclude.16: product-lt-360177

filters.id.exclude.17: product-lt-360188

filters.id.exclude.18: product-lv-53943

filters.id.exclude.19: product-lv-270905

filters.id.exclude.20: product-lv-311074

filters.id.exclude.21: product-lv-359739

filters.id.exclude.22: product-lv-270892

filters.id.exclude.23: product-lv-270907

filters.id.exclude.24: product-lv-271457

filters.id.exclude.25: product-lv-373165

filters.id.exclude.26: product-lv-373599

filters.id.exclude.27: product-lt-1366323

filters.id.exclude.28: product-lt-1101413

filters.id.exclude.29: product-ru-1366323

filters.id.exclude.30: product-ru-1101413

filters.id.exclude.31: product-lv-1363431

filters.id.exclude.32: product-lv-1118030

filters.id.exclude.33: product-ru-1363431

filters.id.exclude.34: product-ru-1118030

filters.id.exclude.35: product-et-1352195

filters.id.exclude.36: product-et-1099064

filters.id.exclude.37: product-ru-1352195

filters.id.exclude.38: product-ru-1099064
</details>

### SEARCH RESPONSE
#### 200 OK
Response type: application/json
<details>
  <summary>Response example (collapsible since it is long)</summary>

```json
{
    "count_exact": true,
    "doc_count": 123,
    "docs": [
        {
            "id": "product-et-453005",
            "addToCartId": "452996",
            "title": "Kipsplaat Knauf GKB, 1300 mm x 900 mm x 12.5 mm",
            "categories1": [
                "Ehitus ja remont"
            ],
            "categories2": [
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid"
            ],
            "categories3": [
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid"
            ],
            "categories4": [
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid",
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid//Tavalised kipsplaadid"
            ],
            "categories5": [
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid",
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid//Tavalised kipsplaadid"
            ],
            "productCode": "000000000501737311",
            "url": "/p/kipsplaat-knauf-gkb-1300-mm-x-900-mm-x-12-5-mm/9pjh",
            "image": "https://ksd-images.lt/display/aikido/store/6247a17a2a18619f9cb52bfcdc73acb0.jpg",
            "inStock": true,
            "articleNumber": "Y00000150886",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "tk",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "tk",
            "measurementValueLabel_current_0": "tk",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "tk",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 7.75,
            "measurementValue_current_2": 7.75,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 7.75,
            "measurementValue_original_2": 7.75,
            "tags": [
                "price-green",
                "in-shops"
            ],
            "priorityAttr_UGlra3Vz": [
                "130 cm"
            ],
            "priorityAttr_TGFpdXM=": [
                "90 cm"
            ],
            "priorityAttr_UGFrc3Vz": [
                "1.25 cm"
            ],
            "priorityAttr_UGxhYWRpIG90c3RhcnZl": [
                "Seina, vaheseina ja lae paigaldamiseks"
            ],
            "priorityAttr_Tmlpc2t1c2tpbmRsdXM=": [
                "Ei"
            ],
            "minPriceActive": false,
            "price_1": 7.75,
            "price_2": 7.75,
            "priceMinValue_1": 7.75,
            "priceMinValue_2": 7.75,
            "priceOld_1": 0.0,
            "priceOld_2": 0.0,
            "priceDefault": 7.75,
            "priceLoyalty": 7.75,
            "discount_1": 0.0,
            "discount_2": 0.0,
            "minimumOrderQuantity": 3,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-1349994",
            "addToCartId": "1357910",
            "title": "Kipsplaat Norgips, 260 cm x 120 cm x 1.3 cm",
            "categories1": [
                "Ehitus ja remont"
            ],
            "categories2": [
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid"
            ],
            "categories3": [
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid"
            ],
            "categories4": [
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid",
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid//Tulekindlad kipsplaadid"
            ],
            "categories5": [
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid",
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid//Tulekindlad kipsplaadid"
            ],
            "productCode": "000000000501737216",
            "url": "/p/kipsplaat-norgips-260-cm-x-120-cm-x-1-3-cm/sxnu",
            "image": "https://ksd-images.lt/display/aikido/cache/3ce13554f769dad0bca6f8a8cdd7dbe2.jpeg",
            "inStock": true,
            "articleNumber": "Y00000046099",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "m\u00b2",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "m\u00b2",
            "measurementValueLabel_current_0": "m\u00b2",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "m\u00b2",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 3.12,
            "measurementValue_current_1": 14.0,
            "measurementValue_current_2": 4.49,
            "measurementValue_original_0": 3.12,
            "measurementValue_original_1": 14.0,
            "measurementValue_original_2": 4.49,
            "tags": [
                "price-green",
                "in-shops"
            ],
            "priorityAttr_UGlra3Vz": [
                "260 cm"
            ],
            "priorityAttr_TGFpdXM=": [
                "120 cm"
            ],
            "priorityAttr_UGFrc3Vz": [
                "1.3 cm"
            ],
            "priorityAttr_UGxhYWRpIG90c3RhcnZl": [
                "Interj\u00f6\u00f6ri viimistlusele"
            ],
            "priorityAttr_Tmlpc2t1c2tpbmRsdXM=": [
                "Ei"
            ],
            "minPriceActive": false,
            "price_1": 14.0,
            "price_2": 14.0,
            "priceMinValue_1": 14.0,
            "priceMinValue_2": 14.0,
            "priceOld_1": 0.0,
            "priceOld_2": 0.0,
            "priceDefault": 14.0,
            "priceLoyalty": 14.0,
            "discount_1": 0.0,
            "discount_2": 0.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-453006",
            "addToCartId": "452997",
            "title": "Kipsplaat Knauf GKBI, 1300 mm x 900 mm x 12.5 mm",
            "categories1": [
                "Ehitus ja remont"
            ],
            "categories2": [
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid"
            ],
            "categories3": [
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid"
            ],
            "categories4": [
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid",
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid//Tavalised kipsplaadid"
            ],
            "categories5": [
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid",
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid//Tavalised kipsplaadid"
            ],
            "productCode": "000000000501737310",
            "url": "/p/kipsplaat-knauf-gkbi-1300-mm-x-900-mm-x-12-5-mm/9pji",
            "image": "https://ksd-images.lt/display/aikido/store/502e92815925f89197f0bcfdd75fb95e.jpg",
            "inStock": true,
            "articleNumber": "Y00000150887",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "tk",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "tk",
            "measurementValueLabel_current_0": "tk",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "tk",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 7.95,
            "measurementValue_current_2": 7.95,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 7.95,
            "measurementValue_original_2": 7.95,
            "tags": [
                "price-green",
                "in-shops"
            ],
            "priorityAttr_UGlra3Vz": [
                "130 cm"
            ],
            "priorityAttr_TGFpdXM=": [
                "90 cm"
            ],
            "priorityAttr_UGFrc3Vz": [
                "1.25 cm"
            ],
            "priorityAttr_UGxhYWRpIG90c3RhcnZl": [
                "Seina, vaheseina ja lae paigaldamiseks"
            ],
            "priorityAttr_Tmlpc2t1c2tpbmRsdXM=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 7.95,
            "price_2": 7.95,
            "priceMinValue_1": 7.95,
            "priceMinValue_2": 7.95,
            "priceOld_1": 0.0,
            "priceOld_2": 0.0,
            "priceDefault": 7.95,
            "priceLoyalty": 7.95,
            "discount_1": 0.0,
            "discount_2": 0.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-92175",
            "addToCartId": "687061",
            "title": "Kipsplaat, 330 cm x 120 cm x 1.25 cm",
            "categories1": [
                "Ehitus ja remont"
            ],
            "categories2": [
                "Ehitus ja remont//Kipsplaadid ja profiilid",
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid"
            ],
            "categories3": [
                "Ehitus ja remont//Kipsplaadid ja profiilid//Kipsplaadid",
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid"
            ],
            "categories4": [
                "Ehitus ja remont//Kipsplaadid ja profiilid//Kipsplaadid",
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid",
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid//Tavalised kipsplaadid"
            ],
            "categories5": [
                "Ehitus ja remont//Kipsplaadid ja profiilid//Kipsplaadid",
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid",
                "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid//Tavalised kipsplaadid"
            ],
            "productCode": "000000000501737239",
            "url": "/p/kipsplaat-330-cm-x-120-cm-x-1-25-cm/1z4f",
            "image": "https://ksd-images.lt/display/aikido/store/0cde509bc0fab10a385f0e217632426a.jpg",
            "inStock": true,
            "articleNumber": "Y00000066455",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "m\u00b2",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "m\u00b2",
            "measurementValueLabel_current_0": "m\u00b2",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "m\u00b2",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 3.96,
            "measurementValue_current_1": 11.84,
            "measurementValue_current_2": 2.99,
            "measurementValue_original_0": 3.96,
            "measurementValue_original_1": 11.84,
            "measurementValue_original_2": 2.99,
            "tags": [
                "in-shops"
            ],
            "priorityAttr_UGlra3Vz": [
                "330 cm"
            ],
            "priorityAttr_TGFpdXM=": [
                "120 cm"
            ],
            "priorityAttr_UGFrc3Vz": [
                "1.25 cm"
            ],
            "priorityAttr_UGxhYWRpIG90c3RhcnZl": [
                "Seina, vaheseina ja lae paigaldamiseks"
            ],
            "priorityAttr_Tmlpc2t1c2tpbmRsdXM=": [
                "Ei"
            ],
            "minPriceActive": false,
            "price_1": 11.84,
            "price_2": 11.84,
            "priceMinValue_1": 11.84,
            "priceMinValue_2": 11.84,
            "priceOld_1": 0.0,
            "priceOld_2": 0.0,
            "priceDefault": 11.84,
            "priceLoyalty": 11.84,
            "discount_1": 0.0,
            "discount_2": 0.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-1096983",
            "addToCartId": "1104520",
            "title": "V\u00e4lisnurgaliist 21X21X2750, MDF valge, 2750mm x 21mm",
            "categories1": [
                "Viimistlusmaterjalid"
            ],
            "categories2": [
                "Viimistlusmaterjalid//Liistud, \u00fchendusl\u00fclid, nurgaliistud"
            ],
            "categories3": [
                "Viimistlusmaterjalid//Liistud, \u00fchendusl\u00fclid, nurgaliistud//Nurgaliistud"
            ],
            "categories4": [
                "Viimistlusmaterjalid//Liistud, \u00fchendusl\u00fclid, nurgaliistud//Nurgaliistud//Laminaatnurgaliistud"
            ],
            "categories5": [
                "Viimistlusmaterjalid//Liistud, \u00fchendusl\u00fclid, nurgaliistud//Nurgaliistud//Laminaatnurgaliistud"
            ],
            "productCode": "000000000502503677",
            "url": "/p/valisnurgaliist-21x21x2750-mdf-valge-2750mm-x-21mm/nifr",
            "image": "https://ksd-images.lt/display/aikido/cache/057abf74a14cf277c35635731e034489.jpeg",
            "inStock": true,
            "articleNumber": "Y00001263254",
            "measurementUnit": "tk",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 0.0,
            "measurementValue_current_1": 0.0,
            "measurementValue_current_2": 0.0,
            "measurementValue_original_0": 0.0,
            "measurementValue_original_1": 0.0,
            "measurementValue_original_2": 0.0,
            "tags": [
                "in-shops"
            ],
            "priorityAttr_UGlra3Vz": [
                "2.75 m"
            ],
            "priorityAttr_TGFpdXM=": [
                "21 mm"
            ],
            "priorityAttr_VsOkcnY=": [
                "Valge"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Puit"
            ],
            "minPriceActive": false,
            "price_1": 5.55,
            "price_2": 5.55,
            "priceMinValue_1": 5.55,
            "priceMinValue_2": 5.55,
            "priceOld_1": 0.0,
            "priceOld_2": 0.0,
            "priceDefault": 5.55,
            "priceLoyalty": 5.55,
            "discount_1": 0.0,
            "discount_2": 0.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-1375320",
            "addToCartId": "1383244",
            "title": "WC raam krohvialune If\u00f6 Duofix, 12 cm x 50 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000101014693",
            "url": "/p/wc-raam-krohvialune-ifo-duofix-12-cm-x-50-cm/th7c",
            "image": "https://ksd-images.lt/display/aikido/cache/40011fd100030dcad8daf37d2107d040.jpeg",
            "inStock": true,
            "articleNumber": "Y00001587702",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "tk",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "tk",
            "measurementValueLabel_current_0": "tk",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "tk",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 413.79,
            "measurementValue_current_2": 413.79,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 413.79,
            "measurementValue_original_2": 413.79,
            "tags": [
                "in-warehouse",
                "product-discount-coupon"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Metall"
            ],
            "priorityAttr_TGFpdXM=": [
                "50 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "112 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 413.79,
            "price_2": 413.79,
            "priceMinValue_1": 413.79,
            "priceMinValue_2": 413.79,
            "priceOld_1": 0.0,
            "priceOld_2": 0.0,
            "priceDefault": 413.79,
            "priceLoyalty": 413.79,
            "priceCoupon_default": "[\"30.0\",\"percentage\"]",
            "priceCoupon_loyalty": "[\"30.0\",\"percentage\"]",
            "discount_1": 0.0,
            "discount_2": 0.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ]
        },
        {
            "id": "product-et-1488650",
            "addToCartId": "1496686",
            "title": "Seinapealse WC-poti komplekt Ideal Standard, 66.5 cm x 50 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000101136949",
            "url": "/p/seinapealse-wc-poti-komplekt-ideal-standard-66-5-cm-x-50-cm/vwne",
            "image": "https://ksd-images.lt/display/aikido/cache/481cefb4fe555e3808daaa7a1603de50.jpeg",
            "inStock": true,
            "articleNumber": "Y00001735908",
            "measurementUnit": "Pakk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "pakk",
            "measurementLabel_current_1": "pakk",
            "measurementLabel_current_2": "komplekt",
            "measurementLabel_original_0": "pakk",
            "measurementLabel_original_1": "pakk",
            "measurementLabel_original_2": "komplekt",
            "measurementValueLabel_current_0": "komplekt",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "komplekt",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 345.0,
            "measurementValue_current_2": 345.0,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 429.0,
            "measurementValue_original_2": 429.0,
            "tags": [
                "in-warehouse",
                "discount"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Keraamiline"
            ],
            "priorityAttr_TGFpdXM=": [
                "50 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "115 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 429.0,
            "price_2": 345.0,
            "priceMinValue_1": 429.0,
            "priceMinValue_2": 345.0,
            "priceOld_1": 0.0,
            "priceOld_2": 429.0,
            "priceDefault": 429.0,
            "priceLoyalty": 345.0,
            "discountLoyalty": 84.0,
            "discountPercentLoyalty": 20,
            "discount_1": 0.0,
            "discount_2": 20.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ]
        },
        {
            "id": "product-et-673024",
            "addToCartId": "677142",
            "title": "Wc poti komplekt Jika H821384, 53 cm x 36 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000040073309",
            "url": "/p/wc-poti-komplekt-jika-h821384-53-cm-x-36-cm/efb4",
            "image": "https://ksd-images.lt/display/aikido/store/88e106bf22ec79c1e0dc9ad77479bac8.jpg",
            "inStock": true,
            "articleNumber": "Y00000750459",
            "measurementUnit": "Pakk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "pakk",
            "measurementLabel_current_1": "pakk",
            "measurementLabel_current_2": "komplekt",
            "measurementLabel_original_0": "pakk",
            "measurementLabel_original_1": "pakk",
            "measurementLabel_original_2": "komplekt",
            "measurementValueLabel_current_0": "komplekt",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "komplekt",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 263.25,
            "measurementValue_current_2": 263.25,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 405.0,
            "measurementValue_original_2": 405.0,
            "tags": [
                "in-warehouse",
                "discount"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Keraamiline"
            ],
            "priorityAttr_TGFpdXM=": [
                "36 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "36.8 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "M\u00fc\u00fcritis",
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 405.0,
            "price_2": 263.25,
            "priceMinValue_1": 405.0,
            "priceMinValue_2": 263.25,
            "priceOld_1": 0.0,
            "priceOld_2": 405.0,
            "priceDefault": 405.0,
            "priceLoyalty": 263.25,
            "discountLoyalty": 141.75,
            "discountPercentLoyalty": 35,
            "discount_1": 0.0,
            "discount_2": 35.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COLLECT_IN_STORE",
                "COURIER"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-712463",
            "addToCartId": "719214",
            "title": "WC raam Jika H8966, 20 cm x 55 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000040084237",
            "url": "/p/wc-raam-jika-h8966-20-cm-x-55-cm/f9qn",
            "image": "https://ksd-images.lt/display/aikido/store/3c73f520b1b87a8965a2f994b1e6b592.jpg",
            "inStock": true,
            "articleNumber": "Y00000792145",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "tk",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "tk",
            "measurementValueLabel_current_0": "tk",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "tk",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 172.0,
            "measurementValue_current_2": 172.0,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 172.0,
            "measurementValue_original_2": 172.0,
            "tags": [
                "in-warehouse",
                "product-discount-coupon"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Metall"
            ],
            "priorityAttr_TGFpdXM=": [
                "55 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "113 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "M\u00fc\u00fcritis",
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 172.0,
            "price_2": 172.0,
            "priceMinValue_1": 172.0,
            "priceMinValue_2": 133.68,
            "priceOld_1": 0.0,
            "priceOld_2": 0.0,
            "priceDefault": 172.0,
            "priceLoyalty": 172.0,
            "priceCoupon_default": "[\"30.0\",\"percentage\"]",
            "priceCoupon_loyalty": "[\"30.0\",\"percentage\"]",
            "discount_1": 0.0,
            "discount_2": 0.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COLLECT_IN_STORE",
                "COURIER"
            ]
        },
        {
            "id": "product-et-733653",
            "addToCartId": "741184",
            "title": "Bidee moodul Tece 9330005, 24 cm x 50 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000051088373",
            "url": "/p/bidee-moodul-tece-9330005-24-cm-x-50-cm/fq39",
            "image": "https://ksd-images.lt/display/aikido/store/ce644796a6ba352227112fe40dd3bcc4.jpg",
            "inStock": true,
            "articleNumber": "Y00000811195",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "tk",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "tk",
            "measurementValueLabel_current_0": "tk",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "tk",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 199.0,
            "measurementValue_current_2": 199.0,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 199.0,
            "measurementValue_original_2": 199.0,
            "tags": [
                "in-warehouse",
                "product-discount-coupon"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Metall"
            ],
            "priorityAttr_TGFpdXM=": [
                "50 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "82 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "M\u00fc\u00fcritis",
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Ei"
            ],
            "minPriceActive": false,
            "price_1": 199.0,
            "price_2": 199.0,
            "priceMinValue_1": 199.0,
            "priceMinValue_2": 139.3,
            "priceOld_1": 0.0,
            "priceOld_2": 0.0,
            "priceDefault": 199.0,
            "priceLoyalty": 199.0,
            "priceCoupon_default": "[\"30.0\",\"percentage\"]",
            "priceCoupon_loyalty": "[\"30.0\",\"percentage\"]",
            "discount_1": 0.0,
            "discount_2": 0.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ]
        },
        {
            "id": "product-et-781037",
            "addToCartId": "788831",
            "title": "Wc moodul Tece 9300380, 16 cm x 50 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000040144148",
            "url": "/p/wc-moodul-tece-9300380-16-cm-x-50-cm/gqnh",
            "image": "https://ksd-images.lt/display/aikido/store/fb5765eb181682b6e31977ca3b0aadec.jpg",
            "inStock": true,
            "articleNumber": "Y00000861979",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "tk",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "tk",
            "measurementValueLabel_current_0": "tk",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "tk",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 271.99,
            "measurementValue_current_2": 271.99,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 271.99,
            "measurementValue_original_2": 271.99,
            "tags": [
                "in-warehouse"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Plastik",
                "Metall"
            ],
            "priorityAttr_TGFpdXM=": [
                "50 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "82 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "M\u00fc\u00fcritis",
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 271.99,
            "price_2": 271.99,
            "priceMinValue_1": 271.99,
            "priceMinValue_2": 271.99,
            "priceOld_1": 0.0,
            "priceOld_2": 0.0,
            "priceDefault": 271.99,
            "priceLoyalty": 271.99,
            "discount_1": 0.0,
            "discount_2": 0.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-894676",
            "addToCartId": "902504",
            "title": "WC raam krohvialune Tece Octa II, 8 cm x 50 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000040192526",
            "url": "/p/wc-raam-krohvialune-tece-octa-ii-8-cm-x-50-cm/j6c4",
            "image": "https://ksd-images.lt/display/aikido/cache/753855adea2893fef1b524d9746ce19e.jpeg",
            "inStock": true,
            "articleNumber": "Y00000982234",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "tk",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "tk",
            "measurementValueLabel_current_0": "tk",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "tk",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 359.0,
            "measurementValue_current_2": 359.0,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 359.0,
            "measurementValue_original_2": 359.0,
            "tags": [
                "in-warehouse",
                "product-discount-coupon"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Plastik"
            ],
            "priorityAttr_TGFpdXM=": [
                "50 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "113 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "Kipsplaat",
                "M\u00fc\u00fcritis"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 359.0,
            "price_2": 359.0,
            "priceMinValue_1": 359.0,
            "priceMinValue_2": 359.0,
            "priceOld_1": 0.0,
            "priceOld_2": 0.0,
            "priceDefault": 359.0,
            "priceLoyalty": 359.0,
            "priceCoupon_default": "[\"30.0\",\"percentage\"]",
            "priceCoupon_loyalty": "[\"30.0\",\"percentage\"]",
            "discount_1": 0.0,
            "discount_2": 0.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ]
        },
        {
            "id": "product-et-987339",
            "addToCartId": "995173",
            "title": "Bidee raam Ravak For Bidet II X01704, 11.5 - 19.5 cm x 51 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad",
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//Bideed ja tarvikud"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid",
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//Bideed ja tarvikud//Seinapealsed bideed"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid",
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//Bideed ja tarvikud//Seinapealsed bideed"
            ],
            "productCode": "1154508",
            "url": "/p/bidee-raam-ravak-for-bidet-ii-x01704-11-5-19-5-cm-x-51-cm/l5u3",
            "image": "https://ksd-images.lt/display/aikido/cache/c555e4a7577e9e675b61cb8517463442.jpeg",
            "inStock": true,
            "articleNumber": "Y00001080888",
            "measurementUnit": "tk",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 0.0,
            "measurementValue_current_1": 0.0,
            "measurementValue_current_2": 0.0,
            "measurementValue_original_0": 0.0,
            "measurementValue_original_1": 0.0,
            "measurementValue_original_2": 0.0,
            "tags": [
                "online-only",
                "in-warehouse",
                "discount"
            ],
            "priorityAttr_TGFpdXM=": [
                "51 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "112 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Ei"
            ],
            "minPriceActive": false,
            "price_1": 191.9,
            "price_2": 121.9,
            "priceMinValue_1": 191.9,
            "priceMinValue_2": 121.9,
            "priceOld_1": 0.0,
            "priceOld_2": 191.9,
            "priceDefault": 191.9,
            "priceLoyalty": 121.9,
            "discountLoyalty": 70.0,
            "discountPercentLoyalty": 36,
            "discount_1": 0.0,
            "discount_2": 36.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-573249",
            "addToCartId": "574323",
            "title": "Ehituskips Knauf baugips 5kg",
            "categories1": [
                "Ehitus ja remont"
            ],
            "categories2": [
                "Ehitus ja remont//Puistematerjal"
            ],
            "categories3": [
                "Ehitus ja remont//Puistematerjal//Kips"
            ],
            "categories4": [
                "Ehitus ja remont//Puistematerjal//Kips"
            ],
            "categories5": [
                "Ehitus ja remont//Puistematerjal//Kips"
            ],
            "productCode": "000000000500583831",
            "url": "/p/ehituskips-knauf-baugips-5kg/cabl",
            "image": "https://ksd-images.lt/display/aikido/store/d42edb58622bc78a24f0bf8614ec5c7a.jpg",
            "inStock": true,
            "articleNumber": "Y00000018535",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "kg",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "kg",
            "measurementValueLabel_current_0": "kg",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "kg",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 5.0,
            "measurementValue_current_1": 3.79,
            "measurementValue_current_2": 0.76,
            "measurementValue_original_0": 5.0,
            "measurementValue_original_1": 3.79,
            "measurementValue_original_2": 0.76,
            "tags": [
                "price-green",
                "in-shops"
            ],
            "priorityAttr_VG9vdGUga2FhbCBrb29zIHBha2VuZGlnYQ==": [
                "0.005 kg"
            ],
            "priorityAttr_U29iaWIga2FzdXRhbWlzZWtzIHbDpGxqYXM=": [
                "Ei"
            ],
            "minPriceActive": false,
            "price_1": 3.79,
            "price_2": 3.79,
            "priceMinValue_1": 3.79,
            "priceMinValue_2": 3.79,
            "priceOld_1": 0.0,
            "priceOld_2": 0.0,
            "priceDefault": 3.79,
            "priceLoyalty": 3.79,
            "discount_1": 0.0,
            "discount_2": 0.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-964881",
            "addToCartId": "972672",
            "title": "Wc poti komplekt Laufen Pro Rimless, 0.05 cm x 0.067 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000000000502346598",
            "url": "/p/wc-poti-komplekt-laufen-pro-rimless-0-05-cm-x-0-067-cm/koi9",
            "image": "https://ksd-images.lt/display/aikido/store/ab557ae3ca9ed17137cf3a23e8248a43.jpg",
            "inStock": true,
            "articleNumber": "Y00001056643",
            "measurementUnit": "Pakk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "pakk",
            "measurementLabel_current_1": "pakk",
            "measurementLabel_current_2": "komplekt",
            "measurementLabel_original_0": "pakk",
            "measurementLabel_original_1": "pakk",
            "measurementLabel_original_2": "komplekt",
            "measurementValueLabel_current_0": "komplekt",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "komplekt",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 386.1,
            "measurementValue_current_2": 386.1,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 594.0,
            "measurementValue_original_2": 594.0,
            "tags": [
                "top-product",
                "discount"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Keraamiline",
                "Plastik"
            ],
            "priorityAttr_TGFpdXM=": [
                "0.067 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "0.112 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "M\u00fc\u00fcritis",
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 594.0,
            "price_2": 386.1,
            "priceMinValue_1": 594.0,
            "priceMinValue_2": 386.1,
            "priceOld_1": 0.0,
            "priceOld_2": 594.0,
            "priceDefault": 594.0,
            "priceLoyalty": 386.1,
            "discountLoyalty": 207.9,
            "discountPercentLoyalty": 35,
            "discount_1": 0.0,
            "discount_2": 35.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-711185",
            "addToCartId": "717906",
            "title": "WC raam krohvialune Laufen H89466, 15 cm x 55 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000000000502237628",
            "url": "/p/wc-raam-krohvialune-laufen-h89466-15-cm-x-55-cm/f8r5",
            "image": "https://ksd-images.lt/display/aikido/store/01840d37118133958f5c634cfe744010.jpg",
            "inStock": true,
            "articleNumber": "Y00000792185",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "tk",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "tk",
            "measurementValueLabel_current_0": "tk",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "tk",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 224.0,
            "measurementValue_current_2": 224.0,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 224.0,
            "measurementValue_original_2": 224.0,
            "tags": [
                "in-shops",
                "product-discount-coupon"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Metall"
            ],
            "priorityAttr_TGFpdXM=": [
                "55 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "115 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "Kipsplaat",
                "M\u00fc\u00fcritis"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 224.0,
            "price_2": 224.0,
            "priceMinValue_1": 224.0,
            "priceMinValue_2": 224.0,
            "priceOld_1": 0.0,
            "priceOld_2": 0.0,
            "priceDefault": 224.0,
            "priceLoyalty": 224.0,
            "priceCoupon_default": "[\"30.0\",\"percentage\"]",
            "priceCoupon_loyalty": "[\"30.0\",\"percentage\"]",
            "discount_1": 0.0,
            "discount_2": 0.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ]
        },
        {
            "id": "product-et-1030039",
            "addToCartId": "1037658",
            "title": "Seinapealse WC-poti komplekt Cersanit B627, 12.5 - 25 cm x 51 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000101010881",
            "url": "/p/seinapealse-wc-poti-komplekt-cersanit-b627-12-5-25-cm-x-51-cm/m2s7",
            "image": "https://ksd-images.lt/display/aikido/cache/43f691f3fef39de88ce4053ea6616ead.jpeg",
            "inStock": true,
            "articleNumber": "Y00001184919",
            "measurementUnit": "Pakk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "pakk",
            "measurementLabel_current_1": "pakk",
            "measurementLabel_current_2": "komplekt",
            "measurementLabel_original_0": "pakk",
            "measurementLabel_original_1": "pakk",
            "measurementLabel_original_2": "komplekt",
            "measurementValueLabel_current_0": "komplekt",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "komplekt",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 349.0,
            "measurementValue_current_2": 349.0,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 561.0,
            "measurementValue_original_2": 561.0,
            "tags": [
                "in-shops",
                "discount"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Keraamiline",
                "Duroplast"
            ],
            "priorityAttr_TGFpdXM=": [
                "51 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "112 cm",
                "132 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "M\u00fc\u00fcritis",
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 561.0,
            "price_2": 349.0,
            "priceMinValue_1": 561.0,
            "priceMinValue_2": 349.0,
            "priceOld_1": 0.0,
            "priceOld_2": 561.0,
            "priceDefault": 561.0,
            "priceLoyalty": 349.0,
            "discountLoyalty": 212.0,
            "discountPercentLoyalty": 38,
            "discount_1": 0.0,
            "discount_2": 38.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-1050152",
            "addToCartId": "1057748",
            "title": "Seinapealse WC-poti komplekt krohvialune Cersanit B631, 12.5 - 25 cm x 51 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000000000502499148",
            "url": "/p/seinapealse-wc-poti-komplekt-krohvialune-cersanit-b631-12-5-25-cm-x-51-cm/miaw",
            "image": "https://ksd-images.lt/display/aikido/cache/1c98232b9466bb0cf13065984a10b1bf.jpeg",
            "inStock": true,
            "articleNumber": "Y00001186943",
            "measurementUnit": "Pakk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "pakk",
            "measurementLabel_current_1": "pakk",
            "measurementLabel_current_2": "komplekt",
            "measurementLabel_original_0": "pakk",
            "measurementLabel_original_1": "pakk",
            "measurementLabel_original_2": "komplekt",
            "measurementValueLabel_current_0": "komplekt",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "komplekt",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 339.0,
            "measurementValue_current_2": 339.0,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 595.0,
            "measurementValue_original_2": 595.0,
            "tags": [
                "in-shops",
                "discount"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Keraamiline"
            ],
            "priorityAttr_TGFpdXM=": [
                "51 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "112 cm",
                "132 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "M\u00fc\u00fcritis",
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 595.0,
            "price_2": 339.0,
            "priceMinValue_1": 595.0,
            "priceMinValue_2": 339.0,
            "priceOld_1": 0.0,
            "priceOld_2": 595.0,
            "priceDefault": 595.0,
            "priceLoyalty": 339.0,
            "discountLoyalty": 256.0,
            "discountPercentLoyalty": 43,
            "discount_1": 0.0,
            "discount_2": 43.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-1215592",
            "addToCartId": "1222594",
            "title": "WC raam Cersanit Integra, 9.6 cm x 48.3 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000000000502588265",
            "url": "/p/wc-raam-cersanit-integra-9-6-cm-x-48-3-cm/q1yg",
            "image": "https://ksd-images.lt/display/aikido/cache/91c1e876f65cbae70c796fd021f053f8.jpeg",
            "inStock": true,
            "articleNumber": "Y00001404054",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "tk",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "tk",
            "measurementValueLabel_current_0": "tk",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "tk",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 614.0,
            "measurementValue_current_2": 614.0,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 614.0,
            "measurementValue_original_2": 614.0,
            "tags": [
                "in-shops",
                "product-discount-coupon"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Teras",
                "Klaas"
            ],
            "priorityAttr_TGFpdXM=": [
                "48.3 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "100 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 614.0,
            "price_2": 614.0,
            "priceMinValue_1": 614.0,
            "priceMinValue_2": 614.0,
            "priceOld_1": 0.0,
            "priceOld_2": 0.0,
            "priceDefault": 614.0,
            "priceLoyalty": 614.0,
            "priceCoupon_default": "[\"30.0\",\"percentage\"]",
            "priceCoupon_loyalty": "[\"30.0\",\"percentage\"]",
            "discount_1": 0.0,
            "discount_2": 0.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ]
        },
        {
            "id": "product-et-1217948",
            "addToCartId": "1224954",
            "title": "WC raam Cersanit Integra, 9.6 cm x 48.3 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000000000502588266",
            "url": "/p/wc-raam-cersanit-integra-9-6-cm-x-48-3-cm/q3rw",
            "image": "https://ksd-images.lt/display/aikido/cache/d1ee6093e959e741a8ecf2f2c1b62df9.jpeg",
            "inStock": true,
            "articleNumber": "Y00001405428",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "tk",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "tk",
            "measurementValueLabel_current_0": "tk",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "tk",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 614.0,
            "measurementValue_current_2": 614.0,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 614.0,
            "measurementValue_original_2": 614.0,
            "tags": [
                "in-shops",
                "product-discount-coupon"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Teras",
                "Klaas"
            ],
            "priorityAttr_TGFpdXM=": [
                "48.3 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "100 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 614.0,
            "price_2": 614.0,
            "priceMinValue_1": 614.0,
            "priceMinValue_2": 614.0,
            "priceOld_1": 0.0,
            "priceOld_2": 0.0,
            "priceDefault": 614.0,
            "priceLoyalty": 614.0,
            "priceCoupon_default": "[\"30.0\",\"percentage\"]",
            "priceCoupon_loyalty": "[\"30.0\",\"percentage\"]",
            "discount_1": 0.0,
            "discount_2": 0.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ]
        },
        {
            "id": "product-et-1452352",
            "addToCartId": "1460301",
            "title": "WC raam Ideal Standard, 12 cm x 50 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000000000502528928",
            "url": "/p/wc-raam-ideal-standard-12-cm-x-50-cm/v4n4",
            "image": "https://ksd-images.lt/display/aikido/cache/a2130327f0b27a551c8456b57a972473.jpeg",
            "inStock": true,
            "articleNumber": "Y00001587447",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "tk",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "tk",
            "measurementValueLabel_current_0": "tk",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "tk",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 134.99,
            "measurementValue_current_2": 134.99,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 219.0,
            "measurementValue_original_2": 219.0,
            "tags": [
                "in-shops",
                "top-product",
                "discount"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Metall"
            ],
            "priorityAttr_TGFpdXM=": [
                "50 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "115 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 219.0,
            "price_2": 134.99,
            "priceMinValue_1": 219.0,
            "priceMinValue_2": 134.99,
            "priceOld_1": 0.0,
            "priceOld_2": 219.0,
            "priceDefault": 219.0,
            "priceLoyalty": 134.99,
            "discountLoyalty": 84.01,
            "discountPercentLoyalty": 38,
            "discount_1": 0.0,
            "discount_2": 38.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-1462694",
            "addToCartId": "1470666",
            "title": "Seinapealne WC-pott Ideal Standard I.Life, 40 cm x 36 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000000000502528506",
            "url": "/p/seinapealne-wc-pott-ideal-standard-i-life-40-cm-x-36-cm/vcme",
            "image": "https://ksd-images.lt/display/aikido/cache/2f7d6345290ecea9e8ec26d755089e71.jpeg",
            "inStock": true,
            "articleNumber": "Y00001693488",
            "measurementUnit": "Pakk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "pakk",
            "measurementLabel_current_1": "pakk",
            "measurementLabel_current_2": "komplekt",
            "measurementLabel_original_0": "pakk",
            "measurementLabel_original_1": "pakk",
            "measurementLabel_original_2": "komplekt",
            "measurementValueLabel_current_0": "komplekt",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "komplekt",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 252.85,
            "measurementValue_current_2": 252.85,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 389.0,
            "measurementValue_original_2": 389.0,
            "tags": [
                "in-shops",
                "discount"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Keraamiline"
            ],
            "priorityAttr_TGFpdXM=": [
                "36 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "54.5 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Ei"
            ],
            "minPriceActive": false,
            "price_1": 389.0,
            "price_2": 252.85,
            "priceMinValue_1": 389.0,
            "priceMinValue_2": 252.85,
            "priceOld_1": 0.0,
            "priceOld_2": 389.0,
            "priceDefault": 389.0,
            "priceLoyalty": 252.85,
            "discountLoyalty": 136.15,
            "discountPercentLoyalty": 35,
            "discount_1": 0.0,
            "discount_2": 35.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-1463187",
            "addToCartId": "1471156",
            "title": "Seinapealse WC-poti komplekt krohvialune Cersanit S701-777, 20 cm x 41 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000000000502676097",
            "url": "/p/seinapealse-wc-poti-komplekt-krohvialune-cersanit-s701-777-20-cm-x-41-cm/vd03",
            "image": "https://ksd-images.lt/display/aikido/cache/524ebf3e9a0cb462d259954838d8a316.jpeg",
            "inStock": true,
            "articleNumber": "Y00001696265",
            "measurementUnit": "Pakk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "pakk",
            "measurementLabel_current_1": "pakk",
            "measurementLabel_current_2": "komplekt",
            "measurementLabel_original_0": "pakk",
            "measurementLabel_original_1": "pakk",
            "measurementLabel_original_2": "komplekt",
            "measurementValueLabel_current_0": "komplekt",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "komplekt",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 359.0,
            "measurementValue_current_2": 359.0,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 359.0,
            "measurementValue_original_2": 359.0,
            "tags": [
                "price-green",
                "in-shops"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Keraamiline",
                "Metall"
            ],
            "priorityAttr_TGFpdXM=": [
                "41 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "115 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 359.0,
            "price_2": 359.0,
            "priceMinValue_1": 359.0,
            "priceMinValue_2": 359.0,
            "priceOld_1": 0.0,
            "priceOld_2": 0.0,
            "priceDefault": 359.0,
            "priceLoyalty": 359.0,
            "discount_1": 0.0,
            "discount_2": 0.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-1463189",
            "addToCartId": "1471159",
            "title": "Seinapealse WC-poti komplekt krohvialune Cersanit S701-759, 20 cm x 50 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000000000502676098",
            "url": "/p/seinapealse-wc-poti-komplekt-krohvialune-cersanit-s701-759-20-cm-x-50-cm/vd05",
            "image": "https://ksd-images.lt/display/aikido/cache/40edc2885829d34ec218f09b6dcfd035.jpeg",
            "inStock": true,
            "articleNumber": "Y00001696266",
            "measurementUnit": "Pakk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "pakk",
            "measurementLabel_current_1": "pakk",
            "measurementLabel_current_2": "komplekt",
            "measurementLabel_original_0": "pakk",
            "measurementLabel_original_1": "pakk",
            "measurementLabel_original_2": "komplekt",
            "measurementValueLabel_current_0": "komplekt",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "komplekt",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 350.35,
            "measurementValue_current_2": 350.35,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 539.0,
            "measurementValue_original_2": 539.0,
            "tags": [
                "in-shops",
                "discount"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Keraamiline",
                "Metall"
            ],
            "priorityAttr_TGFpdXM=": [
                "50 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "115 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 539.0,
            "price_2": 350.35,
            "priceMinValue_1": 539.0,
            "priceMinValue_2": 350.35,
            "priceOld_1": 0.0,
            "priceOld_2": 539.0,
            "priceDefault": 539.0,
            "priceLoyalty": 350.35,
            "discountLoyalty": 188.65,
            "discountPercentLoyalty": 35,
            "discount_1": 0.0,
            "discount_2": 35.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-1463191",
            "addToCartId": "1471162",
            "title": "Seinapealse WC-poti komplekt krohvialune Cersanit S701-756, 20 cm x 41 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000000000502676099",
            "url": "/p/seinapealse-wc-poti-komplekt-krohvialune-cersanit-s701-756-20-cm-x-41-cm/vd07",
            "image": "https://ksd-images.lt/display/aikido/cache/e251a4d088fa2c45c050a1b282eabe4d.jpeg",
            "inStock": true,
            "articleNumber": "Y00001696267",
            "measurementUnit": "Pakk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "pakk",
            "measurementLabel_current_1": "pakk",
            "measurementLabel_current_2": "komplekt",
            "measurementLabel_original_0": "pakk",
            "measurementLabel_original_1": "pakk",
            "measurementLabel_original_2": "komplekt",
            "measurementValueLabel_current_0": "komplekt",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "komplekt",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 295.0,
            "measurementValue_current_2": 295.0,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 295.0,
            "measurementValue_original_2": 295.0,
            "tags": [
                "price-green",
                "in-shops"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Metall",
                "Keraamiline"
            ],
            "priorityAttr_TGFpdXM=": [
                "41 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "115 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 295.0,
            "price_2": 295.0,
            "priceMinValue_1": 295.0,
            "priceMinValue_2": 295.0,
            "priceOld_1": 0.0,
            "priceOld_2": 0.0,
            "priceDefault": 295.0,
            "priceLoyalty": 295.0,
            "discount_1": 0.0,
            "discount_2": 0.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-1497137",
            "addToCartId": "1505197",
            "title": "Seinapealse WC-poti komplekt krohvialune Cersanit S701-772, 20 cm x 50 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000000000502676081",
            "url": "/p/seinapealse-wc-poti-komplekt-krohvialune-cersanit-s701-772-20-cm-x-50-cm/w375",
            "image": "https://ksd-images.lt/display/aikido/cache/3e77eb7366279b2b584a7c42caf9fc91.jpeg",
            "inStock": true,
            "articleNumber": "Y00001739957",
            "measurementUnit": "Pakk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "pakk",
            "measurementLabel_current_1": "pakk",
            "measurementLabel_current_2": "komplekt",
            "measurementLabel_original_0": "pakk",
            "measurementLabel_original_1": "pakk",
            "measurementLabel_original_2": "komplekt",
            "measurementValueLabel_current_0": "komplekt",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "komplekt",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 363.35,
            "measurementValue_current_2": 363.35,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 559.0,
            "measurementValue_original_2": 559.0,
            "tags": [
                "in-shops",
                "discount"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Keraamiline",
                "Metall"
            ],
            "priorityAttr_TGFpdXM=": [
                "50 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "115 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 559.0,
            "price_2": 363.35,
            "priceMinValue_1": 559.0,
            "priceMinValue_2": 363.35,
            "priceOld_1": 0.0,
            "priceOld_2": 559.0,
            "priceDefault": 559.0,
            "priceLoyalty": 363.35,
            "discountLoyalty": 195.65,
            "discountPercentLoyalty": 35,
            "discount_1": 0.0,
            "discount_2": 35.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-713703",
            "addToCartId": "720437",
            "title": "Wc poti komplekt Roca A34H64, 35 cm x 35 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000000000502221563",
            "url": "/p/wc-poti-komplekt-roca-a34h64-35-cm-x-35-cm/fap3",
            "image": "https://ksd-images.lt/display/aikido/store/a322cccb927cb906996dceeae69f3ff3.jpg",
            "inStock": true,
            "articleNumber": "Y00000794417",
            "measurementUnit": "Pakk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "pakk",
            "measurementLabel_current_1": "pakk",
            "measurementLabel_current_2": "komplekt",
            "measurementLabel_original_0": "pakk",
            "measurementLabel_original_1": "pakk",
            "measurementLabel_original_2": "komplekt",
            "measurementValueLabel_current_0": "komplekt",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "komplekt",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 305.0,
            "measurementValue_current_2": 305.0,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 305.0,
            "measurementValue_original_2": 305.0,
            "tags": [
                "price-green",
                "in-shops"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Keraamiline"
            ],
            "priorityAttr_TGFpdXM=": [
                "35 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "115 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "M\u00fc\u00fcritis",
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 305.0,
            "price_2": 305.0,
            "priceMinValue_1": 305.0,
            "priceMinValue_2": 305.0,
            "priceOld_1": 0.0,
            "priceOld_2": 0.0,
            "priceDefault": 305.0,
            "priceLoyalty": 305.0,
            "discount_1": 0.0,
            "discount_2": 0.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-714003",
            "addToCartId": "720776",
            "title": "WC raam krohvialune Viega 792824, 20 cm x 49 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000000000502226450",
            "url": "/p/wc-raam-krohvialune-viega-792824-20-cm-x-49-cm/faxf",
            "image": "https://ksd-images.lt/display/aikido/store/cfac9c65e846a7268e8f61c1ee6e03d1.jpg",
            "inStock": true,
            "articleNumber": "Y00000794931",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "tk",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "tk",
            "measurementValueLabel_current_0": "tk",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "tk",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 199.0,
            "measurementValue_current_2": 199.0,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 322.0,
            "measurementValue_original_2": 322.0,
            "tags": [
                "in-shops",
                "discount"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Teras",
                "Roostevaba teras"
            ],
            "priorityAttr_TGFpdXM=": [
                "49 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "112 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "M\u00fc\u00fcritis",
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 322.0,
            "price_2": 199.0,
            "priceMinValue_1": 322.0,
            "priceMinValue_2": 199.0,
            "priceOld_1": 0.0,
            "priceOld_2": 322.0,
            "priceDefault": 322.0,
            "priceLoyalty": 199.0,
            "discountLoyalty": 123.0,
            "discountPercentLoyalty": 38,
            "discount_1": 0.0,
            "discount_2": 38.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-805602",
            "addToCartId": "813449",
            "title": "Seinapealne WC-pott Roca A34624L000, 37 cm x 34 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000000000502323888",
            "url": "/p/seinapealne-wc-pott-roca-a34624l000-37-cm-x-34-cm/h9lu",
            "image": "https://ksd-images.lt/display/aikido/store/24b9177f5bb572a5668cd80f2daebe0b.jpg",
            "inStock": true,
            "articleNumber": "Y00000887506",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "tk",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "tk",
            "measurementValueLabel_current_0": "tk",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "tk",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 219.0,
            "measurementValue_current_2": 219.0,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 346.0,
            "measurementValue_original_2": 346.0,
            "tags": [
                "in-shops",
                "discount"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Keraamiline"
            ],
            "priorityAttr_TGFpdXM=": [
                "34 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "57 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "M\u00fc\u00fcritis",
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Ei"
            ],
            "minPriceActive": false,
            "price_1": 346.0,
            "price_2": 219.0,
            "priceMinValue_1": 346.0,
            "priceMinValue_2": 219.0,
            "priceOld_1": 0.0,
            "priceOld_2": 346.0,
            "priceDefault": 346.0,
            "priceLoyalty": 219.0,
            "discountLoyalty": 127.0,
            "discountPercentLoyalty": 37,
            "discount_1": 0.0,
            "discount_2": 37.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-834577",
            "addToCartId": "842428",
            "title": "WC raam Cersanit S97-060, 11 cm x 51 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000000000502296259",
            "url": "/p/wc-raam-cersanit-s97-060-11-cm-x-51-cm/hvyp",
            "image": "https://ksd-images.lt/display/aikido/store/bdfb119b401d5e86f6d0d70b1cb8eab2.jpg",
            "inStock": true,
            "articleNumber": "Y00000872260",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "tk",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "tk",
            "measurementValueLabel_current_0": "tk",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "tk",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 0.0,
            "measurementValue_current_1": 224.0,
            "measurementValue_original_0": 0.0,
            "measurementValue_original_1": 224.0,
            "tags": [
                "in-shops",
                "product-discount-coupon"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Metall",
                "Plastik"
            ],
            "priorityAttr_TGFpdXM=": [
                "51 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "114 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "M\u00fc\u00fcritis",
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 224.0,
            "price_2": 224.0,
            "priceMinValue_1": 224.0,
            "priceMinValue_2": 224.0,
            "priceOld_1": 0.0,
            "priceOld_2": 0.0,
            "priceDefault": 224.0,
            "priceLoyalty": 224.0,
            "priceCoupon_default": "[\"30.0\",\"percentage\"]",
            "priceCoupon_loyalty": "[\"30.0\",\"percentage\"]",
            "discount_1": 0.0,
            "discount_2": 0.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ]
        },
        {
            "id": "product-et-964119",
            "addToCartId": "971924",
            "title": "Wc poti komplekt Jika H8697100000001, 0.014 - 0.0195 cm x 0.05 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000000000502346604",
            "url": "/p/wc-poti-komplekt-jika-h8697100000001-0-014-0-0195-cm-x-0-05-cm/knx3",
            "image": "https://ksd-images.lt/display/aikido/store/d3f4c1ef84fd97232fb673bdada6be00.jpg",
            "inStock": true,
            "articleNumber": "Y00001055075",
            "measurementUnit": "Pakk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "pakk",
            "measurementLabel_current_1": "pakk",
            "measurementLabel_current_2": "komplekt",
            "measurementLabel_original_0": "pakk",
            "measurementLabel_original_1": "pakk",
            "measurementLabel_original_2": "komplekt",
            "measurementValueLabel_current_0": "komplekt",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "komplekt",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 359.45,
            "measurementValue_current_2": 359.45,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 553.0,
            "measurementValue_original_2": 553.0,
            "tags": [
                "in-shops",
                "discount"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Keraamiline",
                "Plastik"
            ],
            "priorityAttr_TGFpdXM=": [
                "0.05 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "112 cm",
                "132 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "M\u00fc\u00fcritis",
                "Kipsplaat"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 553.0,
            "price_2": 359.45,
            "priceMinValue_1": 553.0,
            "priceMinValue_2": 359.45,
            "priceOld_1": 0.0,
            "priceOld_2": 553.0,
            "priceDefault": 553.0,
            "priceLoyalty": 359.45,
            "discountLoyalty": 193.55,
            "discountPercentLoyalty": 35,
            "discount_1": 0.0,
            "discount_2": 35.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-964864",
            "addToCartId": "972659",
            "title": "WC raam Schell MONTUS C 120, 14 - 26 cm x 50 cm",
            "categories1": [
                "Santehnika ja k\u00fcttes\u00fcsteemid"
            ],
            "categories2": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
            ],
            "categories3": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
            ],
            "categories4": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "categories5": [
                "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
            ],
            "productCode": "000000000502393557",
            "url": "/p/wc-raam-schell-montus-c-120-14-26-cm-x-50-cm/kohs",
            "image": "https://ksd-images.lt/display/aikido/cache/127259d3f5d786869d7099c525cc93df.jpeg",
            "inStock": true,
            "articleNumber": "Y00001056601",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "tk",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "tk",
            "measurementValueLabel_current_0": "tk",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "tk",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 120.0,
            "measurementValue_current_2": 120.0,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 173.0,
            "measurementValue_original_2": 173.0,
            "tags": [
                "discount"
            ],
            "priorityAttr_TWF0ZXJqYWw=": [
                "Teras"
            ],
            "priorityAttr_TGFpdXM=": [
                "50 cm"
            ],
            "priorityAttr_S8O1cmd1cw==": [
                "115 cm",
                "135 cm"
            ],
            "priorityAttr_UGFpZ2FsZGF0YWtzZQ==": [
                "Kipsplaat",
                "M\u00fc\u00fcritis"
            ],
            "priorityAttr_UGFhZ2lnYSA=": [
                "Jah"
            ],
            "minPriceActive": false,
            "price_1": 173.0,
            "price_2": 120.0,
            "priceMinValue_1": 173.0,
            "priceMinValue_2": 120.0,
            "priceOld_1": 0.0,
            "priceOld_2": 173.0,
            "priceDefault": 173.0,
            "priceLoyalty": 120.0,
            "discountLoyalty": 53.0,
            "discountPercentLoyalty": 31,
            "discount_1": 0.0,
            "discount_2": 31.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-573250",
            "addToCartId": "574324",
            "title": "Kips Knauf Baugips, 25 kg",
            "categories1": [
                "Ehitus ja remont"
            ],
            "categories2": [
                "Ehitus ja remont//Puistematerjal"
            ],
            "categories3": [
                "Ehitus ja remont//Puistematerjal//Kips"
            ],
            "categories4": [
                "Ehitus ja remont//Puistematerjal//Kips"
            ],
            "categories5": [
                "Ehitus ja remont//Puistematerjal//Kips"
            ],
            "productCode": "000000000500224797",
            "url": "/p/kips-knauf-baugips-25-kg/cabm",
            "image": "https://ksd-images.lt/display/aikido/store/83f26a0790b9c2e6c28306ff36252355.jpg",
            "inStock": true,
            "articleNumber": "Y00000266656",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "tk",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "tk",
            "measurementValueLabel_current_0": "tk",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "tk",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 1.0,
            "measurementValue_current_1": 5.29,
            "measurementValue_current_2": 5.29,
            "measurementValue_original_0": 1.0,
            "measurementValue_original_1": 5.29,
            "measurementValue_original_2": 5.29,
            "tags": [
                "price-green",
                "in-shops"
            ],
            "priorityAttr_VG9vdGUga2FhbCBrb29zIHBha2VuZGlnYQ==": [
                "25 kg"
            ],
            "priorityAttr_U29iaWIga2FzdXRhbWlzZWtzIHbDpGxqYXM=": [
                "Ei"
            ],
            "minPriceActive": false,
            "price_1": 5.29,
            "price_2": 5.29,
            "priceMinValue_1": 5.29,
            "priceMinValue_2": 5.29,
            "priceOld_1": 0.0,
            "priceOld_2": 0.0,
            "priceDefault": 5.29,
            "priceLoyalty": 5.29,
            "discount_1": 0.0,
            "discount_2": 0.0,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ],
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-1530081",
            "addToCartId": "1538131",
            "title": "Kipsplaat Knauf, 2500 mm x 1200 mm x 12.5 mm",
            "productCode": "",
            "url": "/p/kipsplaat-knauf-2500-mm-x-1200-mm-x-12-5-mm/wsm9",
            "image": "https://ksd-images.lt/display/aikido/store/686f556fe2f166acd6f9e4984c1fce67.jpg",
            "inStock": false,
            "articleNumber": "Y00000141805",
            "measurementUnit": "tk",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 0.0,
            "measurementValue_current_1": 0.0,
            "measurementValue_current_2": 0.0,
            "measurementValue_original_0": 0.0,
            "measurementValue_original_1": 0.0,
            "measurementValue_original_2": 0.0,
            "priorityAttr_UGlra3Vz": [
                "250 cm"
            ],
            "priorityAttr_TGFpdXM=": [
                "120 cm"
            ],
            "priorityAttr_UGFrc3Vz": [
                "1.25 cm"
            ],
            "priorityAttr_UGxhYWRpIG90c3RhcnZl": [
                "Interj\u00f6\u00f6ri viimistlusele"
            ],
            "priorityAttr_Tmlpc2t1c2tpbmRsdXM=": [
                "Ei"
            ],
            "minPriceActive": false,
            "price_1": 16.67,
            "price_2": 13.32,
            "priceMinValue_1": 16.67,
            "priceMinValue_2": 13.32,
            "priceOld_1": 0.0,
            "priceOld_2": 16.67,
            "priceDefault": 16.67,
            "priceLoyalty": 13.32,
            "discountLoyalty": 3.35,
            "discountPercentLoyalty": 20,
            "discount_1": 0.0,
            "discount_2": 20.0,
            "minimumOrderQuantity": 1,
            "priceCoupon_default": "",
            "priceCoupon_loyalty": ""
        },
        {
            "id": "product-et-65895",
            "addToCartId": "722543",
            "title": "Kipsplaat, 300 cm x 120 cm x 1.3 cm",
            "productCode": "000000000501737243",
            "url": "/p/kipsplaat-300-cm-x-120-cm-x-1-3-cm/1euf",
            "image": "https://ksd-images.lt/display/aikido/store/88a89b15494cae05f622e42727414ffb.jpg",
            "inStock": false,
            "articleNumber": "Y00000115451",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "m\u00b2",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "m\u00b2",
            "measurementValueLabel_current_0": "m\u00b2",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "m\u00b2",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 3.6,
            "measurementValue_current_1": 13.64,
            "measurementValue_current_2": 3.79,
            "measurementValue_original_0": 3.6,
            "measurementValue_original_1": 13.64,
            "measurementValue_original_2": 3.79,
            "priorityAttr_UGlra3Vz": [
                "300 cm"
            ],
            "priorityAttr_TGFpdXM=": [
                "120 cm"
            ],
            "priorityAttr_UGFrc3Vz": [
                "1.3 cm"
            ],
            "priorityAttr_UGxhYWRpIG90c3RhcnZl": [
                "Seina, vaheseina ja lae paigaldamiseks"
            ],
            "priorityAttr_Tmlpc2t1c2tpbmRsdXM=": [
                "Jah"
            ],
            "minPriceActive": false,
            "priceDefault": 13.64,
            "priceLoyalty": 13.64,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ]
        },
        {
            "id": "product-et-91779",
            "addToCartId": "722548",
            "title": "Kipsplaat, 260 cm x 120 cm x 1.5 cm",
            "productCode": "000000000501737233",
            "url": "/p/kipsplaat-260-cm-x-120-cm-x-1-5-cm/1ytf",
            "image": "https://ksd-images.lt/display/aikido/store/93b8c6b4b3ae25dd8b80af173e7bfb5a.jpg",
            "inStock": false,
            "articleNumber": "Y00000046671",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "m\u00b2",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "m\u00b2",
            "measurementValueLabel_current_0": "m\u00b2",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "m\u00b2",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 3.12,
            "measurementValue_current_1": 18.37,
            "measurementValue_current_2": 5.89,
            "measurementValue_original_0": 3.12,
            "measurementValue_original_1": 18.37,
            "measurementValue_original_2": 5.89,
            "priorityAttr_UGlra3Vz": [
                "260 cm"
            ],
            "priorityAttr_TGFpdXM=": [
                "120 cm"
            ],
            "priorityAttr_UGFrc3Vz": [
                "1.5 cm"
            ],
            "priorityAttr_UGxhYWRpIG90c3RhcnZl": [
                "Seina, vaheseina ja lae paigaldamiseks"
            ],
            "priorityAttr_Tmlpc2t1c2tpbmRsdXM=": [
                "Ei"
            ],
            "minPriceActive": false,
            "priceDefault": 18.37,
            "priceLoyalty": 18.37,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ]
        },
        {
            "id": "product-et-91884",
            "addToCartId": "722544",
            "title": "Kipsplaat Norgips, 260 cm x 120 cm x 0.6 cm",
            "productCode": "000000000501738003",
            "url": "/p/kipsplaat-norgips-260-cm-x-120-cm-x-0-6-cm/1ywc",
            "image": "https://ksd-images.lt/display/aikido/store/0be5666eb50ced57b7800de922cba073.jpg",
            "inStock": false,
            "articleNumber": "Y00000128379",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "m\u00b2",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "m\u00b2",
            "measurementValueLabel_current_0": "m\u00b2",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "m\u00b2",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 3.12,
            "measurementValue_current_1": 15.57,
            "measurementValue_current_2": 4.99,
            "measurementValue_original_0": 3.12,
            "measurementValue_original_1": 15.57,
            "measurementValue_original_2": 4.99,
            "priorityAttr_UGlra3Vz": [
                "260 cm"
            ],
            "priorityAttr_TGFpdXM=": [
                "120 cm"
            ],
            "priorityAttr_UGFrc3Vz": [
                "0.6 cm"
            ],
            "priorityAttr_UGxhYWRpIG90c3RhcnZl": [
                "Seina, vaheseina ja lae paigaldamiseks"
            ],
            "priorityAttr_Tmlpc2t1c2tpbmRsdXM=": [
                "Ei"
            ],
            "minPriceActive": false,
            "priceDefault": 15.57,
            "priceLoyalty": 15.57,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ]
        },
        {
            "id": "product-et-92060",
            "addToCartId": "711463",
            "title": "Kipsplaat, 270 cm x 120 cm x 1.25 cm",
            "productCode": "000000000501737242",
            "url": "/p/kipsplaat-270-cm-x-120-cm-x-1-25-cm/1z18",
            "image": "https://ksd-images.lt/display/aikido/store/851edfbb89b9151f0f653eafac788001.jpg",
            "inStock": false,
            "articleNumber": "Y00000062202",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "m\u00b2",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "m\u00b2",
            "measurementValueLabel_current_0": "m\u00b2",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "m\u00b2",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 3.24,
            "measurementValue_current_1": 9.69,
            "measurementValue_current_2": 2.99,
            "measurementValue_original_0": 3.24,
            "measurementValue_original_1": 9.69,
            "measurementValue_original_2": 2.99,
            "priorityAttr_UGlra3Vz": [
                "270 cm"
            ],
            "priorityAttr_TGFpdXM=": [
                "120 cm"
            ],
            "priorityAttr_UGFrc3Vz": [
                "1.25 cm"
            ],
            "priorityAttr_UGxhYWRpIG90c3RhcnZl": [
                "Interj\u00f6\u00f6ri viimistlusele",
                "Seina, vaheseina ja lae paigaldamiseks"
            ],
            "priorityAttr_Tmlpc2t1c2tpbmRsdXM=": [
                "Jah"
            ],
            "minPriceActive": false,
            "priceDefault": 9.69,
            "priceLoyalty": 9.69,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ]
        },
        {
            "id": "product-et-92106",
            "addToCartId": "722547",
            "title": "Kipsplaat, 260 cm x 120 cm x 1.3 cm",
            "productCode": "000000000501737247",
            "url": "/p/kipsplaat-260-cm-x-120-cm-x-1-3-cm/1z2i",
            "image": "https://ksd-images.lt/display/aikido/store/6e5d111e05ebcf12082b235297ad2ef3.jpg",
            "inStock": false,
            "articleNumber": "Y00000115471",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "m\u00b2",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "m\u00b2",
            "measurementValueLabel_current_0": "m\u00b2",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "m\u00b2",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 3.12,
            "measurementValue_current_1": 14.32,
            "measurementValue_current_2": 4.59,
            "measurementValue_original_0": 3.12,
            "measurementValue_original_1": 14.32,
            "measurementValue_original_2": 4.59,
            "priorityAttr_UGlra3Vz": [
                "260 cm"
            ],
            "priorityAttr_TGFpdXM=": [
                "120 cm"
            ],
            "priorityAttr_UGFrc3Vz": [
                "1.3 cm"
            ],
            "priorityAttr_UGxhYWRpIG90c3RhcnZl": [
                "Seina, vaheseina ja lae paigaldamiseks"
            ],
            "priorityAttr_Tmlpc2t1c2tpbmRsdXM=": [
                "Ei"
            ],
            "minPriceActive": false,
            "priceDefault": 14.32,
            "priceLoyalty": 14.32,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ]
        },
        {
            "id": "product-et-92249",
            "addToCartId": "722551",
            "title": "Kipsplaat, 270 cm x 120 cm x 0.9 cm",
            "productCode": "000000000501737244",
            "url": "/p/kipsplaat-270-cm-x-120-cm-x-0-9-cm/1z6h",
            "image": "https://ksd-images.lt/display/aikido/store/c4e43f43a578a76f251af078c430c707.jpg",
            "inStock": false,
            "articleNumber": "Y00000107780",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "m\u00b2",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "m\u00b2",
            "measurementValueLabel_current_0": "m\u00b2",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "m\u00b2",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 3.24,
            "measurementValue_current_1": 15.39,
            "measurementValue_current_2": 4.75,
            "measurementValue_original_0": 3.24,
            "measurementValue_original_1": 15.39,
            "measurementValue_original_2": 4.75,
            "priorityAttr_UGlra3Vz": [
                "270 cm"
            ],
            "priorityAttr_TGFpdXM=": [
                "120 cm"
            ],
            "priorityAttr_UGFrc3Vz": [
                "0.9 cm"
            ],
            "priorityAttr_UGxhYWRpIG90c3RhcnZl": [
                "Seina, vaheseina ja lae paigaldamiseks"
            ],
            "priorityAttr_Tmlpc2t1c2tpbmRsdXM=": [
                "Ei"
            ],
            "minPriceActive": false,
            "priceDefault": 15.39,
            "priceLoyalty": 15.39,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ]
        },
        {
            "id": "product-et-92346",
            "addToCartId": "679436",
            "title": "Kipsplaat, 300 cm x 120 cm x 1.3 cm",
            "productCode": "000000000501737232",
            "url": "/p/kipsplaat-300-cm-x-120-cm-x-1-3-cm/1z96",
            "image": "https://ksd-images.lt/display/aikido/store/fef1325ea6eb12d624aa99c51daeda2f.jpg",
            "inStock": false,
            "articleNumber": "Y00000037410",
            "measurementUnit": "tk",
            "measurementUnits_current_0": 1,
            "measurementUnits_current_1": 1,
            "measurementUnits_current_2": 1,
            "measurementUnits_original_0": 1,
            "measurementUnits_original_1": 1,
            "measurementUnits_original_2": 1,
            "measurementLabel_current_0": "tk",
            "measurementLabel_current_1": "tk",
            "measurementLabel_current_2": "m\u00b2",
            "measurementLabel_original_0": "tk",
            "measurementLabel_original_1": "tk",
            "measurementLabel_original_2": "m\u00b2",
            "measurementValueLabel_current_0": "m\u00b2",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_0": "m\u00b2",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 3.6,
            "measurementValue_current_1": 16.52,
            "measurementValue_current_2": 4.59,
            "measurementValue_original_0": 3.6,
            "measurementValue_original_1": 16.52,
            "measurementValue_original_2": 4.59,
            "priorityAttr_UGlra3Vz": [
                "300 cm"
            ],
            "priorityAttr_TGFpdXM=": [
                "120 cm"
            ],
            "priorityAttr_UGFrc3Vz": [
                "1.3 cm"
            ],
            "priorityAttr_UGxhYWRpIG90c3RhcnZl": [
                "Seina, vaheseina ja lae paigaldamiseks"
            ],
            "priorityAttr_Tmlpc2t1c2tpbmRsdXM=": [
                "Ei"
            ],
            "minPriceActive": false,
            "priceDefault": 16.52,
            "priceLoyalty": 16.52,
            "minimumOrderQuantity": 1,
            "deliveryMethods": [
                "COURIER",
                "COLLECT_IN_STORE"
            ]
        },
        {
            "id": "product-et-453201",
            "addToCartId": "453192",
            "title": "Kipsplaat, 260 cm x 120 cm x 1.25 cm",
            "productCode": "",
            "url": "/p/kipsplaat-260-cm-x-120-cm-x-1-25-cm/9pox",
            "image": "https://ksd-images.lt/display/aikido/store/0e9cfa8504ac8b40f93f0bb62de88164.jpg",
            "inStock": false,
            "articleNumber": "Y00000124944",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 0.0,
            "measurementValue_current_1": 0.0,
            "measurementValue_current_2": 0.0,
            "measurementValue_original_0": 0.0,
            "measurementValue_original_1": 0.0,
            "measurementValue_original_2": 0.0,
            "priorityAttr_UGlra3Vz": [
                "260 cm"
            ],
            "priorityAttr_TGFpdXM=": [
                "120 cm"
            ],
            "priorityAttr_UGFrc3Vz": [
                "1.25 cm"
            ],
            "priorityAttr_UGxhYWRpIG90c3RhcnZl": [
                "Seina, vaheseina ja lae paigaldamiseks"
            ],
            "priorityAttr_Tmlpc2t1c2tpbmRsdXM=": [
                "Ei"
            ],
            "minPriceActive": false,
            "priceDefault": 6.25,
            "priceLoyalty": 4.37,
            "discountLoyalty": 1.88,
            "discountPercentLoyalty": 30,
            "minimumOrderQuantity": 1
        },
        {
            "id": "product-et-1033813",
            "addToCartId": "1041438",
            "title": "Kipsplaat Nida Ekspert GKB, 300 cm x 120 cm x 1.25 cm",
            "productCode": "",
            "url": "/p/kipsplaat-nida-ekspert-gkb-300-cm-x-120-cm-x-1-25-cm/m5p1",
            "image": "https://ksd-images.lt/display/aikido/cache/6a06fbd9972fb310720a7f7952449453.jpeg",
            "inStock": false,
            "articleNumber": "Y00001055099",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 0.0,
            "measurementValue_current_1": 0.0,
            "measurementValue_current_2": 0.0,
            "measurementValue_original_0": 0.0,
            "measurementValue_original_1": 0.0,
            "measurementValue_original_2": 0.0,
            "priorityAttr_UGlra3Vz": [
                "300 cm"
            ],
            "priorityAttr_TGFpdXM=": [
                "120 cm"
            ],
            "priorityAttr_UGFrc3Vz": [
                "1.25 cm"
            ],
            "priorityAttr_UGxhYWRpIG90c3RhcnZl": [
                "Interj\u00f6\u00f6ri viimistlusele"
            ],
            "priorityAttr_Tmlpc2t1c2tpbmRsdXM=": [
                "Ei"
            ],
            "minPriceActive": false,
            "priceDefault": 9.49,
            "priceLoyalty": 9.49,
            "minimumOrderQuantity": 1
        },
        {
            "id": "product-et-1231690",
            "addToCartId": "1239018",
            "title": "Kipsplaat Knauf GKBI (impregnuota), 260 cm x 120 cm x 1.25 cm",
            "productCode": "",
            "url": "/p/kipsplaat-knauf-gkbi-impregnuota-260-cm-x-120-cm-x-1-25-cm/qedm",
            "image": "https://ksd-images.lt/display/aikido/store/0c53cee28606cee37a0462780cebca34.jpg",
            "inStock": false,
            "articleNumber": "Y00000086973",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 0.0,
            "measurementValue_current_1": 0.0,
            "measurementValue_current_2": 0.0,
            "measurementValue_original_0": 0.0,
            "measurementValue_original_1": 0.0,
            "measurementValue_original_2": 0.0,
            "priorityAttr_UGlra3Vz": [
                "260 cm"
            ],
            "priorityAttr_TGFpdXM=": [
                "120 cm"
            ],
            "priorityAttr_UGFrc3Vz": [
                "1.25 cm"
            ],
            "priorityAttr_UGxhYWRpIG90c3RhcnZl": [
                "Seina, vaheseina ja lae paigaldamiseks"
            ],
            "priorityAttr_Tmlpc2t1c2tpbmRsdXM=": [
                "Jah"
            ],
            "minPriceActive": false,
            "priceDefault": 25.06,
            "priceLoyalty": 16.28,
            "discountLoyalty": 8.78,
            "discountPercentLoyalty": 35,
            "minimumOrderQuantity": 1
        },
        {
            "id": "product-et-1400615",
            "addToCartId": "1408503",
            "title": "Kipsplaat Norgips, 260 cm x 120 cm x 1.25 cm",
            "productCode": "",
            "url": "/p/kipsplaat-norgips-260-cm-x-120-cm-x-1-25-cm/u0pz",
            "image": "https://ksd-images.lt/display/aikido/cache/9fc42234613a176b628f27b6d5b33b6d.jpeg",
            "inStock": false,
            "articleNumber": "Y00001183181",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 0.0,
            "measurementValue_current_1": 0.0,
            "measurementValue_current_2": 0.0,
            "measurementValue_original_0": 0.0,
            "measurementValue_original_1": 0.0,
            "measurementValue_original_2": 0.0,
            "priorityAttr_UGlra3Vz": [
                "260 cm"
            ],
            "priorityAttr_TGFpdXM=": [
                "120 cm"
            ],
            "priorityAttr_UGFrc3Vz": [
                "1.25 cm"
            ],
            "priorityAttr_UGxhYWRpIG90c3RhcnZl": [
                "Seina, vaheseina ja lae paigaldamiseks"
            ],
            "priorityAttr_Tmlpc2t1c2tpbmRsdXM=": [
                "Jah"
            ],
            "minPriceActive": false,
            "priceDefault": 18.5,
            "priceLoyalty": 9.96,
            "discountLoyalty": 8.54,
            "discountPercentLoyalty": 46,
            "minimumOrderQuantity": 1
        },
        {
            "id": "product-et-1400622",
            "addToCartId": "1408507",
            "title": "Kipsplaat Knauf, 2600 mm x 1200 mm x 12.5 mm",
            "productCode": "",
            "url": "/p/kipsplaat-knauf-2600-mm-x-1200-mm-x-12-5-mm/u0q6",
            "image": "https://ksd-images.lt/display/aikido/store/d912b2c8c8f056a0115da50b0461a41a.jpg",
            "inStock": false,
            "articleNumber": "Y00000141807",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 0.0,
            "measurementValue_current_1": 0.0,
            "measurementValue_current_2": 0.0,
            "measurementValue_original_0": 0.0,
            "measurementValue_original_1": 0.0,
            "measurementValue_original_2": 0.0,
            "priorityAttr_UGlra3Vz": [
                "260 cm"
            ],
            "priorityAttr_TGFpdXM=": [
                "120 cm"
            ],
            "priorityAttr_UGFrc3Vz": [
                "1.25 cm"
            ],
            "priorityAttr_UGxhYWRpIG90c3RhcnZl": [
                "Seina, vaheseina ja lae paigaldamiseks"
            ],
            "priorityAttr_Tmlpc2t1c2tpbmRsdXM=": [
                "Ei"
            ],
            "minPriceActive": false,
            "priceDefault": 19.88,
            "priceLoyalty": 12.99,
            "discountLoyalty": 6.89,
            "discountPercentLoyalty": 35,
            "minimumOrderQuantity": 1
        },
        {
            "id": "product-et-1400623",
            "addToCartId": "1408506",
            "title": "Kipsplaat Knauf GKB, 300 cm x 120 cm x 1.25 cm",
            "productCode": "",
            "url": "/p/kipsplaat-knauf-gkb-300-cm-x-120-cm-x-1-25-cm/u0q7",
            "image": "https://ksd-images.lt/display/aikido/store/6f1530cf54547867ea26b196d0fc0534.jpg",
            "inStock": false,
            "articleNumber": "Y00000086971",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 0.0,
            "measurementValue_current_1": 0.0,
            "measurementValue_current_2": 0.0,
            "measurementValue_original_0": 0.0,
            "measurementValue_original_1": 0.0,
            "measurementValue_original_2": 0.0,
            "priorityAttr_UGlra3Vz": [
                "300 cm"
            ],
            "priorityAttr_TGFpdXM=": [
                "120 cm"
            ],
            "priorityAttr_UGFrc3Vz": [
                "1.25 cm"
            ],
            "priorityAttr_UGxhYWRpIG90c3RhcnZl": [
                "Interj\u00f6\u00f6ri viimistlusele"
            ],
            "priorityAttr_Tmlpc2t1c2tpbmRsdXM=": [
                "Ei"
            ],
            "minPriceActive": false,
            "priceDefault": 18.0,
            "priceLoyalty": 10.2,
            "discountLoyalty": 7.8,
            "discountPercentLoyalty": 43,
            "minimumOrderQuantity": 1
        },
        {
            "id": "product-et-1400626",
            "addToCartId": "1408517",
            "title": "Kipsplaat Knauf, 1300 mm x 900 mm x 12.5 mm",
            "productCode": "",
            "url": "/p/kipsplaat-knauf-1300-mm-x-900-mm-x-12-5-mm/u0qa",
            "image": "https://ksd-images.lt/display/aikido/store/60e4c913e92d404678db6b067b350c82.jpg",
            "inStock": false,
            "articleNumber": "Y00000056354",
            "measurementValueLabel_current_1": "\u20ac",
            "measurementValueLabel_current_2": "\u20ac",
            "measurementValueLabel_original_1": "\u20ac",
            "measurementValueLabel_original_2": "\u20ac",
            "measurementValue_current_0": 0.0,
            "measurementValue_current_1": 0.0,
            "measurementValue_current_2": 0.0,
            "measurementValue_original_0": 0.0,
            "measurementValue_original_1": 0.0,
            "measurementValue_original_2": 0.0,
            "priorityAttr_UGlra3Vz": [
                "130 cm"
            ],
            "priorityAttr_TGFpdXM=": [
                "90 cm"
            ],
            "priorityAttr_UGFrc3Vz": [
                "1.25 cm"
            ],
            "priorityAttr_UGxhYWRpIG90c3RhcnZl": [
                "Seina, vaheseina ja lae paigaldamiseks"
            ],
            "priorityAttr_Tmlpc2t1c2tpbmRsdXM=": [
                "Jah"
            ],
            "minPriceActive": false,
            "priceDefault": 13.58,
            "priceLoyalty": 8.39,
            "discountLoyalty": 5.19,
            "discountPercentLoyalty": 38,
            "minimumOrderQuantity": 1
        }
    ],
    "stats": {
        "priceLoyalty": {
            "min": 1.309999942779541,
            "max": 614.0,
            "count": 114,
            "missing": 9,
            "sum": 16284.609984636307,
            "sumOfSquares": 5144779.170035559,
            "mean": 142.84745600558165,
            "stddev": 157.93367213387953
        },
        "priceB2Profi3": {
            "min": null,
            "max": null,
            "count": 0,
            "missing": 123,
            "sum": 0.0,
            "sumOfSquares": 0.0,
            "mean": "NaN",
            "stddev": 0.0
        },
        "priceB2Profi4": {
            "min": null,
            "max": null,
            "count": 0,
            "missing": 123,
            "sum": 0.0,
            "sumOfSquares": 0.0,
            "mean": "NaN",
            "stddev": 0.0
        },
        "priceB2VIP18": {
            "min": null,
            "max": null,
            "count": 0,
            "missing": 123,
            "sum": 0.0,
            "sumOfSquares": 0.0,
            "mean": "NaN",
            "stddev": 0.0
        },
        "priceB2Nauj1": {
            "min": null,
            "max": null,
            "count": 0,
            "missing": 123,
            "sum": 0.0,
            "sumOfSquares": 0.0,
            "mean": "NaN",
            "stddev": 0.0
        },
        "priceB2Profi2": {
            "min": null,
            "max": null,
            "count": 0,
            "missing": 123,
            "sum": 0.0,
            "sumOfSquares": 0.0,
            "mean": "NaN",
            "stddev": 0.0
        },
        "priceB2Profi1": {
            "min": null,
            "max": null,
            "count": 0,
            "missing": 123,
            "sum": 0.0,
            "sumOfSquares": 0.0,
            "mean": "NaN",
            "stddev": 0.0
        },
        "priceB2Profi6": {
            "min": null,
            "max": null,
            "count": 0,
            "missing": 123,
            "sum": 0.0,
            "sumOfSquares": 0.0,
            "mean": "NaN",
            "stddev": 0.0
        },
        "priceB2Nauj3": {
            "min": null,
            "max": null,
            "count": 0,
            "missing": 123,
            "sum": 0.0,
            "sumOfSquares": 0.0,
            "mean": "NaN",
            "stddev": 0.0
        },
        "priceB2Emplo": {
            "min": null,
            "max": null,
            "count": 0,
            "missing": 123,
            "sum": 0.0,
            "sumOfSquares": 0.0,
            "mean": "NaN",
            "stddev": 0.0
        },
        "priceB2Profi": {
            "min": null,
            "max": null,
            "count": 0,
            "missing": 123,
            "sum": 0.0,
            "sumOfSquares": 0.0,
            "mean": "NaN",
            "stddev": 0.0
        },
        "priceB2Profi5": {
            "min": null,
            "max": null,
            "count": 0,
            "missing": 123,
            "sum": 0.0,
            "sumOfSquares": 0.0,
            "mean": "NaN",
            "stddev": 0.0
        },
        "priceB2Whole": {
            "min": null,
            "max": null,
            "count": 0,
            "missing": 123,
            "sum": 0.0,
            "sumOfSquares": 0.0,
            "mean": "NaN",
            "stddev": 0.0
        }
    },
    "facets": {
        "categories1": {
            "facets": [
                {
                    "value": "Santehnika ja k\u00fcttes\u00fcsteemid",
                    "count": 26,
                    "filtered": false,
                    "filter": "Santehnika ja k\u00fcttes\u00fcsteemid"
                },
                {
                    "value": "Ehitus ja remont",
                    "count": 6,
                    "filtered": false,
                    "filter": "Ehitus ja remont"
                },
                {
                    "value": "Viimistlusmaterjalid",
                    "count": 1,
                    "filtered": false,
                    "filter": "Viimistlusmaterjalid"
                }
            ]
        },
        "categories2": {
            "facets": [
                {
                    "value": "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud",
                    "count": 26,
                    "filtered": false,
                    "filter": "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud"
                },
                {
                    "value": "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid",
                    "count": 4,
                    "filtered": false,
                    "filter": "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid"
                },
                {
                    "value": "Ehitus ja remont//Puistematerjal",
                    "count": 2,
                    "filtered": false,
                    "filter": "Ehitus ja remont//Puistematerjal"
                },
                {
                    "value": "Ehitus ja remont//Kipsplaadid ja profiilid",
                    "count": 1,
                    "filtered": false,
                    "filter": "Ehitus ja remont//Kipsplaadid ja profiilid"
                },
                {
                    "value": "Viimistlusmaterjalid//Liistud, \u00fchendusl\u00fclid, nurgaliistud",
                    "count": 1,
                    "filtered": false,
                    "filter": "Viimistlusmaterjalid//Liistud, \u00fchendusl\u00fclid, nurgaliistud"
                }
            ]
        },
        "categories3": {
            "facets": [
                {
                    "value": "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad",
                    "count": 26,
                    "filtered": false,
                    "filter": "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad"
                },
                {
                    "value": "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid",
                    "count": 4,
                    "filtered": false,
                    "filter": "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid"
                },
                {
                    "value": "Ehitus ja remont//Puistematerjal//Kips",
                    "count": 2,
                    "filtered": false,
                    "filter": "Ehitus ja remont//Puistematerjal//Kips"
                },
                {
                    "value": "Ehitus ja remont//Kipsplaadid ja profiilid//Kipsplaadid",
                    "count": 1,
                    "filtered": false,
                    "filter": "Ehitus ja remont//Kipsplaadid ja profiilid//Kipsplaadid"
                },
                {
                    "value": "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//Bideed ja tarvikud",
                    "count": 1,
                    "filtered": false,
                    "filter": "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//Bideed ja tarvikud"
                },
                {
                    "value": "Viimistlusmaterjalid//Liistud, \u00fchendusl\u00fclid, nurgaliistud//Nurgaliistud",
                    "count": 1,
                    "filtered": false,
                    "filter": "Viimistlusmaterjalid//Liistud, \u00fchendusl\u00fclid, nurgaliistud//Nurgaliistud"
                }
            ]
        },
        "categories4": {
            "facets": [
                {
                    "value": "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid",
                    "count": 26,
                    "filtered": false,
                    "filter": "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
                },
                {
                    "value": "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid",
                    "count": 4,
                    "filtered": false,
                    "filter": "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid"
                },
                {
                    "value": "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid//Tavalised kipsplaadid",
                    "count": 3,
                    "filtered": false,
                    "filter": "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid//Tavalised kipsplaadid"
                },
                {
                    "value": "Ehitus ja remont//Puistematerjal//Kips",
                    "count": 2,
                    "filtered": false,
                    "filter": "Ehitus ja remont//Puistematerjal//Kips"
                },
                {
                    "value": "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid//Tulekindlad kipsplaadid",
                    "count": 1,
                    "filtered": false,
                    "filter": "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid//Tulekindlad kipsplaadid"
                },
                {
                    "value": "Ehitus ja remont//Kipsplaadid ja profiilid//Kipsplaadid",
                    "count": 1,
                    "filtered": false,
                    "filter": "Ehitus ja remont//Kipsplaadid ja profiilid//Kipsplaadid"
                },
                {
                    "value": "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//Bideed ja tarvikud//Seinapealsed bideed",
                    "count": 1,
                    "filtered": false,
                    "filter": "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//Bideed ja tarvikud//Seinapealsed bideed"
                },
                {
                    "value": "Viimistlusmaterjalid//Liistud, \u00fchendusl\u00fclid, nurgaliistud//Nurgaliistud//Laminaatnurgaliistud",
                    "count": 1,
                    "filtered": false,
                    "filter": "Viimistlusmaterjalid//Liistud, \u00fchendusl\u00fclid, nurgaliistud//Nurgaliistud//Laminaatnurgaliistud"
                }
            ]
        },
        "categories5": {
            "facets": [
                {
                    "value": "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid",
                    "count": 26,
                    "filtered": false,
                    "filter": "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//WC-potid ja nende osad//Seinasisesed WC-poti raamid"
                },
                {
                    "value": "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid",
                    "count": 4,
                    "filtered": false,
                    "filter": "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid"
                },
                {
                    "value": "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid//Tavalised kipsplaadid",
                    "count": 3,
                    "filtered": false,
                    "filter": "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid//Tavalised kipsplaadid"
                },
                {
                    "value": "Ehitus ja remont//Puistematerjal//Kips",
                    "count": 2,
                    "filtered": false,
                    "filter": "Ehitus ja remont//Puistematerjal//Kips"
                },
                {
                    "value": "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid//Tulekindlad kipsplaadid",
                    "count": 1,
                    "filtered": false,
                    "filter": "Ehitus ja remont//Kipsplaadid ja paigalduss\u00fcsteemid//Kipsplaadid//Tulekindlad kipsplaadid"
                },
                {
                    "value": "Ehitus ja remont//Kipsplaadid ja profiilid//Kipsplaadid",
                    "count": 1,
                    "filtered": false,
                    "filter": "Ehitus ja remont//Kipsplaadid ja profiilid//Kipsplaadid"
                },
                {
                    "value": "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//Bideed ja tarvikud//Seinapealsed bideed",
                    "count": 1,
                    "filtered": false,
                    "filter": "Santehnika ja k\u00fcttes\u00fcsteemid//WC-potid, bideed, pissuaarid ja tarvikud//Bideed ja tarvikud//Seinapealsed bideed"
                },
                {
                    "value": "Viimistlusmaterjalid//Liistud, \u00fchendusl\u00fclid, nurgaliistud//Nurgaliistud//Laminaatnurgaliistud",
                    "count": 1,
                    "filtered": false,
                    "filter": "Viimistlusmaterjalid//Liistud, \u00fchendusl\u00fclid, nurgaliistud//Nurgaliistud//Laminaatnurgaliistud"
                }
            ]
        },
        "tags": {
            "facets": [
                {
                    "value": "in-shops",
                    "count": 23,
                    "filtered": false,
                    "filter": "in-shops"
                },
                {
                    "value": "discount",
                    "count": 14,
                    "filtered": false,
                    "filter": "discount"
                },
                {
                    "value": "in-warehouse",
                    "count": 8,
                    "filtered": false,
                    "filter": "in-warehouse"
                },
                {
                    "value": "price-green",
                    "count": 8,
                    "filtered": false,
                    "filter": "price-green"
                },
                {
                    "value": "product-discount-coupon",
                    "count": 8,
                    "filtered": false,
                    "filter": "product-discount-coupon"
                },
                {
                    "value": "top-product",
                    "count": 2,
                    "filtered": false,
                    "filter": "top-product"
                },
                {
                    "value": "online-only",
                    "count": 1,
                    "filtered": false,
                    "filter": "online-only"
                }
            ]
        },
        "deliveryMethods": {
            "facets": [
                {
                    "value": "COLLECT_IN_STORE",
                    "count": 48,
                    "filtered": false,
                    "filter": "COLLECT_IN_STORE"
                },
                {
                    "value": "COURIER",
                    "count": 45,
                    "filtered": false,
                    "filter": "COURIER"
                }
            ]
        },
        "brand": {
            "facets": [
                {
                    "value": "-",
                    "count": 33,
                    "filtered": false,
                    "filter": "-"
                },
                {
                    "value": "Cersanit",
                    "count": 25,
                    "filtered": false,
                    "filter": "Cersanit"
                },
                {
                    "value": "Knauf",
                    "count": 15,
                    "filtered": false,
                    "filter": "Knauf"
                },
                {
                    "value": "Geoworld",
                    "count": 6,
                    "filtered": false,
                    "filter": "Geoworld"
                },
                {
                    "value": "Jika",
                    "count": 5,
                    "filtered": false,
                    "filter": "Jika"
                },
                {
                    "value": "Beast",
                    "count": 4,
                    "filtered": false,
                    "filter": "Beast"
                },
                {
                    "value": "Norgips",
                    "count": 4,
                    "filtered": false,
                    "filter": "Norgips"
                },
                {
                    "value": "Tece",
                    "count": 4,
                    "filtered": false,
                    "filter": "Tece"
                },
                {
                    "value": "Dekoral",
                    "count": 3,
                    "filtered": false,
                    "filter": "Dekoral"
                },
                {
                    "value": "Ideal Standard",
                    "count": 3,
                    "filtered": false,
                    "filter": "Ideal Standard"
                },
                {
                    "value": "Laufen",
                    "count": 3,
                    "filtered": false,
                    "filter": "Laufen"
                },
                {
                    "value": "Viega",
                    "count": 3,
                    "filtered": false,
                    "filter": "Viega"
                },
                {
                    "value": "Deante",
                    "count": 2,
                    "filtered": false,
                    "filter": "Deante"
                },
                {
                    "value": "Roca",
                    "count": 2,
                    "filtered": false,
                    "filter": "Roca"
                },
                {
                    "value": "Villeroy & Boch",
                    "count": 2,
                    "filtered": false,
                    "filter": "Villeroy & Boch"
                },
                {
                    "value": "Ani Plast",
                    "count": 1,
                    "filtered": false,
                    "filter": "Ani Plast"
                },
                {
                    "value": "Grohe",
                    "count": 1,
                    "filtered": false,
                    "filter": "Grohe"
                },
                {
                    "value": "Gustavsberg",
                    "count": 1,
                    "filtered": false,
                    "filter": "Gustavsberg"
                },
                {
                    "value": "Ido",
                    "count": 1,
                    "filtered": false,
                    "filter": "Ido"
                },
                {
                    "value": "If\u00f6",
                    "count": 1,
                    "filtered": false,
                    "filter": "If\u00f6"
                },
                {
                    "value": "Industry",
                    "count": 1,
                    "filtered": false,
                    "filter": "Industry"
                },
                {
                    "value": "Ravak",
                    "count": 1,
                    "filtered": false,
                    "filter": "Ravak"
                },
                {
                    "value": "Schell",
                    "count": 1,
                    "filtered": false,
                    "filter": "Schell"
                },
                {
                    "value": "Smart",
                    "count": 1,
                    "filtered": false,
                    "filter": "Smart"
                }
            ]
        },
        "attr_S2F1YmFtw6Ryaw==": {
            "facets": [
                {
                    "value": "Cersanit",
                    "count": 10,
                    "filtered": false,
                    "filter": "Cersanit"
                },
                {
                    "value": "Knauf",
                    "count": 5,
                    "filtered": false,
                    "filter": "Knauf"
                },
                {
                    "value": "Ideal Standard",
                    "count": 3,
                    "filtered": false,
                    "filter": "Ideal Standard"
                },
                {
                    "value": "Jika",
                    "count": 3,
                    "filtered": false,
                    "filter": "Jika"
                },
                {
                    "value": "Tece",
                    "count": 3,
                    "filtered": false,
                    "filter": "Tece"
                },
                {
                    "value": "Laufen",
                    "count": 2,
                    "filtered": false,
                    "filter": "Laufen"
                },
                {
                    "value": "Roca",
                    "count": 2,
                    "filtered": false,
                    "filter": "Roca"
                },
                {
                    "value": "-",
                    "count": 1,
                    "filtered": false,
                    "filter": "-"
                },
                {
                    "value": "If\u00f6",
                    "count": 1,
                    "filtered": false,
                    "filter": "If\u00f6"
                },
                {
                    "value": "Norgips",
                    "count": 1,
                    "filtered": false,
                    "filter": "Norgips"
                },
                {
                    "value": "Ravak",
                    "count": 1,
                    "filtered": false,
                    "filter": "Ravak"
                },
                {
                    "value": "Schell",
                    "count": 1,
                    "filtered": false,
                    "filter": "Schell"
                },
                {
                    "value": "Smart",
                    "count": 1,
                    "filtered": false,
                    "filter": "Smart"
                },
                {
                    "value": "Viega",
                    "count": 1,
                    "filtered": false,
                    "filter": "Viega"
                }
            ]
        },
        "attr_VG9vdGUgdMO8w7xw": {
            "facets": [
                {
                    "value": "Raamid",
                    "count": 10,
                    "filtered": false,
                    "filter": "Raamid"
                },
                {
                    "value": "Seinapealse WC-poti komplekt",
                    "count": 8,
                    "filtered": false,
                    "filter": "Seinapealse WC-poti komplekt"
                },
                {
                    "value": "Komplekt",
                    "count": 4,
                    "filtered": false,
                    "filter": "Komplekt"
                },
                {
                    "value": "Kips ",
                    "count": 2,
                    "filtered": false,
                    "filter": "Kips "
                },
                {
                    "value": "Seinapealne",
                    "count": 2,
                    "filtered": false,
                    "filter": "Seinapealne"
                },
                {
                    "value": "Bidee moodul",
                    "count": 1,
                    "filtered": false,
                    "filter": "Bidee moodul"
                },
                {
                    "value": "Bidee raam",
                    "count": 1,
                    "filtered": false,
                    "filter": "Bidee raam"
                },
                {
                    "value": "P\u00f5randaliistud",
                    "count": 1,
                    "filtered": false,
                    "filter": "P\u00f5randaliistud"
                },
                {
                    "value": "WC moodul",
                    "count": 1,
                    "filtered": false,
                    "filter": "WC moodul"
                }
            ]
        },
        "attr_VsOkcnY=": {
            "facets": [
                {
                    "value": "Valge",
                    "count": 4,
                    "filtered": false,
                    "filter": "Valge"
                },
                {
                    "value": "Hall",
                    "count": 1,
                    "filtered": false,
                    "filter": "Hall"
                },
                {
                    "value": "Roheline",
                    "count": 1,
                    "filtered": false,
                    "filter": "Roheline"
                },
                {
                    "value": "Roosa",
                    "count": 1,
                    "filtered": false,
                    "filter": "Roosa"
                }
            ]
        },
        "attr_TWF0ZXJqYWw=": {
            "facets": [
                {
                    "value": "Keraamiline",
                    "count": 14,
                    "filtered": false,
                    "filter": "Keraamiline"
                },
                {
                    "value": "Metall",
                    "count": 12,
                    "filtered": false,
                    "filter": "Metall"
                },
                {
                    "value": "Plastik",
                    "count": 5,
                    "filtered": false,
                    "filter": "Plastik"
                },
                {
                    "value": "Teras",
                    "count": 4,
                    "filtered": false,
                    "filter": "Teras"
                },
                {
                    "value": "Klaas",
                    "count": 2,
                    "filtered": false,
                    "filter": "Klaas"
                },
                {
                    "value": "Duroplast",
                    "count": 1,
                    "filtered": false,
                    "filter": "Duroplast"
                },
                {
                    "value": "Puit",
                    "count": 1,
                    "filtered": false,
                    "filter": "Puit"
                },
                {
                    "value": "Roostevaba teras",
                    "count": 1,
                    "filtered": false,
                    "filter": "Roostevaba teras"
                }
            ]
        }
    },
    "search_query": "kipsplaat",
    "limit": "48",
    "offset": "0",
    "rules": [
        "53309b39_0307_4b7b_88a9_09c1ba23177a:84"
    ],
    "rulesets": [
        "b609132c_912b_4d0e_8230_1e62bc28076e",
        "53309b39_0307_4b7b_88a9_09c1ba23177a"
    ]
}
```
</details>

Response documentation
| Key | Type | Comments & notes |
| - | - | - |
| count_exact | bool | Supposedly shows if the search results count is final |
| doc_count | int | Number of total results related to query |
| docs | list[JSON Object **Product**] | List of the product matching the given query (and category) |

**Product** object documentation
| Key | Type | Comments & notes |
| - | - | - |
| id | str | Internally given product id that k-rauta.ee uses |
| title | str | Name of the product, might include extra details like color, size etc |
| categories(NR) | list[str] | Contains the hierarchy of what categories the product is part of. Multiple fields with different numbers are included |
| url | str | Relative URL to the product on k-rauta.ee |
| image | str | Full link to the product image |
| inStock | bool | true/false value showing whether a product is available |
| measurementUnit | str | Shows what unit the pricing is based on (piece, m2 etc.) |
| minPriceActive | bool | Seems to show whether you can buy an item for the K-rauta client's price |
| priceDefault | float | Default price of the item |
| priceLoyalty | float | Loyalty price for the customer |

#### 400 BAD REQUEST
Response type: application/json
Response example: 
```json
{
    "error": {
        "code": "request_error", 
        "msg": "docs search parameter query_key is required"
    }
}
```

Response documentation
| Key | Type | Comments & notes |
| - | - | - |
| error | JSON object **Error** | N/A |

Object **Error** documentation
| Key | Type | Comments & notes |
| - | - | - |
| code | str | Error type |
| msg | str | Detailed error message |





## Product page fields
There are no API endpoints available to get data for a specific product. To see a product's details, you need to search for a product in k-rauta.ee's search bar, then click on the box that displays the chosen product. That will open a separate page, where HTML will contain subcategory specific information. Thus the data has to be scraped from HTML.

### General product fields documentation
#### Product page - Elektripuur Kinpow Z1J-DD24-13B, 900 W (Elektritrellid)
Method: GET
URL: https://www.k-rauta.ee/p/elektripuur-kinpow-z1j-dd24-13b-900-w/35s2 \
*The product URL will be fetched from the search page API*

Response: [response.html](https://gist.github.com/madiskoivopuu/fef190a38eecf0be6c813d4ce32ad4ce) - used to verify that the query selectors return right values for the product at the time of fetching the site (05/10/2024)
Response HTML fields documentation \
*NOTE: All of the querySelector images were executed on HTML and show the values you would get in code if you used the CSS selector*
| Field | CSS selector for the field | Selector result | Value | Comments & notes |
| - | - | - | - | - |
| Product name | div.product-righter.google-rich-snippet > h1 | One 'h1' element | Elektripuur Kinpow Z1J-DD24-13B, 900 W | This field is already given in the search API response |
| Product price | span.price > span:nth-child(1) | One 'span' element | 35,90 | This field is also covered in the search API, but could be used for the price. |
| Currency | span.price > span:nth-child(2) | One 'span' element | € | Field is covered by the search API. |
| Tables with product specific metadata | .info-table | Multiple 'table' elements | ![image](https://github.com/user-attachments/assets/795c3691-153c-4be5-ad0c-a4afc28445cb) | Field data can't be described with words only, thus its shown in an image. \ The darker color 'tr' elements have style 'group-title-row' in the table are there to group metadata, they can be ignored. Other 'tr' element in the info table has 2 'td' elements, where td[0] is metadata name and td[1] is the value. Metadata |
| Stock locations | .city-block.clearfix > p | Multiple 'p' elements | ![image](https://github.com/user-attachments/assets/aa2c8373-51b1-48a5-9852-99d570278ec6) | All the 'p' elements contain the name of the city where the product is in stock. |
| Product count in location | .stock-stores-widths > tbody > tr > td:nth-child(4) | Multiple 'td' elements | ![image](https://github.com/user-attachments/assets/35e6f758-83c3-4e94-853b-44be4fe1b15e) | All the 'td' elements contain the quantity of products available in a certain shop. If for example, Tartu is at index i has 2tk of this product, we can be sure that city-block[i] corresponds to stock-stores-widths[i] |

**Difference between previous products** \
N/A

#### Product page - Seljakott Stanley STST1-72335, 35 cm x 44 cm x 16 cm, plastik/nailon (Tööriistahoidjad)

Method: GET
URL: https://www.k-rauta.ee/p/seljakott-stanley-stst1-72335-35-cm-x-44-cm-x-16-cm-plastik-nailon/90pc \
*The product URL will be fetched from the search page API*

Response: [response.html](https://gist.github.com/madiskoivopuu/d152e8d417b6f9b14575e9a3589613af) - used to verify that the query selectors return right values for the product at the time of fetching the site (06/10/2024)
Response HTML fields documentation \
*NOTE: All of the querySelector images were executed on HTML and show the values you would get in code if you used the CSS selector*
| Field | CSS selector for the field | Selector result | Value | Comments & notes |
| - | - | - | - | - |
| Product name | div.product-righter.google-rich-snippet > h1 | One 'h1' element | Seljakott Stanley STST1-72335, 35 cm x 44 cm x 16 cm, plastik/nailon | Available in search API response |
| Product price | span.price > span:nth-child(1) | One 'span' element | 69,09 | This field is also covered in the search API, but could be used for the price. |
| Currency | span.price > span:nth-child(2) | One 'span' element | € | Field is covered by the search API. |
| Tables with product specific metadata | .info-table | Multiple 'table' elements | ![image](https://github.com/user-attachments/assets/c28f9b86-1422-4d4e-8664-44e4d2cd4df7) | Same as with the previous product. All the 'td' elements contain the quantity of products available in a certain shop. If for example, Tartu is at index i has 2tk of this product, we can be sure that city-block[i] corresponds to stock-stores-widths[i] |
| Stock locations | - | - | - | For this product, no stock info was available |
| Product count in location | - | - | - | For this product, no product count info was available |



#### Product page - Hüdroisolatsioon betoonile Master Team AQUA STOP, 1 l (Krohvi, betooni hüdroisolatsiooni vedelikud)

Method: GET
URL: https://www.k-rauta.ee/p/hudroisolatsioon-betoonile-master-team-aqua-stop-1-l/cbvr \
*The product URL will be fetched from the search page API*

Response: [response.html](https://gist.github.com/madiskoivopuu/13a589028657cc9ae541d1aec57a75ad) - used to verify that the query selectors return right values for the product at the time of fetching the site (06/10/2024)
Response HTML fields documentation \
*NOTE: All of the querySelector images were executed on HTML and show the values you would get in code if you used the CSS selector*
| Field | CSS selector for the field | Selector result | Value | Comments & notes |
| - | - | - | - | - |
| Product name | div.product-righter.google-rich-snippet > h1 | One 'h1' element | Hüdroisolatsioon betoonile Master Team AQUA STOP | Available in search API response |
| Product price | span.price > span:nth-child(1) | One 'span' element | 6,99 | This field is also covered in the search API, but could be used for the price. |
| Currency | span.price > span:nth-child(2) | One 'span' element | € | Field is covered by the search API. |
| Tables with product specific metadata | .info-table | Multiple 'table' elements | ![image](https://github.com/user-attachments/assets/49b8232a-3727-4a57-98d5-dcd968af7633) | Same as with the previous product. All the 'td' elements contain the quantity of products available in a certain shop. If for example, Tartu is at index i has 2tk of this product, we can be sure that city-block[i] corresponds to stock-stores-widths[i] |
| Stock locations | - | - | - | For this product, no stock info was available |
| Product count in location | - | - | - | For this product, no product count info was available |

#### Conclusion - common fields
Product name, price and the currency can all be gotten from search API. They were included in case the search API stops providing some of those values.

Table that contains more product specific information was available for every product. For example, it would contain information about the tuple (length, height, width), product type (a building material had OSB and OSB-3), temperature for product use. What needs to be done is that for every product category, there is a function that checks through the table, finds the metadata fields that the customer wanted (listed [here](https://onedrive.live.com/edit?id=F086FC220E21604E!257955&resid=F086FC220E21604E!257955&ithint=file%2cxlsx&authkey=!ABVl7IQHT53C4Rs&wdo=2&cid=f086fc220e21604e) ) and puts them into a dictionary for easier access for back- and front-end, so that instead of having to run the query selector for the HTML page, a simple dictionary get method could be used.

Stock info was not common for all products, even though that was the initial expectation. Not having stock info does not mean that the product is out of stock though.
