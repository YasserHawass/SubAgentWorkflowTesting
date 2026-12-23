# Test run 🔴 red

Commit `c0f2900` · 2026-12-23T09:40:44+00:00 · [workflow run](https://github.com/YasserHawass/SubAgentWorkflowTesting/actions/runs/51295540434)

**151 passed · 43 failed · 0 skipped** (31 new, 12 known product bugs)

| Class | Passed | Failed | Skipped |
|---|---|---|---|
| AccountApiTest | 8 | 4 | 0 |
| AuthApiTest | 9 | 2 | 0 |
| BrandsApiTest | 5 | 1 | 0 |
| BrandsTest | 8 | 1 | 0 |
| CartTest | 9 | 6 | 0 |
| CategoriesTest | 6 | 4 | 0 |
| CheckoutTest | 6 | 4 | 0 |
| ContactUsTest | 11 | 0 | 0 |
| InvoiceTest | 4 | 4 | 0 |
| LoginTest | 11 | 1 | 0 |
| LogoutTest | 4 | 4 | 0 |
| OrderTest | 7 | 3 | 0 |
| ProductsApiTest | 6 | 0 | 0 |
| ProductsTest | 10 | 1 | 0 |
| RegisterTest | 9 | 3 | 0 |
| ReviewsTest | 12 | 0 | 0 |
| ScrollTest | 4 | 2 | 0 |
| SearchApiTest | 7 | 0 | 0 |
| SearchTest | 8 | 3 | 0 |
| SmokeSanityTest | 1 | 0 | 0 |
| SubscriptionTest | 6 | 0 | 0 |

## Failures

| TC id | Test | Known bug | Message |
|---|---|---|---|
| TC-APIACCOUNT-10 | AccountApiTest.tcApiAccount10_wrongHttpMethods | **NEW** | [POST updateAccount] expected: 405 but was: 503 |
| TC-APIACCOUNT-07 | AccountApiTest.tcApiAccount07_createWithMissingField | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-APIACCOUNT-12 | AccountApiTest.tcApiAccount12_passwordChangeViaUpdate | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-APIACCOUNT-11 | AccountApiTest.tcApiAccount11_updateUnknownEmailAndWrongPassword | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-APIAUTH-11 | AuthApiTest.tcApiAuth11_deletedAccountCannotVerify | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-APIAUTH-09 | AuthApiTest.tcApiAuth09_emptyStringsReturnUserNotFound | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-APIBRANDS-06 | BrandsApiTest.tcApiBrands06_noOrphanBrands | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-BRANDS-05 | BrandsTest.tcBrands05_sidebarCountMatchesListedAndApiCount | **NEW** | Locator expected to have text matching regex: ^\s*Brand\s+\-\s+Polo\s+Products\s*$ Received: <element(s) not found> Call log: - Locator.expect with timeout 5000 |
| TC-CART-09 | CartTest.tcCart09c_quantityNonNumeric | tests/reports/bugs/cart-2.md | Expecting actual: 500 to be less than: 500 |
| TC-CART-12 | CartTest.tcCart12_differentQuantities | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator(".features_items .product-image-wrapper").first().locator(". |
| TC-CART-10 | CartTest.tcCart10_guestCartSurvivesLogin | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator(".features_items .product-image-wrapper").first().locator(". |
| TC-CART-08 | CartTest.tcCart08_recommendedItem | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-677 |
| TC-CART-09 | CartTest.tcCart09b_quantityNegative | tests/reports/bugs/cart-1.md | Locator expected to have count: 0 Received: 1 Call log: - Locator.expect with timeout 5000ms - waiting for locator("#cart_info_table tbody tr").locator(".cart_q |
| TC-CART-03 | CartTest.tcCart03_continueShopping | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 15000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("Ad |
| TC-CATEGORIES-01 | CategoriesTest.tcCategories01_womenSubcategoryPageFromHome | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("Cat |
| TC-CATEGORIES-03 | CategoriesTest.tcCategories03_listedProductsBelongToCategory | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-CATEGORIES-07 | CategoriesTest.tcCategories07a_malformedIdAbc | tests/reports/bugs/categories-1.md | Expecting actual: "<!DOCTYPE html><html lang="en"><head> <meta http-equiv="content-type" content="text/html; charset=utf-8"> <title>Page not found at /category_ |
| TC-CATEGORIES-07 | CategoriesTest.tcCategories07c_malformedIdMinusOne | tests/reports/bugs/categories-1.md | Expecting actual: "<!DOCTYPE html><html lang="en"><head> <meta http-equiv="content-type" content="text/html; charset=utf-8"> <title>Page not found at /category_ |
| TC-CHECKOUT-05 | CheckoutTest.tcCheckout05_billingAddress | **NEW** | Locator expected to contain text: Logged in as AE Tester 1798017782491-25 Received: <element(s) not found> Call log: - Locator.expect with timeout 5000ms - wait |
| TC-CHECKOUT-10 | CheckoutTest.tcCheckout10_reloadAndBack | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 12 path $ See https:// |
| TC-CHECKOUT-06 | CheckoutTest.tcCheckout06_reviewRows | **NEW** | Locator expected to contain text: Logged in as AE Tester 1798017811821-27 Received: <element(s) not found> Call log: - Locator.expect with timeout 5000ms - wait |
| TC-CHECKOUT-03 | CheckoutTest.tcCheckout03_continueOnCart | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator(".features_items .product-image-wrapper").first().locator(". |
| TC-INVOICE-06 | InvoiceTest.tcInvoice06_otherUsersInvoice | **NEW** | Timeout 30000ms exceeded |
| TC-INVOICE-04 | InvoiceTest.tcInvoice04_continueAfterDownload | **NEW** | Timeout 30000ms exceeded |
| TC-INVOICE-08 | InvoiceTest.tcInvoice08_forgedAmount | tests/reports/bugs/invoice-2.md | Expecting actual: "Hi Inv384707460896x7 Payer, Your total purchase amount is 999999. Thank you" not to contain: "purchase amount is 999999" |
| TC-INVOICE-07 | InvoiceTest.tcInvoice07_noSession | tests/reports/bugs/invoice-1.md | Expecting actual: "Hi , Your total purchase amount is 500. Thank you" not to contain: "purchase amount is 500" |
| TC-LOGIN-03 | LoginTest.tcLogin03_wrongPasswordRejected | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-677 |
| TC-LOGOUT-07 | LogoutTest.tcLogout07_logoutFromProducts | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-677 |
| TC-LOGOUT-08 | LogoutTest.tcLogout08_logoutWhileLoggedOut | tests/reports/bugs/logout-1.md | Expecting actual: "KeyError at /logout" not to contain: "KeyError" |
| TC-LOGOUT-03 | LogoutTest.tcLogout03_checkoutAfterLogout | **NEW** | Locator expected to contain text: Logged in as AE Tester 1798018213521-55 Received: <element(s) not found> Call log: - Locator.expect with timeout 5000ms - wait |
| TC-LOGOUT-04 | LogoutTest.tcLogout04_backAfterLogout | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-ORDER-09 | OrderTest.tcOrder09_paymentEmptyCart | tests/reports/bugs/order-3.md | Page URL expected not to match regex: .*/payment_done/\d+$ Received: https://www.automationexercise.com/payment_done/0 Call log: - Locator.expect with timeout 5 |
| TC-ORDER-07 | OrderTest.tcOrder07_pastExpiry | tests/reports/bugs/order-2.md | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-ORDER-06 | OrderTest.tcOrder06_nonNumericCard | tests/reports/bugs/order-1.md | Page URL expected to be: https://www.automationexercise.com/payment Received: https://www.automationexercise.com/payment_done/500 Call log: - Locator.expect wit |
| TC-PRODUCTS-10 | ProductsTest.tcProducts10_nonNumericId | tests/reports/bugs/products-1.md | Expecting actual: "<!DOCTYPE html><html lang="en"><head> <meta http-equiv="content-type" content="text/html; charset=utf-8"> <title>Page not found at /product_d |
| TC-REGISTER-06 | RegisterTest.tcRegister06_requiredFieldsOnSignup | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByText("Enter Account Information") |
| TC-REGISTER-05 | RegisterTest.tcRegister05_signupFormBlocksInvalidInput | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-677 |
| TC-REGISTER-09 | RegisterTest.tcRegister09_sessionPersists | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-677 |
| TC-SCROLL-04 | ScrollTest.tcScroll04_arrowHidesAfterUse | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-677 |
| TC-SCROLL-03 | ScrollTest.tcScroll03_arrowAppearsAfterScroll | **NEW** | Locator expected to have count: 1 Received: 0 Call log: - Locator.expect with timeout 5000ms - waiting for locator("#scrollUp") 9 × locator resolved to 0 elemen |
| TC-SEARCH-07 | SearchTest.tcSearch07_ampersand | tests/reports/bugs/search-1.md | Page URL expected to match regex: ^.*/products\?search=%26$ Received: https://www.automationexercise.com/products?search=& Call log: - Locator.expect with timeo |
| TC-SEARCH-03 | SearchTest.tcSearch03_caseInsensitive | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("Sea |
| TC-SEARCH-04 | SearchTest.tcSearch04_partialTermSuperset | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("Sea |
