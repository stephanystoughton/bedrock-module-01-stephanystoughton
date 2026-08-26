test-plan.md. 

A1  
test-plan.md. 

TimberCrate Outfitters — Basic Quality Audit Test Plan

Prepared by: Stephany Stoughton  
Role: Junior QA Analyst, Bedrock  
Test Target: Demoblaze E-Commerce Demo  
Engagement: One-Week Basic Quality Audit  
Testing Period: August 17–21, 2026  
Testing Approach: Manual, Black-Box Web Application Testing

⸻

1\. Engagement Overview

TimberCrate Outfitters is a small outdoor-gear startup preparing for a Series A funding process. Bedrock has been engaged to conduct a one-week basic quality audit of the company’s customer-facing storefront.

As the Junior QA Analyst assigned to this engagement, my responsibility is to evaluate the storefront’s primary customer workflows, identify reproducible defects, document testing results, and highlight quality risks that could negatively affect the customer experience.

For this engagement, the Demoblaze e-commerce demo application is being used as the test environment representing the TimberCrate storefront.

⸻

2\. Scope: In and Out

In Scope

Testing will focus on the primary customer-facing functionality of the web storefront, including:

Product browsing and navigation  
Product category filtering  
Product detail pages  
Shopping cart functionality  
Adding products to the cart  
Removing products from the cart  
Cart total calculations  
User registration  
User login and logout  
Checkout / Place Order workflow  
Form validation  
User-facing confirmation and error messages  
Basic usability observations encountered during functional testing

Out of Scope

The following areas are outside the scope of this engagement:

Real payment processing  
External payment-provider integration testing  
Administrative functionality  
Backend and database testing  
Source-code testing  
API testing  
Native mobile applications  
Automated testing  
Performance and load testing  
Formal accessibility testing  
Penetration and security testing  
Production environment testing

Testing is limited to functionality available to a normal customer through the provided web interface.

⸻

3\. Test Method

Testing will be performed manually using a black-box approach because no source code or internal implementation details are available for this engagement.

The audit will primarily focus on functional testing to determine whether customer-facing features behave according to expected user workflows. Limited non-functional observations may also be recorded when obvious usability issues are encountered during testing.

All formal test execution will be manual. Automated testing is outside the scope of this engagement.

The following testing approaches will be used:

Smoke Testing: A basic smoke test will confirm that critical storefront functionality is available before detailed testing begins. This includes confirming that the application loads, products can be viewed, and primary navigation is accessible.

Sanity Testing: Focused checks will be performed on individual features and workflows to determine whether specific functionality behaves as expected.

Regression-Oriented Testing: Related functionality may be rechecked after unexpected behavior or defects are identified to determine whether other areas of the storefront are affected.

Exploratory Testing: In addition to predefined test cases, exploratory testing will be used to investigate edge cases, validation behavior, unexpected user actions, and potential defects that may not be identified through scripted testing alone.

Testing will be conducted through the customer-facing web interface using Google Chrome and browser DevTools when additional information is useful for investigating unexpected behavior.

⸻

4\. Test Data

Only fictional and non-sensitive test data will be used during this engagement.

Test data may include:

Unique fictional usernames for account-registration testing  
Valid and invalid username/password combinations  
Empty username and password fields  
Products from different available categories  
Single-product and multiple-product cart configurations  
Fictional customer information for checkout  
Empty and invalid form inputs where appropriate  
Fictional payment information for the demonstration checkout workflow

Example checkout data:

Name: Jordan Test  
Country: United States  
City: Boulder  
Credit Card: 4111111111111111  
Month: 12  
Year: 2028

No real customer information, personal financial information, or production payment credentials will be used.

Because the test environment uses a demonstration checkout workflow rather than a production payment processor, payment testing will focus on visible application behavior, field validation, confirmation behavior, and completion of the customer workflow.

⸻

5\. Schedule

The engagement is planned as a one-week quality audit.

Day 1: Review the engagement requirements, become familiar with the test environment, define the testing scope, and prepare the test plan.

Days 2–3: Design and execute manual test cases, record test results, and perform exploratory testing of the primary customer workflows.

Day 4: Investigate and reproduce identified defects, prepare formal bug reports, and organize supporting evidence.

Day 5: Develop the required AI-assisted test scenarios with full disclosure, review testing results, prepare the client cover memo, and assemble the final deliverable package.

The schedule may be adjusted based on application availability, defects discovered during testing, or additional investigation required.

⸻

6\. Risks and Assumptions

The test environment is a publicly available demonstration application, so availability and response times may vary.  
Testing assumes that the provided environment remains accessible throughout the engagement.  
Testing is limited to customer-facing functionality available through the browser; no administrative access, source code, backend systems, or internal documentation is available.  
Real payment-processing behavior cannot be evaluated because the application uses a demonstration checkout workflow.  
Because this is a shared demo environment, activity from other users may occasionally affect test consistency.  
Findings will be based on behavior observed in the provided test environment during the engagement period.

⸻

7\. Deliverables Summary

At the conclusion of the engagement, TimberCrate Outfitters will receive a basic quality audit package containing this test plan, 10 manually designed test cases, three formal bug reports documenting reproducible defects, five additional test scenarios developed with AI assistance and full disclosure, and a short client cover memo summarizing the engagement and its findings.

Together, these deliverables will document the testing approach, test coverage, observed application behavior, identified defects, and overall quality findings from the engagement.

⸻

AI Usage Disclosure

AI assistance was used in the preparation of this test plan to support document organization, wording, test-planning structure, and QA terminology. The tester reviewed the content for relevance to the assigned engagement and test environment.

AI assistance will be disclosed wherever it contributes to required project deliverables. Test execution results and reported defects will be based on behavior observed in the actual test environment and will not be fabricated by AI.  
