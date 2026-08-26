**Quality Audit Cover Memo**  
**AI Use Disclosure: This engagement used ChatGPT as an AI assistance tool during multiple stages of the project, including document organization, test-case and bug-report structure, Part B brainstorming, and preparation of this cover memo. In Part B, five additional scenarios were generated using a documented prompt, evaluated against the target and existing coverage, and three accepted scenarios were developed into full test cases. AI use throughout the engagement is disclosed in accordance with course requirements.**  
**TO: TimberCrate Outfitters Leadership**  
**FROM: Stephany Stoughton, Junior QA Analyst, Bedrock Quality Labs**  
**DATE: August 25, 2026**  
**RE: Quality Audit Findings, Demoblaze E-Commerce Site**  
**SUMMARY**  
**A one-week quality audit was conducted on the Demoblaze e-commerce site as the test environment representing the TimberCrate Outfitters storefront. The engagement focused on important customer workflows including product browsing, account access, shopping cart behavior, navigation, and checkout. Three defects were documented, with the most significant involving inadequate validation of payment information during checkout.**  
**KEY FINDINGS**  
**High Severity — Invalid payment information can be accepted during checkout. The purchase workflow can proceed with a clearly invalid credit card value, reducing confidence in the reliability of checkout validation.**  
**Medium Severity — Product-image navigation can fail after moving to the next catalog page. A customer clicking a product image may experience unexpected page movement instead of reaching the product details page. The product-name link provides a workaround.**  
**Low Severity — Cart prices do not clearly identify their currency. Numeric prices and totals are displayed without a currency symbol or currency code, which may create uncertainty for customers reviewing purchase costs.**  
**Additional test coverage examined cart persistence during navigation, repeated category switching, and user-session behavior after logout.**  
**WHAT WE DIDN’T COVER**  
**This engagement was a focused one-week manual audit rather than a complete production certification. Performance and load testing, formal accessibility testing, extensive cross-browser and mobile-device coverage, backend security testing, API testing, and real payment processing were outside the project scope. These areas represent remaining risks that should be evaluated separately before a production launch.**  
**RECOMMENDED NEXT STEPS**  
**Strengthen checkout validation so clearly invalid payment information cannot result in a successful purchase confirmation.**  
**Correct product-image navigation and verify consistent behavior across all catalog pages.**  
**Clearly identify the currency used for product prices, cart totals, and checkout information.**  
**Run regression testing after corrections are implemented to confirm that fixes work without disrupting existing functionality.**  
**Expand future testing to include accessibility, mobile devices, additional browsers, performance, security, and production payment processing.**  
**DELIVERABLES ATTACHED**  
**Test plan**  
**10 manual test cases**  
**3 bug reports**  
**5 AI-assisted scenarios with disclosure and evaluation**  
