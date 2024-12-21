# Internal Acceptance Testing Document

## Test Cases

| Test Case ID | Related Requirements | Initial System State/Inputs (Data, Action) | Expected System State/Outputs | Actual Result | Fix? | Result After Fix |
|--------------|-----------------------|--------------------------------------------|--------------------------------|---------------|------|------------------|
| TC-1 | UC1, FR1, FR2, FR25 | Success Scenario Test: Customer searches "kipsplaat" on e-materjal.ee | List of products displayed, all products are relevant to keyword "Kipsplaat", results are sorted by price ascending | Exactly as expected | No need for fix | No need for fix |
| TC-1 alternative scenario | UC1, FR1, FR2, FR25 | Alternative Scenario Test: Customer searches "thisProductDoesDefinitelyNotExistInAnyStore" on e-materjal.ee | Empty search results and text "Leitud 0 toodet" is shown | Exactly as expected | No need for fix | No need for fix |
| TC-2 | UC-2 FR26 | Success Scenario Test: Customer searches only by category by selecting category "Ehitusplaadid" -> "Kipsplaat" | Products matching the category displayed, sorted by price ascending | Exactly as expected | No need for fix | No need for fix |
| TC-2 alternative scenario | UC-2 FR26 | Alternative Scenario Test: Customer searches only by category that has no products  | an empty search results list and text "Leitud 0 toodet" is shown | Not testable, all categories currently return something | NA | NA |
| TC-3 | UC3, FR6, FR7, FR10 | Success Scenario Test: Customer applies in location filter the location to be Tartu | List of products that are available in Tartu displayed, if clicked on "Saadavus" it shows for ever result that the specific product is available in Tartu | Exactly as expected | No need to fix | No need to fix |
| TC-3 alternative scenario | UC3, FR6, FR7, FR10 | Alternative Scenario Test: Location and quantity info unavailable for a search result, user selects a product from Espak (espak does not provide location info for any products) | Text "Teadmata" (unknown) is shown when clicking on availability dropdown. |Exactly as expected | No need to fix | No need to fix |
| TC-4 | UC4, FR4, FR5, FR6, FR7 | Success Scenario Test: Customer selects category "Kipsplaat", Sets specific filters "900x1300" and "900x2000", "Standard", clicks "E-poodi" and is redirected to the store. | Products matching the category, keyword and filters displayed e.g only waterproof plasterboards with measurements 900x1300 or 900x2000 shown. If clicked on "E-poodi" in new tab the exact same product opens in the store page. | Exactly as expected | No need for fix | No need for fix |
| TC-4 Alternative scenario | UC4, FR4, FR5, FR6, FR7 | Alternative Scenario Test: Customer selects category "Kipsplaat", Sets specific filters "Põrand" and "15" | No products displayed and text "Leitud 0 toodet" shown because there does not exist any drywall sheets with such parameters | Exactly as expected | No need for fix | No need for fix |


