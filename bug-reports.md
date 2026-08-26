A.3 — Bug Reports  
Bug Report 1  
Title: Product Navigation Fails to Open Product Details When Clicking a Product Image After Using Next  
Environment:  
Operating system and version: macOS  
Browser and version: Google Chrome, current version  
Application URL and observed timestamp: Demoblaze — August 25, 2026, approximately 1:15 PM EDT  
User account state: Anonymous  
Network conditions: Home WiFi, stable connection, no VPN  
Preconditions:  
Demoblaze home page is loaded successfully.  
Product catalog is visible.  
User is not required to be signed in.  
The first page of products has loaded.  
Steps to Reproduce:  
Open the Demoblaze home page.  
Scroll to the bottom of the product catalog.  
Click the Next button.  
Wait for the second page of products to load.  
Locate any product displayed on the second page.  
Click directly on the product image instead of the product name.  
Observe the page behavior.  
Expected Result:  
Clicking a product image should open the corresponding product details page, consistently with the behavior of product images on the first catalog page.  
Actual Result:  
The corresponding product details page does not open. Instead, the page jumps back toward the top of the catalog.  
Severity: Medium  
The defect interferes with normal product navigation and creates inconsistent behavior within the catalog. However, users can still access the product by clicking its product-name link, so the primary shopping flow is not completely blocked.  
Reproducibility: Always when following the documented sequence after navigating with Next.  
Evidence:  
Screenshot of the second product page before clicking the product image, with the browser URL bar visible.  
Screenshot showing the page position after the image is clicked.  
Screen recording showing navigation to the second catalog page, clicking the image, and the unexpected jump.  
Browser console capture during the failed navigation.  
Notes (optional):  
The issue is associated specifically with product-image navigation after using the Next catalog control. Product-name links provide a workaround for accessing the product details page.

⸻

Bug Report 2  
Title: Checkout Accepts Invalid Credit Card Number When Submitting a Purchase  
Environment:  
Operating system and version: macOS  
Browser and version: Google Chrome, current version  
Application URL and observed timestamp: Demoblaze — August 25, 2026, approximately 1:25 PM EDT  
User account state: Anonymous  
Network conditions: Home WiFi, stable connection, no VPN  
Preconditions:  
Demoblaze is loaded successfully.  
At least one product has been added to the shopping cart.  
The Cart page contains the selected product.  
The Place Order checkout form is accessible.  
Steps to Reproduce:  
Open the Demoblaze home page.  
Select a product from the catalog.  
Click Add to cart.  
Navigate to Cart.  
Click Place Order.  
Enter a valid name in the Name field.  
Enter 0 in the Credit card field.  
Complete any additional information needed to proceed.  
Click Purchase.  
Observe the purchase result.  
Expected Result:  
The system should reject an invalid credit card value and prevent the purchase from being completed until a properly formatted and valid-length card number is entered.  
Actual Result:  
The checkout accepts the single-digit credit card value and displays a successful purchase confirmation instead of rejecting the invalid payment information.  
Severity: High  
This defect affects payment-data validation in a core checkout workflow and allows an order to be represented as successfully completed with clearly invalid payment information. The main application remains usable, so the defect does not justify a Critical classification.  
Reproducibility: Always when the checkout is submitted with the documented invalid credit card input.  
Evidence:  
Screenshot of the Place Order form showing 0 entered in the Credit card field.  
Screenshot of the successful purchase confirmation displayed after submitting the invalid value.  
Screen recording showing the complete checkout sequence from cart through successful confirmation.  
Browser console and network captures from the purchase request and response.  
Notes (optional):  
Hypothesis: Client-side and/or server-side validation may not enforce an acceptable credit card format or length. This is a hypothesis only; root-cause investigation would be required to confirm it.

⸻

Bug Report 3  
Title: Cart Prices Display Without Currency Identification When Reviewing Products  
Environment:  
Operating system and version: macOS  
Browser and version: Google Chrome, current version  
Application URL and observed timestamp: Demoblaze — August 25, 2026, approximately 1:35 PM EDT  
User account state: Anonymous  
Network conditions: Home WiFi, stable connection, no VPN  
Preconditions:  
Demoblaze is loaded successfully.  
At least one product is available in the product catalog.  
The shopping cart is initially accessible.  
Steps to Reproduce:  
Open the Demoblaze home page.  
Select any product from the catalog.  
Open the product details page.  
Click Add to cart.  
Navigate to Cart.  
Locate the product price in the cart.  
Review the displayed price and total.  
Observe whether the currency is identified.  
Expected Result:  
The cart should clearly identify the currency associated with product prices and the order total so the user can understand the monetary value of the purchase.  
Actual Result:  
The cart displays numeric prices and totals without a currency symbol or currency code identifying the monetary unit.  
Severity: Low  
The defect reduces clarity in pricing information and can create uncertainty about the currency being charged. However, it does not prevent users from adding products, reviewing the cart, or proceeding to checkout.  
Reproducibility: Always  
Evidence:  
Screenshot of the Cart page showing the product price without a currency symbol or code.  
Screenshot showing the cart total without currency identification.  
Screenshot of the browser URL bar and full cart interface to establish the application and page being tested.  
Notes (optional):  
The issue is primarily a usability and information-clarity defect. Adding a consistent currency symbol or code to individual prices and totals would remove the ambiguity.

