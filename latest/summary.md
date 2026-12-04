# Test run 🔴 red

Commit `c0f2900` · 2026-12-04T04:13:16+00:00 · [workflow run](https://github.com/YasserHawass/SubAgentWorkflowTesting/actions/runs/47260677679)

**160 passed · 34 failed · 0 skipped** (22 new, 12 known product bugs)

| Class | Passed | Failed | Skipped |
|---|---|---|---|
| AccountApiTest | 9 | 3 | 0 |
| AuthApiTest | 11 | 0 | 0 |
| BrandsApiTest | 4 | 2 | 0 |
| BrandsTest | 9 | 0 | 0 |
| CartTest | 9 | 6 | 0 |
| CategoriesTest | 8 | 2 | 0 |
| CheckoutTest | 9 | 1 | 0 |
| ContactUsTest | 10 | 1 | 0 |
| InvoiceTest | 5 | 3 | 0 |
| LoginTest | 9 | 3 | 0 |
| LogoutTest | 6 | 2 | 0 |
| OrderTest | 5 | 5 | 0 |
| ProductsApiTest | 6 | 0 | 0 |
| ProductsTest | 10 | 1 | 0 |
| RegisterTest | 12 | 0 | 0 |
| ReviewsTest | 11 | 1 | 0 |
| ScrollTest | 6 | 0 | 0 |
| SearchApiTest | 6 | 1 | 0 |
| SearchTest | 9 | 2 | 0 |
| SmokeSanityTest | 1 | 0 | 0 |
| SubscriptionTest | 5 | 1 | 0 |

## Failures

| TC id | Test | Known bug | Message |
|---|---|---|---|
| TC-APIACCOUNT-10 | AccountApiTest.tcApiAccount10_wrongHttpMethods | **NEW** | [PUT createAccount] expected: 405 but was: 503 |
| TC-APIACCOUNT-09 | AccountApiTest.tcApiAccount09_getDetailUnknownAndMissingEmail | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-APIACCOUNT-01 | AccountApiTest.tcApiAccount01_createAccountWithAllFields | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-APIBRANDS-06 | BrandsApiTest.tcApiBrands06_noOrphanBrands | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-APIBRANDS-05 | BrandsApiTest.tcApiBrands05_postAndDeleteRejected | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-APISEARCH-05 | SearchApiTest.tcApiSearch05_emptySearchTerm | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-CART-09 | CartTest.tcCart09c_quantityNonNumeric | tests/reports/bugs/cart-2.md | Expecting actual: 500 to be less than: 500 |
| TC-CART-12 | CartTest.tcCart12_differentQuantities | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("Add |
| TC-CART-10 | CartTest.tcCart10_guestCartSurvivesLogin | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator(".features_items .product-image-wrapper").first().locator(". |
| TC-CART-08 | CartTest.tcCart08_recommendedItem | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-136 |
| TC-CART-02 | CartTest.tcCart02_viewCartFromModal | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator("#cart_info_table").getByRole(AriaRole.LINK, new Locator.Get |
| TC-CART-09 | CartTest.tcCart09b_quantityNegative | tests/reports/bugs/cart-1.md | Locator expected to have count: 0 Received: 1 Call log: - Locator.expect with timeout 5000ms - waiting for locator("#cart_info_table tbody tr").locator(".cart_q |
| TC-CATEGORIES-07 | CategoriesTest.tcCategories07a_malformedIdAbc | tests/reports/bugs/categories-1.md | Expecting actual: "<!DOCTYPE html><html lang="en"><head> <meta http-equiv="content-type" content="text/html; charset=utf-8"> <title>Page not found at /category_ |
| TC-CATEGORIES-07 | CategoriesTest.tcCategories07c_malformedIdMinusOne | tests/reports/bugs/categories-1.md | Expecting actual: "<!DOCTYPE html><html lang="en"><head> <meta http-equiv="content-type" content="text/html; charset=utf-8"> <title>Page not found at /category_ |
| TC-CHECKOUT-07 | CheckoutTest.tcCheckout07_comment | **NEW** | Locator expected to contain text: Logged in as AE Tester 1796356311705-30 Received: <element(s) not found> Call log: - Locator.expect with timeout 5000ms - wait |
| TC-CONTACTUS-06 | ContactUsTest.tcContactUs06b_fileWithoutExtension | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-136 |
| TC-INVOICE-06 | InvoiceTest.tcInvoice06_otherUsersInvoice | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator("#cart_info_table").getByRole(AriaRole.LINK, new Locator.Get |
| TC-INVOICE-08 | InvoiceTest.tcInvoice08_forgedAmount | tests/reports/bugs/invoice-2.md | Expecting actual: "Hi Inv1582051248481x7 Payer, Your total purchase amount is 999999. Thank you" not to contain: "purchase amount is 999999" |
| TC-INVOICE-07 | InvoiceTest.tcInvoice07_noSession | tests/reports/bugs/invoice-1.md | Expecting actual: "Hi , Your total purchase amount is 500. Thank you" not to contain: "purchase amount is 500" |
| TC-LOGIN-06 | LoginTest.tcLogin06_sessionPersists | **NEW** | Locator expected to contain text: Logged in as AE Tester 1796356178598-17 Received: <element(s) not found> Call log: - Locator.expect with timeout 5000ms - wait |
| TC-LOGIN-07 | LoginTest.tcLogin07_cartKeptAfterLogin | **NEW** | Locator expected to contain text: Logged in as AE Tester 1796356214148-20 Received: <element(s) not found> Call log: - Locator.expect with timeout 5000ms - wait |
| TC-LOGIN-02 | LoginTest.tcLogin02_unregisteredEmail | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByText("Your email or password is incorrect!") |
| TC-LOGOUT-08 | LogoutTest.tcLogout08_logoutWhileLoggedOut | tests/reports/bugs/logout-1.md | Expecting actual: "KeyError at /logout" not to contain: "KeyError" |
| TC-LOGOUT-03 | LogoutTest.tcLogout03_checkoutAfterLogout | **NEW** | Locator expected to contain text: Logged in as AE Tester 1796356423818-36 Received: <element(s) not found> Call log: - Locator.expect with timeout 5000ms - wait |
| TC-ORDER-09 | OrderTest.tcOrder09_paymentEmptyCart | tests/reports/bugs/order-3.md | Page URL expected not to match regex: .*/payment_done/\d+$ Received: https://www.automationexercise.com/payment_done/0 Call log: - Locator.expect with timeout 5 |
| TC-ORDER-07 | OrderTest.tcOrder07_pastExpiry | tests/reports/bugs/order-2.md | Timeout 30000ms exceeded |
| TC-ORDER-02 | OrderTest.tcOrder02_loginOrderDelete | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-136 |
| TC-ORDER-06 | OrderTest.tcOrder06_nonNumericCard | tests/reports/bugs/order-1.md | Locator expected to contain text: Logged in as AE Tester 1796356721227-49 Received: <element(s) not found> Call log: - Locator.expect with timeout 5000ms - wait |
| TC-ORDER-01 | OrderTest.tcOrder01_registerThenOrder | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-136 |
| TC-PRODUCTS-10 | ProductsTest.tcProducts10_nonNumericId | tests/reports/bugs/products-1.md | Expecting actual: "<!DOCTYPE html><html lang="en"><head> <meta http-equiv="content-type" content="text/html; charset=utf-8"> <title>Page not found at /product_d |
| TC-REVIEWS-01 | ReviewsTest.tcReviews01_formVisible | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("All |
| TC-SEARCH-06 | SearchTest.tcSearch06_emptySearch | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-136 |
| TC-SEARCH-07 | SearchTest.tcSearch07_ampersand | tests/reports/bugs/search-1.md | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("All |
| TC-SUBSCRIPTION-02 | SubscriptionTest.tcSubscription02_cartFooter | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-136 |
