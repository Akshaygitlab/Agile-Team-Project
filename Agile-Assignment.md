Agile Assignment: Online Shopping Application
Project Overview

Project Name: Online Shopping Application

Methodology: Agile (Scrum)

Project Description

The objective of this project is to develop an Online Shopping Application where customers can register, log in, search for products, view product details, add products to their shopping cart, place orders, make online payments, and track their orders.

The application will also allow administrators to manage products, inventory, and customer orders.

SET A
1. Stakeholder Identification

Stakeholders are individuals or groups who are involved in the project or affected by the software application.

The following stakeholders are involved in the Online Shopping Application.

S.No	Stakeholder	Role	Responsibilities
1	Customer	End User	Register, log in, search products, add products to cart, place orders, and make payments.
2	Product Owner	Business Representative	Defines business requirements, prioritizes user stories, manages product backlog, and accepts completed features.
3	Business Analyst	Requirement Analyst	Collects requirements, communicates with stakeholders, prepares user stories, and defines acceptance criteria.
4	Scrum Master	Agile Facilitator	Conducts Scrum meetings, removes team obstacles, and ensures Agile processes are followed.
5	Developer	Software Developer	Designs, develops, and implements application functionality based on user stories.
6	QA Tester	Quality Analyst	Tests application functionality, identifies defects, and verifies acceptance criteria.
7	Administrator	System Manager	Manages products, updates product details, monitors orders, and manages customer information.
8	Payment Gateway Provider	External Service Provider	Processes online payments securely and provides payment status.
2. User Story Creation

User stories describe the functionality from the end user's perspective.

The following 10 user stories are created for the Online Shopping Application.

US01 – Customer Registration

As a new customer, I want to register using my personal details so that I can create an account and access the shopping application.

US02 – Customer Login

As a registered customer, I want to log in using my email and password so that I can securely access my account.

US03 – Search Products

As a customer, I want to search for products by name or category so that I can easily find the products I need.

US04 – View Product Details

As a customer, I want to view product details so that I can understand the product before purchasing it.

US05 – Add Products to Cart

As a customer, I want to add products to my shopping cart so that I can purchase multiple products together.

US06 – Place an Order

As a customer, I want to place an order so that I can purchase the products in my shopping cart.

US07 – Online Payment

As a customer, I want to make online payments so that I can complete my purchase securely.

US08 – Track Order

As a customer, I want to track my order status so that I can know when my product will be delivered.

US09 – Manage Products

As an administrator, I want to add, update, and delete products so that I can maintain the product catalogue.

US10 – Manage Inventory

As an administrator, I want to manage product inventory so that customers can purchase only available products.

SET B
1. Acceptance Criteria (Given–When–Then Framework)

Acceptance Criteria define the conditions that must be satisfied for a user story to be accepted.

US01 – Customer Registration

Scenario 1: Successful Registration

Given the customer is on the registration page.
When the customer enters valid name, email, mobile number, and password and clicks Register.
Then the system should create a new customer account and display a successful registration message.

Scenario 2: Invalid Email Address

Given the customer is on the registration page.
When the customer enters an invalid email address.
Then the system should display an appropriate email validation message.

Scenario 3: Mandatory Fields Are Empty

Given the customer is on the registration page.
When the customer clicks Register without entering mandatory details.
Then the system should display validation messages for the required fields.
US02 – Customer Login

Scenario 1: Successful Login

Given the customer has already registered.
When the customer enters a valid email and password and clicks Login.
Then the system should successfully log in and redirect the customer to the home page.

Scenario 2: Invalid Login Credentials

Given the customer is on the login page.
When the customer enters an incorrect email or password.
Then the system should display an appropriate error message.

Scenario 3: Empty Login Fields

Given the customer is on the login page.
When the customer clicks Login without entering credentials.
Then the system should display mandatory field validation messages.
US03 – Search Products

Scenario 1: Search Existing Product

Given the customer is on the shopping application.
When the customer enters an existing product name in the search box and clicks Search.
Then the system should display relevant products matching the search keyword.

Scenario 2: Search by Category

Given the customer is on the product search page.
When the customer selects a product category.
Then the system should display products belonging to the selected category.

Scenario 3: Product Not Found

Given the customer is on the shopping application.
When the customer searches for a product that is unavailable in the catalogue.
Then the system should display a No Products Found message.
US05 – Add Products to Cart

Scenario 1: Add Product to Cart

Given the customer is viewing an available product.
When the customer clicks the Add to Cart button.
Then the system should add the selected product to the shopping cart.

Scenario 2: View Shopping Cart

Given the customer has added products to the cart.
When the customer opens the shopping cart.
Then the system should display the selected products, quantities, and prices.

Scenario 3: Remove Product from Cart

Given the customer has added a product to the cart.
When the customer clicks the Remove button.
Then the system should remove the selected product from the shopping cart.
US06 – Place an Order

Scenario 1: Successful Order Placement

Given the customer has products in the shopping cart.
When the customer enters a valid delivery address and confirms the order.
Then the system should create the order and display an order confirmation message.

Scenario 2: Empty Shopping Cart

Given the customer has an empty shopping cart.
When the customer attempts to place an order.
Then the system should prevent order placement and display an appropriate message.

Scenario 3: Missing Delivery Address

Given the customer has products in the shopping cart.
When the customer attempts to place an order without providing a delivery address.
Then the system should display a delivery address validation message.
US07 – Online Payment

Scenario 1: Successful Payment

Given the customer has confirmed an order and selected an online payment method.
When the customer completes the payment successfully.
Then the system should update the payment status to Successful and confirm the order.

Scenario 2: Failed Payment

Given the customer is on the payment page.
When the payment transaction fails.
Then the system should display a payment failure message.

Scenario 3: Payment Cancellation

Given the customer is processing an online payment.
When the customer cancels the payment.
Then the system should display the payment cancellation status.
2. Definition of Ready (DoR)

Definition of Ready is a checklist used by the Agile team to ensure that a user story is properly understood and contains sufficient information before development begins.

DoR Checklist
S.No	Checklist Item	Description
1	User Story Clearly Defined	The user story should be written in the standard Agile format.
2	Requirements Are Clear	The development team should understand the required functionality.
3	Acceptance Criteria Defined	Acceptance criteria should be documented and understandable.
4	Dependencies Identified	Dependencies on other features, systems, or teams should be identified.
5	Priority Assigned	The Product Owner should assign priority to the user story.
6	Story Points Estimated	The Agile team should estimate the complexity and effort required.
7	UI/UX Designs Available	Required screen designs or wireframes should be available, if applicable.
8	No Major Open Questions	Important business and technical questions should be clarified.
Example of Definition of Ready

Before developers start working on US01 (Customer Registration), the team should understand the registration requirements, have the acceptance criteria, know the mandatory fields, and have the necessary designs.

Only after the story satisfies the team's Definition of Ready should it be considered ready for development.

3. Definition of Done (DoD)

Definition of Done is a checklist that defines when a user story is considered completely developed, tested, and ready for acceptance.

DoD Checklist
S.No	Checklist Item	Description
1	Development Completed	All required functionality should be developed according to the user story.
2	Code Review Completed	The developed code should be reviewed by another developer.
3	Unit Testing Completed	Developers should complete unit testing successfully.
4	Acceptance Criteria Satisfied	All acceptance criteria should be fulfilled.
5	QA Testing Completed	QA testers should verify the functionality.
6	Defects Resolved	All critical and high-priority defects should be resolved.
7	Regression Testing Completed	Existing functionality should not be affected by new changes.
8	Documentation Updated	Relevant technical and user documentation should be updated.
9	Product Owner Approval	The Product Owner should review and accept the completed user story.
Example of Definition of Done

For US01 (Customer Registration), the story can be considered Done when:

Registration functionality is developed.
Valid and invalid registration scenarios are tested.
All acceptance criteria are satisfied.
Critical defects are resolved.
Product Owner accepts the functionality.
SET C
1. Agile Board Mapping

An Agile board is used to track the progress of user stories throughout the development process.

For this assignment, the Agile board contains five columns:

Backlog
To Do
In Progress
Review
Done
Agile Board Mapping
Backlog	To Do	In Progress	Review	Done
US08 – Track Order	US03 – Search Products	US05 – Add to Cart	US02 – Customer Login	US01 – Customer Registration
US09 – Manage Products	US04 – View Product Details	US06 – Place Order		
US10 – Manage Inventory	US07 – Online Payment			
Explanation of Agile Board Columns

1. Backlog

Contains user stories that are identified but not yet selected for development.

2. To Do

Contains user stories selected for upcoming development work but not yet started.

3. In Progress

Contains user stories that developers are currently working on.

4. Review

Contains user stories where development is completed and the work is waiting for review and QA verification.

5. Done

Contains user stories that satisfy the Definition of Done and have been accepted.

Note: The above board represents sample project progress for assignment purposes.

Conclusion

Agile methodology helps the development team build software through small and manageable features called user stories.

Stakeholders help identify business requirements, Business Analysts create user stories, Developers implement the functionality, and QA Testers verify it using acceptance criteria.

Definition of Ready ensures that a user story is properly prepared before development begins, while Definition of Done ensures that the functionality meets the required quality standards before it is considered complete.

The Agile board helps the entire team track the progress of user stories and understand the current development status.

Assignment Status: Completed
