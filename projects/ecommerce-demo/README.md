# E-commerce Demo — Manual QA Project

**Project type:** Independent practice / demonstration project  
**Testing focus:** Manual functional testing of a typical e-commerce customer journey  
**Execution status:** Not executed against a live application. The scenarios and sample defect below are illustrative.

## 1. Project overview

This project demonstrates how I would plan and document manual tests for a generic e-commerce website. It covers product discovery, product details, cart management, checkout validation and order confirmation.

This is a portfolio exercise, not a client project. No employer or production system is represented.

## 2. Objectives

- Validate key shopping journeys from product search through checkout.
- Check positive, negative, boundary and validation scenarios.
- Identify usability and functional risks in cart and checkout workflows.
- Document reproducible defects with expected and actual results.

## 3. Scope

### In scope
- Product listing and search
- Product details and variant selection
- Add to cart, update quantity and remove item
- Cart totals and displayed pricing
- Checkout form validation
- Order review and confirmation flow

### Out of scope
- Real payment processing or use of real payment credentials
- Live inventory, shipping-carrier and tax integrations
- Security penetration testing
- Production performance benchmarking

## 4. Test approach

1. Review the available requirements and map the main customer journey.
2. Prepare positive, negative, boundary and exploratory scenarios.
3. Record preconditions, test data, steps and expected results.
4. Execute tests only on an authorized demo or test environment.
5. Capture evidence and log reproducible defects.
6. Retest fixes and perform focused regression testing.

## 5. Key test scenarios

| ID | Area | Scenario | Expected result |
|---|---|---|---|
| EC-001 | Search | Search using an exact product name | Relevant matching products are displayed |
| EC-002 | Search | Search using a term with no matches | A clear no-results message is displayed |
| EC-003 | Product | Open a product details page | Product name, price, images and options are displayed |
| EC-004 | Product | Add an available product to cart | Cart count and contents are updated |
| EC-005 | Cart | Increase and decrease item quantity | Quantity and totals update correctly |
| EC-006 | Cart | Remove an item | Item is removed and totals recalculate |
| EC-007 | Cart | Attempt to proceed with an empty cart | Checkout is prevented or an appropriate message appears |
| EC-008 | Checkout | Submit checkout with required fields blank | Required-field validation is shown |
| EC-009 | Checkout | Enter an invalid email format | Email validation is shown |
| EC-010 | Checkout | Review order before confirmation | Items, quantities, delivery details and totals are consistent |
| EC-011 | Checkout | Refresh or navigate back during checkout | Cart/order state behaves consistently and no duplicate order is created |
| EC-012 | Confirmation | Complete a valid test order in an authorized sandbox | A confirmation page or reference is shown |

## 6. Test cases and defect example

- [Detailed test cases (CSV)](test-cases.csv)
- [Illustrative sample defect report](sample-defect.md)

The sample defect is hypothetical and must not be presented as an issue found in a real application.

## 7. Test data and safety

Use only synthetic names, email addresses and addresses in an authorized test environment. Never enter real card details, passwords, personal data or production customer information. Use a payment sandbox when payment-flow testing is explicitly in scope.

## 8. Execution summary

**Status: Not Run**

No application URL or test environment was supplied for this exercise. Test results, pass/fail status, screenshots and defect counts should be added only after actual execution. Do not mark illustrative scenarios as passed.

## 9. Skills demonstrated

- Manual functional testing
- Test scenario and test case design
- Positive, negative and boundary testing
- Cart and checkout workflow validation
- Defect documentation and retesting approach
- Risk-based test coverage

---

[Back to the portfolio home](../../README.md)
