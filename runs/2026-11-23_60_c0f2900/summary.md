# Test run 🔴 red

Commit `c0f2900` · 2026-11-23T12:00:45+00:00 · [workflow run](https://github.com/YasserHawass/SubAgentWorkflowTesting/actions/runs/45164809156)

**134 passed · 60 failed · 0 skipped** (48 new, 12 known product bugs)

| Class | Passed | Failed | Skipped |
|---|---|---|---|
| AccountApiTest | 9 | 3 | 0 |
| AuthApiTest | 9 | 2 | 0 |
| BrandsApiTest | 5 | 1 | 0 |
| BrandsTest | 9 | 0 | 0 |
| CartTest | 9 | 6 | 0 |
| CategoriesTest | 6 | 4 | 0 |
| CheckoutTest | 6 | 4 | 0 |
| ContactUsTest | 11 | 0 | 0 |
| InvoiceTest | 2 | 6 | 0 |
| LoginTest | 7 | 5 | 0 |
| LogoutTest | 0 | 8 | 0 |
| OrderTest | 3 | 7 | 0 |
| ProductsApiTest | 6 | 0 | 0 |
| ProductsTest | 9 | 2 | 0 |
| RegisterTest | 10 | 2 | 0 |
| ReviewsTest | 9 | 3 | 0 |
| ScrollTest | 6 | 0 | 0 |
| SearchApiTest | 5 | 2 | 0 |
| SearchTest | 7 | 4 | 0 |
| SmokeSanityTest | 0 | 1 | 0 |
| SubscriptionTest | 6 | 0 | 0 |

## Failures

| TC id | Test | Known bug | Message |
|---|---|---|---|
|  | SmokeSanityTest.sanity01_homeLoads | **NEW** | Page title expected to be: Automation Exercise Received: Call log: - Locator.expect with timeout 5000ms - waiting for locator(":root") 9 × locator resolved to < |
| TC-APIACCOUNT-07 | AccountApiTest.tcApiAccount07_createWithMissingField | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-APIACCOUNT-12 | AccountApiTest.tcApiAccount12_passwordChangeViaUpdate | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-APIACCOUNT-05 | AccountApiTest.tcApiAccount05_deleteWithCorrectCredentials | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-APIAUTH-05 | AuthApiTest.tcApiAuth05_missingEmailReturns400 | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-APIAUTH-09 | AuthApiTest.tcApiAuth09_emptyStringsReturnUserNotFound | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-APIBRANDS-06 | BrandsApiTest.tcApiBrands06_noOrphanBrands | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-APISEARCH-03 | SearchApiTest.tcApiSearch03_resultsEqualCatalogueEntries | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-APISEARCH-02 | SearchApiTest.tcApiSearch02_caseInsensitiveAndCategory | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-CART-09 | CartTest.tcCart09c_quantityNonNumeric | tests/reports/bugs/cart-2.md | Expecting actual: 503 to be less than: 500 |
| TC-CART-09 | CartTest.tcCart09d_quantity999 | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator(".product-information").getByRole(AriaRole.HEADING) |
| TC-CART-06 | CartTest.tcCart06_removeProducts | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator("#cart_info_table").getByRole(AriaRole.LINK, new Locator.Get |
| TC-CART-10 | CartTest.tcCart10_guestCartSurvivesLogin | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 15000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("Ad |
| TC-CART-01 | CartTest.tcCart01_addTwoProducts | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 15000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("Ad |
| TC-CART-09 | CartTest.tcCart09b_quantityNegative | tests/reports/bugs/cart-1.md | Locator expected to have count: 0 Received: 1 Call log: - Locator.expect with timeout 5000ms - waiting for locator("#cart_info_table tbody tr").locator(".cart_q |
| TC-CATEGORIES-08 | CategoriesTest.tcCategories08_everySubcategoryLinkResolves | **NEW** | expected: 200 but was: 503 |
| TC-CATEGORIES-04 | CategoriesTest.tcCategories04_categorySidebarOnProducts | **NEW** | Locator expected to have text matching regex: ^\s*Kids\s+\-\s+Dress\s+Products\s*$ Received: <element(s) not found> Call log: - Locator.expect with timeout 5000 |
| TC-CATEGORIES-07 | CategoriesTest.tcCategories07a_malformedIdAbc | tests/reports/bugs/categories-1.md | Expecting actual: "<!DOCTYPE html><html lang="en"><head> <meta http-equiv="content-type" content="text/html; charset=utf-8"> <title>Page not found at /category_ |
| TC-CATEGORIES-07 | CategoriesTest.tcCategories07c_malformedIdMinusOne | tests/reports/bugs/categories-1.md | Expecting actual: "<!DOCTYPE html><html lang="en"><head> <meta http-equiv="content-type" content="text/html; charset=utf-8"> <title>Page not found at /category_ |
| TC-CHECKOUT-04 | CheckoutTest.tcCheckout04_deliveryAddress | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("Add |
| TC-CHECKOUT-07 | CheckoutTest.tcCheckout07_comment | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator(".features_items .product-image-wrapper").first().locator(". |
| TC-CHECKOUT-10 | CheckoutTest.tcCheckout10_reloadAndBack | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("Add |
| TC-CHECKOUT-06 | CheckoutTest.tcCheckout06_reviewRows | **NEW** | Locator expected to contain text: Logged in as AE Tester 1795433738549-32 Received: <element(s) not found> Call log: - Locator.expect with timeout 5000ms - wait |
| TC-INVOICE-06 | InvoiceTest.tcInvoice06_otherUsersInvoice | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-INVOICE-05 | InvoiceTest.tcInvoice05_directFetchSameSession | **NEW** | Locator expected to contain text: Logged in as AE Tester 1795434488251-52 Received: <element(s) not found> Call log: - Locator.expect with timeout 5000ms - wait |
| TC-INVOICE-01 | InvoiceTest.tcInvoice01_downloadIsTxt | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-INVOICE-08 | InvoiceTest.tcInvoice08_forgedAmount | tests/reports/bugs/invoice-2.md | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-742 |
| TC-INVOICE-07 | InvoiceTest.tcInvoice07_noSession | tests/reports/bugs/invoice-1.md | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator("#cart_info_table").getByRole(AriaRole.LINK, new Locator.Get |
| TC-INVOICE-03 | InvoiceTest.tcInvoice03_twiceIdentical | **NEW** | Timeout 30000ms exceeded |
| TC-LOGIN-06 | LoginTest.tcLogin06_sessionPersists | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-742 |
| TC-LOGIN-03 | LoginTest.tcLogin03_wrongPasswordRejected | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByText("Your email or password is incorrect!") |
| TC-LOGIN-09 | LoginTest.tcLogin09_deletedAccount | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-742 |
| TC-LOGIN-05 | LoginTest.tcLogin05_hostileInput | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-742 |
| TC-LOGIN-12 | LoginTest.tcLogin12_apiAgreesWithUi | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-LOGOUT-07 | LogoutTest.tcLogout07_logoutFromProducts | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("Log |
| TC-LOGOUT-08 | LogoutTest.tcLogout08_logoutWhileLoggedOut | tests/reports/bugs/logout-1.md | Expecting actual: "KeyError at /logout" not to contain: "KeyError" |
| TC-LOGOUT-01 | LogoutTest.tcLogout01_logoutFromHome | **NEW** | Page URL expected to be: https://www.automationexercise.com/login Received: https://www.automationexercise.com/logout Call log: - Locator.expect with timeout 50 |
| TC-LOGOUT-03 | LogoutTest.tcLogout03_checkoutAfterLogout | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-LOGOUT-05 | LogoutTest.tcLogout05_cartAfterLogout | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-742 |
| TC-LOGOUT-04 | LogoutTest.tcLogout04_backAfterLogout | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-742 |
| TC-LOGOUT-06 | LogoutTest.tcLogout06_loginAgain | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("Log |
| TC-LOGOUT-02 | LogoutTest.tcLogout02_headerLoggedOut | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("Log |
| TC-ORDER-05 | OrderTest.tcOrder05_emptyFields | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("Add |
| TC-ORDER-09 | OrderTest.tcOrder09_paymentEmptyCart | tests/reports/bugs/order-3.md | Page URL expected not to match regex: .*/payment_done/\d+$ Received: https://www.automationexercise.com/payment_done/0 Call log: - Locator.expect with timeout 5 |
| TC-ORDER-07 | OrderTest.tcOrder07_pastExpiry | tests/reports/bugs/order-2.md | Page URL expected to be: https://www.automationexercise.com/payment Received: https://www.automationexercise.com/payment_done/500 Call log: - Locator.expect wit |
| TC-ORDER-03 | OrderTest.tcOrder03_registerDuringCheckout | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator("#cart_info_table").getByRole(AriaRole.LINK, new Locator.Get |
| TC-ORDER-10 | OrderTest.tcOrder10_reloadAndBack | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator("[data-qa='pay-button']") |
| TC-ORDER-06 | OrderTest.tcOrder06_nonNumericCard | tests/reports/bugs/order-1.md | Timeout 30000ms exceeded |
| TC-ORDER-01 | OrderTest.tcOrder01_registerThenOrder | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator("[data-qa='pay-button']") |
| TC-PRODUCTS-08 | ProductsTest.tcProducts08_everyIdOpens | **NEW** | [status for id 6] expected: 200 but was: 503 |
| TC-PRODUCTS-10 | ProductsTest.tcProducts10_nonNumericId | tests/reports/bugs/products-1.md | Expecting actual: "<!DOCTYPE html><html lang="en"><head> <meta http-equiv="content-type" content="text/html; charset=utf-8"> <title>Page not found at /product_d |
| TC-REGISTER-10 | RegisterTest.tcRegister10_cartKeptAfterRegistering | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("Acc |
| TC-REGISTER-08 | RegisterTest.tcRegister08_prefillAndDobBoundaries | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-742 |
| TC-REVIEWS-06 | ReviewsTest.tcReviews06_notDisplayedAfterReload | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-742 |
| TC-REVIEWS-04 | ReviewsTest.tcReviews04c_emailSpace | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-742 |
| TC-REVIEWS-04 | ReviewsTest.tcReviews04b_emailAt | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("All |
| TC-SEARCH-10 | SearchTest.tcSearch10_apiMissingParam | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("All |
| TC-SEARCH-02 | SearchTest.tcSearch02_resultsRelateToDress | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-SEARCH-07 | SearchTest.tcSearch07_ampersand | tests/reports/bugs/search-1.md | Page URL expected to match regex: ^.*/products\?search=%26$ Received: https://www.automationexercise.com/products?search=& Call log: - Locator.expect with timeo |
| TC-SEARCH-07 | SearchTest.tcSearch07_specialCharacters | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-742 |
