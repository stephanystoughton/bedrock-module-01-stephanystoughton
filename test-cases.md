A2  
[test-cases.md](http://test-cases.md)

TimberCrate Outfitters — Manual Test Cases

Prepared by: Stephany Stoughton  
Role: Junior QA Analyst, Bedrock  
Test Target: Demoblaze E-Commerce Demo  
Application URL: https://www.demoblaze.com/  
Testing Approach: Manual, Black-Box Testing

⸻

Test Case 1

Title: Product Catalog Displays Products when User Selects the Phones Category

Test Type: Functional  
Test Role: Smoke  
Priority: P2

Preconditions:

The Demoblaze application is available.  
The user is on the Demoblaze home page.  
The user does not need to be signed in.

Steps to Reproduce:

Open https://www.demoblaze.com/ in the browser.  
Locate the Categories section on the left side of the home page.  
Click Phones.  
Wait for the product catalog to refresh.  
Observe the products displayed in the catalog.

Expected Result:  
The product catalog should refresh and display products belonging to the Phones category. Each displayed product should include a product name, price, image, and access to its product detail page.

⸻

Test Case 2

Title: Product Detail Displays Product Information when User Opens a Catalog Item

Test Type: Functional  
Test Role: Sanity  
Priority: P2

Preconditions:

The Demoblaze application is available.  
The user is on the home page.  
At least one product is displayed in the product catalog.

Steps to Reproduce:

Open https://www.demoblaze.com/ in the browser.  
Locate Samsung galaxy s6 in the product catalog.  
Click the Samsung galaxy s6 product name.  
Wait for the product detail page to load.  
Observe the product information displayed.

Expected Result:  
The Samsung galaxy s6 product detail page should load and display the correct product name, product image, price, product description, and an Add to cart option.

⸻

Test Case 3

Title: Shopping Cart Adds Product when User Selects Add to Cart from Product Detail

Test Type: Functional  
Test Role: Smoke  
Priority: P1

Preconditions:

The Demoblaze application is available.  
The user is not required to be signed in.  
The Samsung galaxy s6 product is available in the catalog.  
The shopping cart does not already contain the Samsung galaxy s6 from the current test session.

Steps to Reproduce:

Open https://www.demoblaze.com/ in the browser.  
Click Samsung galaxy s6 from the product catalog.  
Wait for the product detail page to load.  
Click Add to cart.  
Acknowledge the confirmation message if one appears.  
Click Cart in the main navigation.  
Observe the contents of the shopping cart.

Expected Result:  
The shopping cart should contain one Samsung galaxy s6 entry with the correct product title and price. The cart total should include the price of the added product.

⸻

Test Case 4

Title: Shopping Cart Removes Product when User Selects Delete

Test Type: Functional  
Test Role: Regression  
Priority: P2

Preconditions:

The Demoblaze application is available.  
The shopping cart contains one Samsung galaxy s6 product.  
The user is on the Cart page.

Steps to Reproduce:

Locate the Samsung galaxy s6 entry in the shopping cart.  
Record the cart total displayed before removing the product.  
Click Delete for the Samsung galaxy s6 entry.  
Wait for the cart to update.  
Observe the product list.  
Observe the updated cart total.

Expected Result:  
The Samsung galaxy s6 should be removed from the shopping cart. The deleted product should no longer appear in the cart, and the cart total should be recalculated so that it no longer includes the removed product’s price.

⸻

Test Case 5

Title: Checkout Completes Purchase when User Provides Valid Order Information

Test Type: Functional  
Test Role: Smoke  
Priority: P1

Preconditions:

The Demoblaze application is available.  
The shopping cart contains at least one product.  
The user is on the Cart page.  
Fictional test payment information is available.

Steps to Reproduce:

Click Place Order on the Cart page.  
Enter Jordan Test in the Name field.  
Enter United States in the Country field.  
Enter Boulder in the City field.  
Enter 4111111111111111 in the Credit card field.  
Enter 12 in the Month field.  
Enter 2028 in the Year field.  
Click Purchase.  
Observe the confirmation displayed after submitting the order.

Expected Result:  
The application should accept the valid order information and complete the demonstration purchase. A purchase confirmation should appear indicating that the order was successful and should display transaction information related to the completed purchase.

⸻

Test Case 6

Title: Checkout Rejects Purchase when Required Order Information Is Missing

Test Type: Functional  
Test Role: Sanity  
Priority: P1

Preconditions:

The Demoblaze application is available.  
The shopping cart contains at least one product.  
The user is on the Cart page.

Steps to Reproduce:

Click Place Order.  
Leave the Name field empty.  
Enter United States in the Country field.  
Enter Boulder in the City field.  
Leave the Credit card field empty.  
Enter 12 in the Month field.  
Enter 2028 in the Year field.  
Click Purchase.  
Observe the application’s response.

Expected Result:  
The purchase should not be completed. The application should notify the user that required information is missing and keep the user in the checkout workflow so the missing required fields can be corrected.

⸻

Test Case 7

Title: User Registration Creates Account when Unique Credentials Are Submitted

Test Type: Functional  
Test Role: Sanity  
Priority: P2

Preconditions:

The Demoblaze application is available.  
The user is on the home page.  
The user is signed out.  
A username that has not previously been registered is available.

Steps to Reproduce:

Click Sign up in the main navigation.  
Enter a unique test username in the Username field.  
Enter BedrockQA2026\! in the Password field.  
Click Sign up.  
Observe the application’s response.

Expected Result:  
The application should accept the unique username and password, create the new user account, and display a clear confirmation that registration was successful.

⸻

Test Case 8

Title: User Session Authenticates Account when Valid Credentials Are Submitted

Test Type: Functional  
Test Role: Smoke  
Priority: P1

Preconditions:

The Demoblaze application is available.  
A valid test account has already been registered.  
The user is currently signed out.  
The user is on the home page.

Steps to Reproduce:

Click Log in in the main navigation.  
Enter the username of the previously registered test account.  
Enter the valid password associated with that account.  
Click Log in.  
Wait for the home page to update.  
Observe the main navigation and account information.

Expected Result:  
The application should authenticate the valid account and establish a signed-in user session. The interface should indicate that the user is logged in, display the authenticated username or welcome message, and provide a Log out option.

⸻

Test Case 9

Title: User Login Rejects Authentication when Incorrect Password Is Submitted

Test Type: Functional  
Test Role: Sanity  
Priority: P2

Preconditions:

The Demoblaze application is available.  
A valid registered test username exists.  
The user is currently signed out.  
The user is on the home page.

Steps to Reproduce:

Click Log in in the main navigation.  
Enter the username of the registered test account.  
Enter IncorrectPassword123\! in the Password field.  
Click Log in.  
Observe the application’s response.  
Observe whether the main navigation changes to a signed-in state.

Expected Result:  
The application should reject the invalid username/password combination and should not establish an authenticated session. The user should remain signed out and receive a clear message indicating that authentication was unsuccessful.

⸻

Test Case 10

Title: Shopping Cart Stores Multiple Units when Same Product Is Added Twice

Test Type: Functional  
Test Role: Exploratory  
Priority: P3

Preconditions:

The Demoblaze application is available.  
The user is on the home page.  
The shopping cart does not contain Samsung galaxy s6 from the current test session.  
The user does not need to be signed in.

Steps to Reproduce:

Click Samsung galaxy s6 from the product catalog.  
Click Add to cart.  
Acknowledge the confirmation message if one appears.  
Navigate back to the Samsung galaxy s6 product detail page if necessary.  
Click Add to cart a second time.  
Acknowledge the confirmation message if one appears.  
Click Cart in the main navigation.  
Observe the Samsung galaxy s6 entries in the cart.  
Observe the cart total.

Expected Result:  
The shopping cart should represent both valid additions of the Samsung galaxy s6 consistently, either as two separate entries or as a quantity of two. The cart total should equal the combined price of both units and should not lose, duplicate beyond the two requested units, or incorrectly calculate either addition.  
