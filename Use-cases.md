(At the end of iteration 4 the numbering of use cases was slightly modified so that the use case representing category-only search (was created according to customer feedback in very late stage) became the 2nd usecase instead of 4th as it's more of a core use case and the location and category-specific filtering became respectively 3th and 4th UC-s and extensions of use cases 1 and 2 which logically makes more sense)
## Use case 1 - (Customer finally decided that it will remain)
|UC-1|Item Search by keyword ||
|---|---|---|
|Related Requirements|[FR1](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr1-must-have-as-a-user-i-want-to-use-search-by-keyword-functionality-so-that-in-case-i-am-unsure-which-category-i-am-looking-for-but-know-the-keyword-i-can-still-perform-a-search-link-to-design), [FR2](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr2-must-have-as-a-user-i-want-to-view-relevant-info-about-the-search-results-such-as-price-availability-and-location-so-i-can-make-an-informed-decision-about-my-purchase-link-to-design), [FR25](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr25-could-have-as-a-user-i-want-the-search-functionality-to-return-both-specific-products-and-their-associated-categories-enabling-me-to-efficiently-locate-either-individual-products-or-explore-relevant-categories-based-on-my-search-criteria), [FR8](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr8-must-have-as-a-user-i-want-to-access-a-comprehensive-list-of-available-building-materials-stores-or-as-complete-as-possible-so-that-i-can-find-all-relvant-information-and-deals-directly-on-ematerjalee-without-needing-to-visit-individual-store-websites-manually-ensuring-i-dont-miss-out-any-good-offers-the-list-should-include-the-following-stores), [FR-10](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr10-must-have-as-a-user-i-want-the-search-results-to-by-default-be-displayed-sorted-by-price-ascending-so-i-can-easily-find-the-cheapest-products) [NFR1](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr1-must-have-as-a-user-i-want-it-to-take-less-than-8-clicks-to-search-for-a-product-so-that-it-doesnt-take-too-much-effort), [NFR2](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr2-must-have-as-a-user-i-want-the-platform-to-always-display-up-to-date-information-that-is-not-older-than-the-moment-when-search-button-was-clicked-regarding-prices-and-availability-to-avoid-confusion-with-outdated-data), [NFR5](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr5-should-have-as-a-user-i-want-the-search-results-to-be-returned-in-less-than-30-seconds-to-ensure-a-fast-and-responsive-experience), [FR15](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#fr15-could-have-as-a-user-i-want-the-search-engine-to-recommend-products-based-on-my-search-so-i-can-easily-find-what-im-looking-for-uc-2), [FR16](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#fr16-must-have-as-a-user-i-want-to-view-for-each-product-the-store-product-name-price-unit-picture-availability-and-link-to-product-so-that-i-have-quick-overview-of-most-important-but-dont-get-overwhelmed-by-lots-of-specific-details-uc-1-uc-2-uc-3), [NFR6](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr6-could-have-as-a-user-i-want-the-application-to-have-mobile-friendly-version-so-that-i-can-use-the-application-conveniently-on-the-go-while-driving-around-the-city-looking-for-building-materials), [NFR7](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr7-could-have-as-a-visitor-i-want-system-feedback-about-product-fetching-being-in-progress-so-that-it-gives-an-impression-that-the-application-is-working-and-not-frozen)  |
|Initiating Actor|Website User|
|Actor's Goal|To view available products based on a search query|
|Participating Actors|Website User|
|Preconditions|The user has opened his web browser<br> The user has navigated to the website ematerjal.ee|
|Postconditions|The user has a list of products with product info |
|Flow of Events for Main Success Scenario, see [figma design](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/Wireframe#iteration-3-design-after-adding-location-functionality-and-complete-list-of-categories) for visual overview of UI functionalities|
|->|User|The user clicks on the search bar|
|<-|System|The system highlights the search bar indicating the user's ability to type in a search|
|->|User|The user types a query into the search bar|
|->|User|The user click the 'Search' button|
|<-|System|While fetching products the system provides feedback about the search being in progress|
|<-|System|The system displays a list of items that match the query with relevant information sorted by price ascending|
|Alternative scenarios|
|->|User|The user clicks on the search bar|
|<-|System|The system highlights the search bar indicating the user's ability to type in a search|
|->|User|The user types a query into the search bar for which there are no matches|
|->|User|The user click the 'Search' button|
|<-|System|While fetching products the system provides feedback about the search being in progress|
|<-|System|The System displays a blank page|


### **Testing of UC-1**
  
The customer searches for "kipsplaat" (or any other keyword) on e-materjal.ee to view information about it.

---

#### **Success End Condition:**
- The system displays a list of available "kipsplaat" (any other keyword) items, sorted by price (ascending).

#### **Failure End Condition:**
- No items are displayed if no products match the search query.

---

### **Main Success Scenario:**

1. **Customer:** Enters a search query for kipsplaat (or any other keyword).
2. **System:** Highlights the search bar and allows typing.
3. **Customer:** Types the query "kipsplaat" (or any other keyword) into the search bar.
4. **Customer:** Clicks the 'Search' button.
5. **System:** Retrieves and displays a list of matching kipsplaat products, sorted by price in ascending order.

---

### **Extensions:**

- **2a.** No stock available for the selected query (e.g., no product with name "kipsplaat" (any other selected keyword) available).
  - **2a1.** System displays an empty page.
  
- **2b.** Error in retrieving data.
  - **2b1.** System displays an error message indicating that product data cannot be retrieved.

## Use case 2 (NEW, since iteration 3, in iteration 4 renamed as UC2 to have more logical use cases sequence)
|UC-4|Search only by category ||
|---|---|---|
|Related Requirements|[FR26](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr25-new-in-iteration-3--must-have--as-a-user-i-want-to-search-only-by-selecting-a-category-without-inserting-a-search-keyword-so-that-i-can-quickly-see-all-the-products-in-a-specific-category-link-to-design-uc-4) [FR4](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr4-must-have-as-a-user-i-want-to-be-able-to-select-a-product-category-so-that-the-search-results-are-filtered-to-display-only-products-within-the-selected-category-allowing-me-to-find-relevant-products-more-efficiently-link-to-design), [FR5](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr5-must-have-as-a-user-i-want-to-have-different-filters-for-different-product-categories-so-i-can-easily-narrow-down-my-search-link-to-design), [FR6](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr6-must-have-as-a-user-i-want-to-filter-the-search-results-by-the-number-of-units-available-eg-10-drywall-sheets-so-that-i-can-confirm-the-shop-has-enough-stock-for-my-current-project-needs-link-to-design), [FR7](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr7-must-have-as-a-user-i-want-to-filter-the-search-results-by-location-so-that-i-can-choose-a-store-close-to-my-project-site-and-reduce-travel-time), [FR9](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr9-must-have-as-a-user-i-want-to-browse-and-select-products-from-listed-categories-eg-drywall-insulation-paint-so-that-i-can-quickly-find-and-finalize-the-selection-of-products-relevant-to-my-renovation-project-link-to-design), [FR24](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr24-must-have-as-a-user-i-want-the-categories-to-be-divided-into-subcategories-so-that-i-can-look-for-both-more-general-or-specific-set-of-products-link-to-design), [FR8](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr8-must-have-as-a-user-i-want-to-access-a-comprehensive-list-of-available-building-materials-stores-or-as-complete-as-possible-so-that-i-can-find-all-relvant-information-and-deals-directly-on-ematerjalee-without-needing-to-visit-individual-store-websites-manually-ensuring-i-dont-miss-out-any-good-offers-the-list-should-include-the-following-stores), [FR2](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr2-must-have-as-a-user-i-want-to-view-relevant-info-about-the-search-results-such-as-price-availability-and-location-so-i-can-make-an-informed-decision-about-my-purchase-link-to-design), [FR3](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr3-must-have-as-a-user-i-want-to-visit-the-sellers-website-directly-from-the-displayed-product-so-i-can-complete-my-purchase-easily-link-to-design), [FR-10](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr10-must-have-as-a-user-i-want-the-search-results-to-by-default-be-displayed-sorted-by-price-ascending-so-i-can-easily-find-the-cheapest-products), [FR21](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr21-must-have-as-a-visitor-i-want-to-have-the-option-to-navigate-directly-to-the-product-sellers-website-allowing-me-to-conveniently-purchase-the-selected-product-directly-from-the-seller-and-not-having-to-navigate-there-myself), [FR3](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#fr3-must-have-as-a-user-i-want-to-visit-the-sellers-website-directly-from-the-displayed-product-so-i-can-complete-my-purchase-easily-link-to-design-uc-2), [NFR1](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr1-must-have-as-a-user-i-want-it-to-take-less-than-8-clicks-to-search-for-a-product-so-that-it-doesnt-take-too-much-effort), [NFR2](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr2-must-have-as-a-user-i-want-the-platform-to-always-display-up-to-date-information-that-is-not-older-than-the-moment-when-search-button-was-clicked-regarding-prices-and-availability-to-avoid-confusion-with-outdated-data), [NFR5](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr5-should-have-as-a-user-i-want-the-search-results-to-be-returned-in-less-than-30-seconds-to-ensure-a-fast-and-responsive-experience), [FR15](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#fr15-could-have-as-a-user-i-want-the-search-engine-to-recommend-products-based-on-my-search-so-i-can-easily-find-what-im-looking-for-uc-2), [FR16](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#fr16-must-have-as-a-user-i-want-to-view-for-each-product-the-store-product-name-price-unit-picture-availability-and-link-to-product-so-that-i-have-quick-overview-of-most-important-but-dont-get-overwhelmed-by-lots-of-specific-details-uc-1-uc-2-uc-3), [NFR6](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr6-could-have-as-a-user-i-want-the-application-to-have-mobile-friendly-version-so-that-i-can-use-the-application-conveniently-on-the-go-while-driving-around-the-city-looking-for-building-materials), [NFR7](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr7-could-have-as-a-visitor-i-want-system-feedback-about-product-fetching-being-in-progress-so-that-it-gives-an-impression-that-the-application-is-working-and-not-frozen) |
|Initiating Actor|Website User|
|Actor's Goal|To find a specific product by using categories and filters|
|Participating Actors|Website User|
|Preconditions|The user has opened his web browser<br> The user has navigated to the website ematerjal.ee|
|Postconditions|The user has found a suitable product and has been redirected to the sellers website|
|Flow of Events for Main Success Scenario, see [figma design](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/Wireframe#iteration-3-design-after-adding-location-functionality-and-complete-list-of-categories) for visual overview of UI functionalities|
|->|User|Selects a category from a list on the website|
|<-|System|While fetching products the system provides feedback about the search being in progress|
|<-|System|Shows a list of all available products in given category sorted by price ascending|
|<-|System|Shows a list of available filters for given product|
|->|User|Clicks on a button next to his desired product|
|<-|System|Redirects the user to the sellers website|
|Alternative scenarios|
| -> | User | Selects a category from a list on the website. |
| <- | System | Shows a list of all available products in the given category sorted by price ascending. |
|<-|System|The System displays a blank page|

### **Testing of Use Case 2:**

The customer navigates through e-materjal.ee using categories to find a specific product. Once found, the customer is redirected to the seller's website for potential purchase.

---

#### **Success End Condition:**

- The system displays a list of products that match the selected category.
- The customer is successfully redirected to the seller's website.

#### **Failure End Condition:**

- No products are displayed if no matches are found for the selected category.
- The system fails to redirect the user to the seller's website.

---

### **Main Success Scenario:**

1. **Customer:** Selects a category from a list on the website.
2. **System:** Shows a list of all available products in the given category.
3. **System:** Displays a list of available filters for the products in the selected category.
4. **System:** Shows a list of products that match both the category and the selected filters.
5. **Customer:** Clicks on a button next to the desired product.
6. **System:** Redirects the customer to the seller’s website.

---

### **Extensions:**

- **2a.** No products available in the selected category.
  - **2a1.** Empty search results list is displayed.

- **3a.** No products match the selected category and filter combination.
  - **3a1.** Empty search results list is displayed.


### **Notes**
- Check that all categories that should be according to customer input are present in categories list and are functional




## Use case 3 (extend UC 1 and 2)
|UC-3|Find product that has suitable quantity in suitable location||
|---|---|---|
|Related Requirements|[FR6](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr6-must-have-as-a-user-i-want-to-filter-the-search-results-by-the-number-of-units-available-eg-10-drywall-sheets-so-that-i-can-confirm-the-shop-has-enough-stock-for-my-current-project-needs-link-to-design) [FR7](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr7-must-have-as-a-user-i-want-to-filter-the-search-results-by-location-so-that-i-can-choose-a-store-close-to-my-project-site-and-reduce-travel-time) [FR2](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr2-must-have-as-a-user-i-want-to-view-relevant-info-about-the-search-results-such-as-price-availability-and-location-so-i-can-make-an-informed-decision-about-my-purchase-link-to-design) [FR11](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr11-should-have-as-a-user-i-want-to-sort-search-results-based-on-location-so-i-can-find-products-closest-to-me) [FR12](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr12-should-have-as-a-user-i-want-to-sort-search-results-based-on-availability-so-i-can-find-readily-available-products), [FR8](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr8-must-have-as-a-user-i-want-to-access-a-comprehensive-list-of-available-building-materials-stores-or-as-complete-as-possible-so-that-i-can-find-all-relvant-information-and-deals-directly-on-ematerjalee-without-needing-to-visit-individual-store-websites-manually-ensuring-i-dont-miss-out-any-good-offers-the-list-should-include-the-following-stores), [FR2](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr2-must-have-as-a-user-i-want-to-view-relevant-info-about-the-search-results-such-as-price-availability-and-location-so-i-can-make-an-informed-decision-about-my-purchase-link-to-design), [FR10](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr10-must-have-as-a-user-i-want-the-search-results-to-by-default-be-displayed-sorted-by-price-ascending-so-i-can-easily-find-the-cheapest-products), [NFR1](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr1-must-have-as-a-user-i-want-it-to-take-less-than-8-clicks-to-search-for-a-product-so-that-it-doesnt-take-too-much-effort), [NFR2](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr2-must-have-as-a-user-i-want-the-platform-to-always-display-up-to-date-information-that-is-not-older-than-the-moment-when-search-button-was-clicked-regarding-prices-and-availability-to-avoid-confusion-with-outdated-data), [NFR5](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr5-should-have-as-a-user-i-want-the-search-results-to-be-returned-in-less-than-30-seconds-to-ensure-a-fast-and-responsive-experience), [FR15](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#fr15-could-have-as-a-user-i-want-the-search-engine-to-recommend-products-based-on-my-search-so-i-can-easily-find-what-im-looking-for-uc-2), [FR13](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#fr13-must-have-as-a-user-i-want-to-view-all-the-locations-and-their-corresponding-stock-amounts-so-that-i-can-decide-between-different-available-locations-which-suits-me-best), [FR16](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#fr16-must-have-as-a-user-i-want-to-view-for-each-product-the-store-product-name-price-unit-picture-availability-and-link-to-product-so-that-i-have-quick-overview-of-most-important-but-dont-get-overwhelmed-by-lots-of-specific-details-uc-1-uc-2-uc-3), [NFR6](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr6-could-have-as-a-user-i-want-the-application-to-have-mobile-friendly-version-so-that-i-can-use-the-application-conveniently-on-the-go-while-driving-around-the-city-looking-for-building-materials), [NFR7](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr7-could-have-as-a-visitor-i-want-system-feedback-about-product-fetching-being-in-progress-so-that-it-gives-an-impression-that-the-application-is-working-and-not-frozen), [FR19](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#fr19-could-have-as-a-user-i-want-to-be-redirected-to-a-map-showing-location-of-store-after-clicking-a-button-next-to-a-store-in-dropdown-with-locations-where-the-product-is-available-so-that-i-dont-have-to-spend-extra-time-on-searching-for-the-exact-location-of-a-store-uc-3)  |
|Initiating Actor|Website User|
|Actor's Goal|To find a specific product in specific location where suitable amount is available|
|Participating Actors|Website User|
|Preconditions|The user has opened his web browser<br> The user has navigated to the website ematerjal.ee|
|Postconditions|The user has found a suitable product and has found information about store locations where the product is available and respective quantities|
|Flow of Events for Main Success Scenario, see [figma design](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/Wireframe#iteration-3-design-after-adding-location-functionality-and-complete-list-of-categories) for visual overview of UI functionalities|
|->|User|The user clicks on the search bar|
|<-|System|The system highlights the search bar indicating the user's ability to type in a search|
|->|User|The user types a query into the search bar|
|->|User|(OPTIONAL) Chooses a location filter to find his product in desired location(s)|
|->|User|The user click the 'Search' button|
|<-|System|While fetching products the system provides feedback about the search being in progress|
|<-|System|The system displays a list of items that match the query with relevant information (price, availability) sorted by price ascending|
|->|User|The user clicks the button for availability |
|<-|System|The system opens a drop-down with list of stores in which the product is available together with available quantity in that specific store |
|->|User|The user clicks on the button near suitable store |
|<-|System|The system opens a google maps page showing location of the store |
|Alternative scenarios|
|->|User|The user clicks on the search bar|
|<-|System|The system highlights the search bar indicating the user's ability to type in a search|
|->|User|The user types a query into the search bar|
|->|User|(OPTIONAL) Chooses a location filter to find his product in desired location(s)|
|->|User|The user click the 'Search' button|
|<-|System|While fetching products the system provides feedback about the search being in progress|
|<-|System|The system displays a list of items that match the query with relevant information (price, availability) sorted by price ascending|
|->|User|The user click the button for availability |
|<-|System|The system opens a drop-down with text "info puudub" (no information) |


### **Testing of Use Case 3:**

The customer searches for a product "kipsplaat" on e-materjal.ee and checks its availability in different stores, along with the respective quantities.

---

#### **Success End Condition:**
- The system displays a list of stores where the selected product is available, along with the available quantity in each store.

#### **Failure End Condition:**
- No availability information is displayed if there are no products matching the query or if availability data is not retrievable.

---

### **Main Success Scenario:**

1. **Customer:** Clicks on the search bar.
2. **System:** Highlights the search bar to indicate it is ready for input.
3. **Customer:** Types a query "kipsplaat" into the search bar.
4. **Customer:** Clicks the 'Search' button.
5. **System:** Displays a list of items that match the search query, with information such as price and availability, sorted by price in ascending order.
6. **Customer:** Clicks the button for checking availability of a specific product.
7. **System:** Displays a drop-down with a list of stores where the product is available, along with the respective quantities available at each store.
8. **Customer:** Clicks the button for seeing location of a store on map
9. **System:** Opens a new tab with google maps showing the location of a store
---

### **Extensions:**

- **6a.** No availability information for the selected product.
  - **6a1.** The system displays a message: "info puudub" (no information)

- **7a.** Error in retrieving availability data.
  - **7a1.** The system displays a message: "info puudub" (no information)

---

### **Notes**
- Check that all locations that should be according to stores' websites are present in product's details
- Check that complete list of cities are shown in category filter list, they are functional


## Use case 4 (Extends UC 2)
|UC-2|Apply category specific filters||
|---|---|---|
|Related Requirements|[FR4](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr4-must-have-as-a-user-i-want-to-be-able-to-select-a-product-category-so-that-the-search-results-are-filtered-to-display-only-products-within-the-selected-category-allowing-me-to-find-relevant-products-more-efficiently-link-to-design), [FR5](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr5-must-have-as-a-user-i-want-to-have-different-filters-for-different-product-categories-so-i-can-easily-narrow-down-my-search-link-to-design), [FR6](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr6-must-have-as-a-user-i-want-to-filter-the-search-results-by-the-number-of-units-available-eg-10-drywall-sheets-so-that-i-can-confirm-the-shop-has-enough-stock-for-my-current-project-needs-link-to-design), [FR7](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr7-must-have-as-a-user-i-want-to-filter-the-search-results-by-location-so-that-i-can-choose-a-store-close-to-my-project-site-and-reduce-travel-time), [FR9](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr9-must-have-as-a-user-i-want-to-browse-and-select-products-from-listed-categories-eg-drywall-insulation-paint-so-that-i-can-quickly-find-and-finalize-the-selection-of-products-relevant-to-my-renovation-project-link-to-design), [FR24](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr24-must-have-as-a-user-i-want-the-categories-to-be-divided-into-subcategories-so-that-i-can-look-for-both-more-general-or-specific-set-of-products-link-to-design), [FR8](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr8-must-have-as-a-user-i-want-to-access-a-comprehensive-list-of-available-building-materials-stores-or-as-complete-as-possible-so-that-i-can-find-all-relvant-information-and-deals-directly-on-ematerjalee-without-needing-to-visit-individual-store-websites-manually-ensuring-i-dont-miss-out-any-good-offers-the-list-should-include-the-following-stores), [FR2](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr2-must-have-as-a-user-i-want-to-view-relevant-info-about-the-search-results-such-as-price-availability-and-location-so-i-can-make-an-informed-decision-about-my-purchase-link-to-design), [FR3](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr3-must-have-as-a-user-i-want-to-visit-the-sellers-website-directly-from-the-displayed-product-so-i-can-complete-my-purchase-easily-link-to-design), [FR-10](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr10-must-have-as-a-user-i-want-the-search-results-to-by-default-be-displayed-sorted-by-price-ascending-so-i-can-easily-find-the-cheapest-products), [FR21](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories#fr21-must-have-as-a-visitor-i-want-to-have-the-option-to-navigate-directly-to-the-product-sellers-website-allowing-me-to-conveniently-purchase-the-selected-product-directly-from-the-seller-and-not-having-to-navigate-there-myself), [FR3](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#fr3-must-have-as-a-user-i-want-to-visit-the-sellers-website-directly-from-the-displayed-product-so-i-can-complete-my-purchase-easily-link-to-design-uc-2), [NFR1](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr1-must-have-as-a-user-i-want-it-to-take-less-than-8-clicks-to-search-for-a-product-so-that-it-doesnt-take-too-much-effort), [NFR2](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr2-must-have-as-a-user-i-want-the-platform-to-always-display-up-to-date-information-that-is-not-older-than-the-moment-when-search-button-was-clicked-regarding-prices-and-availability-to-avoid-confusion-with-outdated-data), [NFR5](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr5-should-have-as-a-user-i-want-the-search-results-to-be-returned-in-less-than-30-seconds-to-ensure-a-fast-and-responsive-experience), [FR15](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#fr15-could-have-as-a-user-i-want-the-search-engine-to-recommend-products-based-on-my-search-so-i-can-easily-find-what-im-looking-for-uc-2), [FR16](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#fr16-must-have-as-a-user-i-want-to-view-for-each-product-the-store-product-name-price-unit-picture-availability-and-link-to-product-so-that-i-have-quick-overview-of-most-important-but-dont-get-overwhelmed-by-lots-of-specific-details-uc-1-uc-2-uc-3), [NFR6](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr6-could-have-as-a-user-i-want-the-application-to-have-mobile-friendly-version-so-that-i-can-use-the-application-conveniently-on-the-go-while-driving-around-the-city-looking-for-building-materials), [NFR7](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/User-Stories/_edit#nfr7-could-have-as-a-visitor-i-want-system-feedback-about-product-fetching-being-in-progress-so-that-it-gives-an-impression-that-the-application-is-working-and-not-frozen) |
|Initiating Actor|Website User|
|Actor's Goal|To find a specific product by using categories and filters|
|Participating Actors|Website User|
|Preconditions|The user has opened his web browser<br> The user has navigated to the website ematerjal.ee|
|Postconditions|The user has found a suitable product and has been redirected to the sellers website|
|Flow of Events for Main Success Scenario, see [figma design](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/Wireframe#iteration-3-design-after-adding-location-functionality-and-complete-list-of-categories) for visual overview of UI functionalities|
|->|User|Selects a category from a list on the website|
|<-|System|Shows a list of available filters for given category|
|->|User|The user clicks on the search bar|
|<-|System|The system highlights the search bar indicating the user's ability to type in a search|
|->|User|The user types a query into the search bar|
|->|User|Chooses a set of category specific filters to find his desired product|
|<-|System|Shows a list of all the products that match the filters|
|->|User|Clicks on a button next to his desired product|
|<-|System|Redirects the user to the sellers website|
|Alternative scenarios|
| -> | User | Selects a category from a list on the website. |
|->|User|The user clicks on the search bar|
|<-|System|The system highlights the search bar indicating the user's ability to type in a search|
|->|User|The user types a query into the search bar for which there are no matches|
| <- | System | Shows a list of available filters for the given product. |
| -> | User | Chooses a set of filters to find their desired product. |
| -> |User|The user click the 'Search' button|
| <- | System | Shows a list of all available products corresponding to filters sorted by price ascending. |
| <- |System|The System displays a blank page|

### **Testing of Use Case 2:**

The customer navigates through e-materjal.ee using categories and filters to find a specific product. Once found, the customer is redirected to the seller's website for potential purchase.

---

#### **Success End Condition:**

- The system displays a list of products that match the selected category and filters.
- The customer is successfully redirected to the seller's website.

#### **Failure End Condition:**

- No products are displayed if no matches are found for the selected category and filters.
- The system fails to redirect the user to the seller's website.

---

### **Main Success Scenario:**

1. **Customer:** Selects a category from a list that shows all the available categories on the website.
2. **System:** Shows a list of all available products in the given category.
3. **System:** Displays a list of available filters for the products in the selected category.
4. **Customer:** Chooses a set of filters and a keyword to refine the product search.
5. **System:** Shows a list of products that match both the category and the selected filters.
6. **Customer:** Clicks on a button next to the desired product.
7. **System:** Redirects the customer to the seller’s website.

---

### **Extensions:**

- **2a.** No products available in the selected category.
- **2a1.** Empty search results list is displayed.

- **3a.** No products match the selected category and filter combination.
  - **3a1.** Empty search results list is displayed.

### **Notes**
- Regression test that all intended categories are available in list and functional.
