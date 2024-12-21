# Internal Acceptance Testing Document

## Test Cases

| Test Case ID | Related Requirements | Initial System State/Inputs (Data, Action) | Expected System State/Outputs | Actual Result | Fix? | Result After Fix |
|--------------|-----------------------|--------------------------------------------|--------------------------------|---------------|------|------------------|
| TC-1 | UC1, FR1, FR2, FR25 | Success Scenario Test: Customer searches "kipsplaat" on e-materjal.ee | List of products displayed, all products are relevant to keyword "Kipsplaat", results are sorted by price ascending | Exactly as expected | No need for fix | No need for fix |
| TC-2 | UC-2 FR26 | Success Scenario Test: Customer searches only by category, is shown category filters if the category has them, gets correct results and can redirect to the store | Products matching the category displayed, sorted by price ascending, if clicks on button then the customer is redirected to the store's corresponding product page | Exactly as expected | No need for fix | No need for fix |
| TC-3 | UC3, FR6, FR7, FR10 | Success Scenario Test: Customer finds products by locations | List of products with respective locations and quantities in locations displayed |Exactly as expected | No need to fix | No need to fix |
| TC-4 | UC4, FR4, FR5, FR6, FR7 | Success Scenario Test: Customer selects category "Kipsplaat", Sets specific filters "900x1300" and "900x2000", "Standard", clicks "E-poodi" and is redirected to the store. | Products matching the category, keyword and filters displayed e.g only waterproof plasterboards with measurements 900x1300 or 900x2000 shown. If clicked on "E-poodi" in new tab the exact same product opens in the store page. | Exactly as expected | No need for fix | No need for fix |


