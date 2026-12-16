# Test run 🔴 red

Commit `c0f2900` · 2026-12-16T14:08:57+00:00 · [workflow run](https://github.com/YasserHawass/SubAgentWorkflowTesting/actions/runs/49811413426)

**172 passed · 22 failed · 0 skipped** (10 new, 12 known product bugs)

| Class | Passed | Failed | Skipped |
|---|---|---|---|
| AccountApiTest | 12 | 0 | 0 |
| AuthApiTest | 11 | 0 | 0 |
| BrandsApiTest | 6 | 0 | 0 |
| BrandsTest | 9 | 0 | 0 |
| CartTest | 13 | 2 | 0 |
| CategoriesTest | 7 | 3 | 0 |
| CheckoutTest | 10 | 0 | 0 |
| ContactUsTest | 11 | 0 | 0 |
| InvoiceTest | 2 | 6 | 0 |
| LoginTest | 10 | 2 | 0 |
| LogoutTest | 7 | 1 | 0 |
| OrderTest | 6 | 4 | 0 |
| ProductsApiTest | 6 | 0 | 0 |
| ProductsTest | 10 | 1 | 0 |
| RegisterTest | 12 | 0 | 0 |
| ReviewsTest | 11 | 1 | 0 |
| ScrollTest | 6 | 0 | 0 |
| SearchApiTest | 7 | 0 | 0 |
| SearchTest | 9 | 2 | 0 |
| SmokeSanityTest | 1 | 0 | 0 |
| SubscriptionTest | 6 | 0 | 0 |

## Failures

| TC id | Test | Known bug | Message |
|---|---|---|---|
| TC-CART-09 | CartTest.tcCart09c_quantityNonNumeric | tests/reports/bugs/cart-2.md | Expecting actual: 500 to be less than: 500 |
| TC-CART-09 | CartTest.tcCart09b_quantityNegative | tests/reports/bugs/cart-1.md | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator(".product-information").getByRole(AriaRole.HEADING) |
| TC-CATEGORIES-07 | CategoriesTest.tcCategories07a_malformedIdAbc | tests/reports/bugs/categories-1.md | Expecting actual: "<!DOCTYPE html><html lang="en"><head> <meta http-equiv="content-type" content="text/html; charset=utf-8"> <title>Page not found at /category_ |
| TC-CATEGORIES-07 | CategoriesTest.tcCategories07c_malformedIdMinusOne | tests/reports/bugs/categories-1.md | Expecting actual: "<!DOCTYPE html><html lang="en"><head> <meta http-equiv="content-type" content="text/html; charset=utf-8"> <title>Page not found at /category_ |
| TC-CATEGORIES-02 | CategoriesTest.tcCategories02_switchFromWomenToMen | **NEW** | Locator expected to have text matching regex: ^\s*Women\s+\-\s+Dress\s+Products\s*$ Received: <element(s) not found> Call log: - Locator.expect with timeout 500 |
| TC-INVOICE-06 | InvoiceTest.tcInvoice06_otherUsersInvoice | **NEW** | Timeout 30000ms exceeded |
| TC-INVOICE-05 | InvoiceTest.tcInvoice05_directFetchSameSession | **NEW** | expected: 200 but was: 503 |
| TC-INVOICE-04 | InvoiceTest.tcInvoice04_continueAfterDownload | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("Log |
| TC-INVOICE-08 | InvoiceTest.tcInvoice08_forgedAmount | tests/reports/bugs/invoice-2.md | Expecting actual: "Hi Inv1261887300632x7 Payer, Your total purchase amount is 999999. Thank you" not to contain: "purchase amount is 999999" |
| TC-INVOICE-07 | InvoiceTest.tcInvoice07_noSession | tests/reports/bugs/invoice-1.md | Expecting actual: "Hi , Your total purchase amount is 500. Thank you" not to contain: "purchase amount is 500" |
| TC-INVOICE-03 | InvoiceTest.tcInvoice03_twiceIdentical | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator("[data-qa='pay-button']") |
| TC-LOGIN-03 | LoginTest.tcLogin03_wrongPasswordRejected | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-101 |
| TC-LOGIN-12 | LoginTest.tcLogin12_apiAgreesWithUi | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-101 |
| TC-LOGOUT-08 | LogoutTest.tcLogout08_logoutWhileLoggedOut | tests/reports/bugs/logout-1.md | Expecting actual: "KeyError at /logout" not to contain: "KeyError" |
| TC-ORDER-09 | OrderTest.tcOrder09_paymentEmptyCart | tests/reports/bugs/order-3.md | Page URL expected not to match regex: .*/payment_done/\d+$ Received: https://www.automationexercise.com/payment_done/0 Call log: - Locator.expect with timeout 5 |
| TC-ORDER-07 | OrderTest.tcOrder07_pastExpiry | tests/reports/bugs/order-2.md | Page URL expected to be: https://www.automationexercise.com/payment Received: https://www.automationexercise.com/payment_done/500 Call log: - Locator.expect wit |
| TC-ORDER-06 | OrderTest.tcOrder06_nonNumericCard | tests/reports/bugs/order-1.md | Page URL expected to be: https://www.automationexercise.com/payment Received: https://www.automationexercise.com/payment_done/500 Call log: - Locator.expect wit |
| TC-ORDER-01 | OrderTest.tcOrder01_registerThenOrder | **NEW** | Timeout 30000ms exceeded |
| TC-PRODUCTS-10 | ProductsTest.tcProducts10_nonNumericId | tests/reports/bugs/products-1.md | Expecting actual: "<!DOCTYPE html><html lang="en"><head> <meta http-equiv="content-type" content="text/html; charset=utf-8"> <title>Page not found at /product_d |
| TC-REVIEWS-03 | ReviewsTest.tcReviews03b_emailEmpty | **NEW** | Timeout 30000ms exceeded |
| TC-SEARCH-09 | SearchTest.tcSearch09_apiMatchesUi | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-101 |
| TC-SEARCH-07 | SearchTest.tcSearch07_ampersand | tests/reports/bugs/search-1.md | Page URL expected to match regex: ^.*/products\?search=%26$ Received: https://www.automationexercise.com/products?search=& Call log: - Locator.expect with timeo |
