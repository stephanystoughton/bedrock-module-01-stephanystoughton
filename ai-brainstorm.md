Part B — AI-Assisted Brainstorm

B.1 — Prompt Used

AI Tool Used: ChatGPT

Exact Prompt:

You are a senior QA mentor helping a junior tester find gaps in their test plan.

Task: Review the 10 test cases below for a small e-commerce site quality audit. Suggest 5 additional test scenarios I haven’t covered. Each scenario should be one to two sentences. Cover areas, risks, or edge cases that don’t already appear in the existing tests.

Context: I’m a Junior QA Analyst at Bedrock Quality Labs. The client is TimberCrate Outfitters, a small outdoor gear e-commerce startup preparing for a Series A audit. The test target is a public e-commerce demo at demoblaze.com. I have one week and I’m working alone. I want a wider net, not deeper drills on what’s already covered.

Constraints:

Don’t repeat coverage I already have.  
Don’t invent features that aren’t in a small e-commerce site.  
Do not suggest wishlists, subscriptions, or AI recommendations.  
If you’re uncertain whether a feature exists, say so explicitly rather than assuming.  
Each scenario should reference the feature it targets and the risk it addresses.  
Focus on observable user behavior.  
Prioritize scenarios that can realistically be tested manually within the one-week audit.

Output Format: A numbered list of 5 scenarios. After the list, briefly identify which 2 you think are highest priority and why.

My existing 10 test cases:  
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

⸻

B.2 — AI’s Original Output

Cart Persistence: Add a product to the shopping cart, navigate to several other pages, and then return to the cart to verify that the selected product remains there. This targets cart state management and the risk of customers losing products before checkout.  
Duplicate Product Addition: Add the same product to the cart more than once and verify how the cart handles repeated additions. This targets cart quantity behavior and the risk of incorrect order totals or unexpected duplicate entries.  
Checkout Required-Field Validation: Attempt to complete an order while leaving required customer information blank. This targets checkout validation and the risk of incomplete customer or payment information being accepted.  
Category Switching: Move repeatedly between the Phones, Laptops, and Monitors product categories and verify that products from the previously selected category do not remain incorrectly displayed. This targets catalog filtering and the risk of users seeing inaccurate product results.  
Session Behavior After Logout: Sign in, perform normal account activity, log out, and then attempt to access functionality associated with the previous session. This targets session handling and the risk of user-specific state remaining available after logout.

Highest Priority:

Scenarios 3 and 5 are the highest priority. Checkout validation directly affects the integrity of purchase information and successful order processing. Logout and session behavior is also important because improper session termination could expose account-related functionality after a user believes the session has ended.

⸻

B.3 — Evaluation of AI-Generated Scenarios

Scenario 1 — Cart Persistence

VALID and ACCEPTED.

This scenario applies to Demoblaze because users can add a product to the shopping cart, continue browsing the site, and later return to the cart. None of the original 10 test cases specifically verifies whether cart contents remain available after navigating through other areas of the application. The scenario addresses a meaningful e-commerce risk because losing an item during normal browsing could interrupt the purchase process and lead to customer frustration or cart abandonment.

Scenario 2 — Duplicate Product Addition

VALID but ALREADY COVERED.

The scenario is valid for Demoblaze, but it duplicates coverage already provided by Test Case 10, “Shopping Cart Stores Multiple Units when Same Product Is Added Twice.” That existing test already adds the Samsung galaxy s6 twice and verifies that both additions are represented correctly and that the cart total reflects both units. Adding another test for the same behavior would not meaningfully expand the current test coverage.

Scenario 3 — Checkout Required-Field Validation

VALID but ALREADY COVERED.

This is a valid checkout scenario, but the behavior is already covered by Test Case 6, “Checkout Rejects Purchase when Required Order Information Is Missing.” The existing test intentionally leaves the Name and Credit card fields blank and verifies that the purchase should not complete. Because the AI suggestion targets essentially the same risk and workflow, it does not add new coverage.

Scenario 4 — Category Switching

VALID and ACCEPTED.

The original test suite verifies that selecting the Phones category displays phone products, but it does not test repeated switching between all available product categories. This scenario expands the existing catalog coverage by checking transitions among Phones, Laptops, and Monitors and verifying that products from a previously selected category do not remain displayed incorrectly. It therefore addresses a distinct filtering and catalog-refresh risk.

Scenario 5 — Session Behavior After Logout

VALID and ACCEPTED.

The original test suite verifies successful login and unsuccessful authentication, but it does not verify what happens after an authenticated user logs out. Demoblaze provides a Logout function, making this a valid scenario. It addresses the risk that authenticated session information or account state could remain available after the user intentionally ends the session.

⸻

B.4 — Accepted Scenarios Written as Full Test Cases

Test Case 11

Title: Shopping Cart Retains Product when User Navigates Away and Returns

Test Type: Functional  
Test Role: Regression  
Priority: P1

Preconditions:

The Demoblaze application is available.  
The user is on the home page.  
The shopping cart is empty.  
Samsung galaxy s6 is available in the product catalog.

Test Data:

Product: Samsung galaxy s6

Steps to Reproduce:

Open the Demoblaze home page.  
Select Samsung galaxy s6 from the product catalog.  
Click Add to cart.  
Acknowledge the confirmation message.  
Click Home.  
Select the Laptops category.  
Open a laptop product detail page.  
Return to the home page.  
Click Cart.  
Observe the cart contents.

Expected Result:

The Samsung galaxy s6 should remain in the shopping cart after the user navigates through other areas of the site. The product name and price should remain correct, and the cart total should continue to include the product.

⸻

Test Case 12

Title: Product Catalog Displays Correct Products when User Switches Between Categories

Test Type: Functional  
Test Role: Regression  
Priority: P2

Preconditions:

The Demoblaze application is available.  
The user is on the home page.  
The Phones, Laptops, and Monitors category controls are visible.

Test Data:

Categories: Phones, Laptops, Monitors

Steps to Reproduce:

Open the Demoblaze home page.  
Click Phones.  
Observe the displayed products.  
Click Laptops.  
Observe the displayed products.  
Click Monitors.  
Observe the displayed products.  
Click Phones again.  
Observe the final product list.

Expected Result:

Each selected category should display products that belong to that category. Products from a previously selected category should not remain incorrectly displayed after the catalog refreshes.

⸻

Test Case 13

Title: User Session Ends when Signed-In User Selects Logout

Test Type: Functional  
Test Role: Regression  
Priority: P1

Preconditions:

The Demoblaze application is available.  
A valid registered test account exists.  
The user is signed in successfully.

Test Data:

Valid Demoblaze test account credentials

Steps to Reproduce:

Sign in to Demoblaze using a valid test account.  
Verify that the authenticated username or welcome message appears in the navigation area.  
Navigate to another page in the application.  
Click Log out.  
Observe the navigation area.  
Continue navigating through the application.  
Observe whether the previous signed-in state remains visible or active.

Expected Result:

The authenticated session should end after the user selects Logout. The signed-in username or welcome message should no longer appear, the Log in option should become available again, and the application should behave as an anonymous session.

⸻

AI Use Disclosure

ChatGPT was used as an AI assistance tool during this project in accordance with the course authorization allowing AI support throughout the coursework. AI assistance contributed to document organization, QA terminology, test-case structure, bug-report structure, the Part B brainstorming exercise, and preparation of the cover memo.

For Part B specifically, ChatGPT was given a documented prompt using the Role, Task, Context, Constraints, and Output Format structure and generated five additional testing scenarios. The original AI response was preserved without editing. Each suggestion was then evaluated against the existing 10 test cases and the Demoblaze target. Three scenarios were classified as VALID and ACCEPTED, while two were classified as VALID but ALREADY COVERED because they duplicated existing test coverage.

The three accepted scenarios were converted into complete manual test cases using the required Bedrock test-case format. AI use is disclosed here to accurately represent how AI supported the project.  
