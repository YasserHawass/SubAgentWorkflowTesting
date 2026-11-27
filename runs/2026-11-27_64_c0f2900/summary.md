# Test run 🔴 red

Commit `c0f2900` · 2026-11-27T11:53:09+00:00 · [workflow run](https://github.com/YasserHawass/SubAgentWorkflowTesting/actions/runs/45990887620)

**158 passed · 36 failed · 0 skipped** (25 new, 11 known product bugs)

| Class | Passed | Failed | Skipped |
|---|---|---|---|
| AccountApiTest | 12 | 0 | 0 |
| AuthApiTest | 10 | 1 | 0 |
| BrandsApiTest | 6 | 0 | 0 |
| BrandsTest | 9 | 0 | 0 |
| CartTest | 11 | 4 | 0 |
| CategoriesTest | 7 | 3 | 0 |
| CheckoutTest | 7 | 3 | 0 |
| ContactUsTest | 11 | 0 | 0 |
| InvoiceTest | 2 | 6 | 0 |
| LoginTest | 11 | 1 | 0 |
| LogoutTest | 7 | 1 | 0 |
| OrderTest | 3 | 7 | 0 |
| ProductsApiTest | 6 | 0 | 0 |
| ProductsTest | 8 | 3 | 0 |
| RegisterTest | 11 | 1 | 0 |
| ReviewsTest | 10 | 2 | 0 |
| ScrollTest | 5 | 1 | 0 |
| SearchApiTest | 7 | 0 | 0 |
| SearchTest | 8 | 3 | 0 |
| SmokeSanityTest | 1 | 0 | 0 |
| SubscriptionTest | 6 | 0 | 0 |

## Failures

| TC id | Test | Known bug | Message |
|---|---|---|---|
| TC-APIAUTH-04 | AuthApiTest.tcApiAuth04_missingPasswordReturns400 | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-CART-09 | CartTest.tcCart09c_quantityNonNumeric | tests/reports/bugs/cart-2.md | Expecting actual: 503 to be less than: 500 |
| TC-CART-12 | CartTest.tcCart12_differentQuantities | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator(".features_items .product-image-wrapper").first().locator(". |
| TC-CART-06 | CartTest.tcCart06_removeProducts | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator(".features_items .product-image-wrapper").first().locator(". |
| TC-CART-02 | CartTest.tcCart02_viewCartFromModal | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator(".features_items .product-image-wrapper").first().locator(". |
| TC-CATEGORIES-08 | CategoriesTest.tcCategories08_everySubcategoryLinkResolves | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-162 |
| TC-CATEGORIES-07 | CategoriesTest.tcCategories07a_malformedIdAbc | tests/reports/bugs/categories-1.md | Expecting actual: "<!DOCTYPE html><html lang="en"><head> <meta http-equiv="content-type" content="text/html; charset=utf-8"> <title>Page not found at /category_ |
| TC-CATEGORIES-07 | CategoriesTest.tcCategories07c_malformedIdMinusOne | tests/reports/bugs/categories-1.md | Expecting actual: "<!DOCTYPE html><html lang="en"><head> <meta http-equiv="content-type" content="text/html; charset=utf-8"> <title>Page not found at /category_ |
| TC-CHECKOUT-09 | CheckoutTest.tcCheckout09_guestDirect | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("Add |
| TC-CHECKOUT-02 | CheckoutTest.tcCheckout02_promptLeadsToLoginCartKept | **NEW** | Locator expected to contain text: Logged in as AE Tester 1795779313654-28 Received: <element(s) not found> Call log: - Locator.expect with timeout 5000ms - wait |
| TC-CHECKOUT-08 | CheckoutTest.tcCheckout08_emptyCartLoggedIn | **NEW** | Locator expected to contain text: Logged in as AE Tester 1795779328609-29 Received: <element(s) not found> Call log: - Locator.expect with timeout 5000ms - wait |
| TC-INVOICE-05 | InvoiceTest.tcInvoice05_directFetchSameSession | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator("[data-qa='pay-button']") |
| TC-INVOICE-04 | InvoiceTest.tcInvoice04_continueAfterDownload | **NEW** | Locator expected to contain text: Logged in as AE Tester 1795779873685-55 Received: <element(s) not found> Call log: - Locator.expect with timeout 5000ms - wait |
| TC-INVOICE-02 | InvoiceTest.tcInvoice02_contentHasNameAndTotal | **NEW** | Timeout 30000ms exceeded |
| TC-INVOICE-08 | InvoiceTest.tcInvoice08_forgedAmount | tests/reports/bugs/invoice-2.md | Locator expected to contain text: Logged in as AE Tester 1795779944218-58 Received: <element(s) not found> Call log: - Locator.expect with timeout 5000ms - wait |
| TC-INVOICE-07 | InvoiceTest.tcInvoice07_noSession | tests/reports/bugs/invoice-1.md | Expecting actual: "Hi , Your total purchase amount is 500. Thank you" not to contain: "purchase amount is 500" |
| TC-INVOICE-03 | InvoiceTest.tcInvoice03_twiceIdentical | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-LOGIN-03 | LoginTest.tcLogin03_wrongPasswordRejected | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByText("Your email or password is incorrect!") |
| TC-LOGOUT-08 | LogoutTest.tcLogout08_logoutWhileLoggedOut | tests/reports/bugs/logout-1.md | Expecting actual: "KeyError at /logout" not to contain: "KeyError" |
| TC-ORDER-05 | OrderTest.tcOrder05_emptyFields | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-ORDER-09 | OrderTest.tcOrder09_paymentEmptyCart | tests/reports/bugs/order-3.md | Page URL expected not to match regex: .*/payment_done/\d+$ Received: https://www.automationexercise.com/payment_done/0 Call log: - Locator.expect with timeout 5 |
| TC-ORDER-07 | OrderTest.tcOrder07_pastExpiry | tests/reports/bugs/order-2.md | Page URL expected to be: https://www.automationexercise.com/payment Received: https://www.automationexercise.com/payment_done/500 Call log: - Locator.expect wit |
| TC-ORDER-03 | OrderTest.tcOrder03_registerDuringCheckout | **NEW** | Timeout 30000ms exceeded |
| TC-ORDER-10 | OrderTest.tcOrder10_reloadAndBack | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for locator("[data-qa='pay-button']") |
| TC-ORDER-06 | OrderTest.tcOrder06_nonNumericCard | tests/reports/bugs/order-1.md | Page URL expected to be: https://www.automationexercise.com/payment Received: https://www.automationexercise.com/payment_done/500 Call log: - Locator.expect wit |
| TC-ORDER-01 | OrderTest.tcOrder01_registerThenOrder | **NEW** | Locator expected to contain text: Logged in as AE Tester 1795779706923-50 Received: <element(s) not found> Call log: - Locator.expect with timeout 5000ms - wait |
| TC-PRODUCTS-07 | ProductsTest.tcProducts07_quantityInput | **NEW** | com.google.gson.stream.MalformedJsonException: Use JsonReader.setStrictness(Strictness.LENIENT) to accept malformed JSON at line 1 column 20 path $ See https:// |
| TC-PRODUCTS-08 | ProductsTest.tcProducts08_everyIdOpens | **NEW** | [status for id 5] expected: 200 but was: 503 |
| TC-PRODUCTS-10 | ProductsTest.tcProducts10_nonNumericId | tests/reports/bugs/products-1.md | Expecting actual: "<!DOCTYPE html><html lang="en"><head> <meta http-equiv="content-type" content="text/html; charset=utf-8"> <title>Page not found at /product_d |
| TC-REGISTER-09 | RegisterTest.tcRegister09_sessionPersists | **NEW** | Locator expected to contain text: Logged in as AE Tester 1795779113516-14 Received: <element(s) not found> Call log: - Locator.expect with timeout 5000ms - wait |
| TC-REVIEWS-06 | ReviewsTest.tcReviews06_notDisplayedAfterReload | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByRole(AriaRole.LINK, new Page.GetByRoleOptions().setName("Write  |
| TC-REVIEWS-04 | ReviewsTest.tcReviews04c_emailSpace | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-162 |
| TC-SCROLL-01 | ScrollTest.tcScroll01_withArrow | **NEW** | Locator expected to be in viewport Call log: - Locator.expect with timeout 5000ms - waiting for locator("#slider-carousel .item.active").getByRole(AriaRole.HEAD |
| TC-SEARCH-06 | SearchTest.tcSearch06_emptySearch | **NEW** | Error { message='Timeout 30000ms exceeded. name='TimeoutError stack='TimeoutError: Timeout 30000ms exceeded. at ProgressController.run (/tmp/playwright-java-162 |
| TC-SEARCH-07 | SearchTest.tcSearch07_ampersand | tests/reports/bugs/search-1.md | Page URL expected to match regex: ^.*/products\?search=%26$ Received: https://www.automationexercise.com/products?search=& Call log: - Locator.expect with timeo |
| TC-SEARCH-07 | SearchTest.tcSearch07_specialCharacters | **NEW** | Locator expected to be visible Call log: - Locator.expect with timeout 5000ms - waiting for getByRole(AriaRole.HEADING, new Page.GetByRoleOptions().setName("Sea |
