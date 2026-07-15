# Test Cases — Full Documentation

## Module: Authentication (Login)

### TC-002: Login with valid creds

| Parameter | Value |
|:---|:---|
| **Priority** | High |
| **Severity** | Critical |
| **Type** | Smoke |
| **Behavior** | Positive |
| **Preconditions** | Login page is open |

| Step | Action | Data | Expected Result |
|:---|:---|:---|:---|
| 1 | Enter username | `standard_user` | Username displayed in field |
| 2 | Enter password | `secret_sauce` | Password is masked |
| 3 | Click Login | — | URL changes to `/inventory.html` |

---

### TC-005: Login with valid username and invalid password

| Parameter | Value |
|:---|:---|
| **Priority** | High |
| **Severity** | Critical |
| **Type** | Functional |
| **Behavior** | Negative |
| **Preconditions** | Login page is open |

| Step | Action | Data | Expected Result |
|:---|:---|:---|:---|
| 1 | Enter username | `standard_user` | Username displayed in field |
| 2 | Enter invalid password | `invalid password` | — |
| 3 | Click Login | — | Error: "Username and password do not match" |

**Tags:** `invalid creds` `login`

---

### TC-006: Login with invalid username

| Parameter | Value |
|:---|:---|
| **Priority** | High |
| **Severity** | Critical |
| **Type** | Functional |
| **Behavior** | Negative |
| **Preconditions** | Login page is open |

| Step | Action | Data | Expected Result |
|:---|:---|:---|:---|
| 1 | Enter invalid username | `invalid username` | Username displayed in field |
| 2 | Enter password | `secret_sauce` | — |
| 3 | Click Login | — | Error: "Username and password do not match" |

**Tags:** `invalid creds` `login`

---

### TC-007: Login with empty Username field

| Parameter | Value |
|:---|:---|
| **Priority** | High |
| **Severity** | Critical |
| **Type** | Functional |
| **Behavior** | Negative |
| **Preconditions** | Login page is open |

| Step | Action | Data | Expected Result |
|:---|:---|:---|:---|
| 1 | Leave Username empty | — | — |
| 2 | Enter password | `any_password` | — |
| 3 | Click Login | — | Error: "Username is required" |

**Tags:** `login` `empty_fields` `validation`

---

### TC-008: Login with empty Password field

| Parameter | Value |
|:---|:---|
| **Priority** | High |
| **Severity** | Critical |
| **Type** | Functional |
| **Behavior** | Negative |
| **Preconditions** | Login page is open |

| Step | Action | Data | Expected Result |
|:---|:---|:---|:---|
| 1 | Enter username | `standard_user` | Username displayed in field |
| 2 | Leave Password empty | — | — |
| 3 | Click Login | — | Error: "Password is required" |

**Tags:** `login` `empty_fields` `validation`

---

### TC-009: Login blocked for locked_out_user

| Parameter | Value |
|:---|:---|
| **Priority** | High |
| **Severity** | Critical |
| **Type** | Smoke |
| **Behavior** | Negative |
| **Preconditions** | Login page is open |

| Step | Action | Data | Expected Result |
|:---|:---|:---|:---|
| 1 | Enter username | `locked_out_user` | Username displayed in field |
| 2 | Enter password | `any_password` | — |
| 3 | Click Login | — | Error: "Sorry, this user has been locked out" |

**Tags:** `login` `negative` `blocked_user`

---

## Module: Product Catalog

### TC-010: Display of all products

| Parameter | Value |
|:---|:---|
| **Priority** | Medium |
| **Severity** | Major |
| **Type** | Smoke |
| **Behavior** | Positive |
| **Preconditions** | Logged in as `standard_user` on inventory page |

| Step | Action | Data | Expected Result |
|:---|:---|:---|:---|
| 1 | Verify catalog page is loaded | — | 6 product items displayed with images, names, descriptions and prices |

**Tags:** `catalog` `smoke` `UI` `positive`

---

### TC-011: Sorting products by name (A to Z)

| Parameter | Value |
|:---|:---|
| **Priority** | Medium |
| **Severity** | Major |
| **Type** | Functional |
| **Behavior** | Positive |
| **Preconditions** | Logged in as `standard_user` on inventory page |

| Step | Action | Data | Expected Result |
|:---|:---|:---|:---|
| 1 | Select "Name (A to Z)" from dropdown | — | Products sorted alphabetically from A to Z |

**Tags:** `sorting` `catalog` `positive`

---

### TC-012: Sorting products by name (Z to A)

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Select "Name (Z to A)" from dropdown | Products sorted alphabetically from Z to A |

**Tags:** `sorting` `positive` `catalog`

---

### TC-013: Sorting products by price (low to high)

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Select "Price (low to high)" from dropdown | Products sorted by price in ascending order |

**Tags:** `sorting` `catalog` `positive`

---

### TC-014: Sorting products by price (high to low)

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Select "Price (high to low)" from dropdown | Products sorted by price in descending order |

**Tags:** `sorting` `catalog` `positive`

---

### TC-015: Adding a product to cart from the main page

| Parameter | Value |
|:---|:---|
| **Priority** | High |
| **Severity** | Critical |
| **Type** | Functional |
| **Behavior** | Positive |
| **Preconditions** | Logged in as `standard_user` on inventory page |
| **Postconditions** | Product is in cart. Cart icon shows 1 |

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Click "Add to cart" on any product card | Button changes to "Remove". Cart icon quantity increases by 1 |

**Tags:** `cart` `catalog` `critical`

---

### TC-016: Remove a product from the cart

| Parameter | Value |
|:---|:---|
| **Priority** | High |
| **Severity** | Critical |
| **Type** | Functional |
| **Behavior** | Positive |
| **Preconditions** | At least 1 item has been added to the cart |

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Click "Remove" on the same product card | Button changes to "Add to cart". Cart icon quantity decreases by 1 |

**Tags:** `cart` `catalog` `critical`

---

### TC-031: Visual verification for visual_user

| Parameter | Value |
|:---|:---|
| **Priority** | Medium |
| **Severity** | Minor |
| **Type** | Other |
| **Behavior** | Positive |
| **Preconditions** | Logged in as `visual_user`, main page open |

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Compare display with `standard_user` (screenshots) | Screenshots taken. Differences documented |
| 2 | Check cart page visually | Layout matches expected design (or deviations noted) |
| 3 | Check checkout page visually | Visual distortions may appear: incorrect image sizes, text misalignment, wrong fonts, missing elements |

**Tags:** `visual` `special-user` `UI`

---

## Module: Cart

### TC-017: Display of products in the cart

| Parameter | Value |
|:---|:---|
| **Priority** | High |
| **Severity** | Critical |
| **Type** | Functional |
| **Behavior** | Positive |
| **Preconditions** | At least 1 item has been added to the cart |

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Click cart icon in top right corner | Cart page opens, displaying added item(s) with name, description and price |

**Tags:** `cart` `UI` `positive`

---

### TC-018: Removing a product from the cart

| Parameter | Value |
|:---|:---|
| **Priority** | High |
| **Severity** | Critical |
| **Type** | Functional |
| **Behavior** | Positive |
| **Preconditions** | At least 1 item is in the cart |

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Click "Remove" next to the item on cart page | Item is removed from the cart |

**Tags:** `cart` `UI` `positive`

---

### TC-023: "Continue Shopping" button

| Parameter | Value |
|:---|:---|
| **Priority** | Medium |
| **Severity** | Major |
| **Type** | Functional |
| **Behavior** | Positive |
| **Preconditions** | Cart page is open |

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Click "Continue Shopping" | User returns to the main product catalog page |

**Tags:** `cart` `UI` `positive`

---

## Module: Checkout

### TC-019: Proceed to checkout

| Parameter | Value |
|:---|:---|
| **Priority** | High |
| **Severity** | Critical |
| **Type** | Functional |
| **Behavior** | Positive |
| **Preconditions** | At least 1 item is in the cart |

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Click "Checkout" on cart page | "Checkout: Your Information" page opens with data entry fields |

**Tags:** `checkout` `critical` `positive`

---

### TC-020: Successful checkout

| Parameter | Value |
|:---|:---|
| **Priority** | High |
| **Severity** | Critical |
| **Type** | Functional |
| **Behavior** | Positive |
| **Preconditions** | All required fields are filled |
| **Postconditions** | Order is completed. Cart is empty |

| Step | Action | Data | Expected Result |
|:---|:---|:---|:---|
| 1 | Enter First Name | `John` | First Name displayed in field |
| 2 | Enter Last Name | `Doe` | Last Name displayed in field |
| 3 | Enter Zip/Postal Code | `12345` | Zip/Postal Code displayed in field |
| 4 | Click "Continue" | — | "Checkout: Overview" page opens with item, payment, shipping and total price |
| 5 | Click "Finish" | — | "Checkout: Complete!" page with "Thank you for your order!", "Back Home" and "Generate PDF Order" buttons |

**Tags:** `checkout` `critical` `positive`

---

### TC-021: Checkout with empty required fields

| Parameter | Value |
|:---|:---|
| **Priority** | Medium |
| **Severity** | Critical |
| **Type** | Functional |
| **Behavior** | Negative |
| **Preconditions** | Checkout form is open |

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Leave all required fields empty | — |
| 2 | Click "Continue" | Error: "First Name is required", fields highlighted as required |

**Tags:** `checkout` `empty_fields` `critical` `negative`

---

### TC-022: Cancel checkout process

| Parameter | Value |
|:---|:---|
| **Priority** | High |
| **Severity** | Critical |
| **Type** | Functional |
| **Behavior** | Positive |
| **Preconditions** | Checkout form is open |

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Click "Cancel" | User returned to the cart page |

**Tags:** `checkout` `critical` `positive`

---

### TC-024: "Back Home" button after order

| Parameter | Value |
|:---|:---|
| **Priority** | Low |
| **Severity** | Minor |
| **Type** | Functional |
| **Behavior** | Positive |
| **Preconditions** | Order has been successfully completed |

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Click "Back Home" | User returns to main catalog page. Cart is empty |

**Tags:** `checkout` `positive`

---

## Module: Sidebar Menu

### TC-025: Opening and closing the menu

| Parameter | Value |
|:---|:---|
| **Priority** | Medium |
| **Severity** | Normal |
| **Type** | Functional |
| **Behavior** | Positive |
| **Preconditions** | Logged in as any user |

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Click hamburger icon | Menu opens and displays all items |
| 2 | Click close icon | Menu is hidden |

**Tags:** `sidebar_menu` `UI` `functional`

---

### TC-026: "All Items" menu option

| Parameter | Value |
|:---|:---|
| **Priority** | Medium |
| **Severity** | Normal |
| **Type** | Functional |
| **Behavior** | Positive |
| **Preconditions** | Currently on cart/product details page, sidebar menu open |

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Select "All Items" | User redirected to main product catalog page |

**Tags:** `sidebar_menu` `UI` `functional`

---

### TC-027: "About" menu option

| Parameter | Value |
|:---|:---|
| **Priority** | Low |
| **Severity** | Trivial |
| **Type** | Functional |
| **Behavior** | Positive |
| **Preconditions** | Sidebar menu is open |

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Select "About" | External website opens in new tab. Link is working |

**Tags:** `sidebar_menu` `UI` `functional`

---

### TC-028: "Logout" menu option

| Parameter | Value |
|:---|:---|
| **Priority** | High |
| **Severity** | Critical |
| **Type** | Functional |
| **Behavior** | Positive |
| **Preconditions** | Logged in as any user, sidebar menu open |
| **Postconditions** | User is logged out. Login page is displayed |

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Select "Logout" | User logged out and redirected to login page |

**Tags:** `sidebar_menu` `logout` `UI` `functional`

---

## Module: User-Specific Testing

### TC-032: Testing problem_user

| Parameter | Value |
|:---|:---|
| **Priority** | High |
| **Severity** | Critical |
| **Type** | Functional |
| **Behavior** | Negative |
| **Preconditions** | Logged in as `problem_user` |

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Verify product image loading | Some images may not load or display incorrectly |
| 2 | Try adding a product to the cart | Adding to cart may fail or behave unpredictably |
| 3 | Try changing the sort option | Sorting may not work correctly |
| 4 | Try navigating to product details page | Product details page may not load or show incorrect data |

**Tags:** `special-user` `negative`

---

### TC-033: Testing performance_glitch_user

| Parameter | Value |
|:---|:---|
| **Priority** | Medium |
| **Severity** | Major |
| **Type** | Functional |
| **Behavior** | Positive |
| **Preconditions** | Logged in as `performance_glitch_user` |

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Add a product to the cart | Item added, but with delay of 3-5 seconds |
| 2 | Proceed to checkout | Checkout page loads, but with delay of 3-5 seconds |
| 3 | Complete the order | Order completes, but with delay of 3-5 seconds |

**Tags:** `performance` `glitch` `timing` `special-user`

---

### TC-034: Testing error_user

| Parameter | Value |
|:---|:---|
| **Priority** | High |
| **Severity** | Major |
| **Type** | Functional |
| **Behavior** | Negative |
| **Preconditions** | Logged in as `error_user`, cart is empty |

| Step | Action | Expected Result |
|:---|:---|:---|
| 1 | Try to add any product to the cart | Error: "You can only add one item at a time". Cart remains empty |
| 2 | Try changing sort to "Price (low to high)" | Sort option works correctly |
| 3 | Try navigating to product details page | Product details page opens correctly |
| 4 | Try to proceed with checkout | Checkout not possible because cart is empty |

**Tags:** `error-messages` `add-to-cart-bug` `checkout-blocked` `special-user` `negative` `error_user`

---

## Execution Summary

| TC ID | Title | Status |
|:---|:---|:---|
| TC-002 | Login with valid creds | ✅ PASSED |
| TC-005 | Login with valid username and invalid password | ✅ PASSED |
| TC-006 | Login with invalid username | ✅ PASSED |
| TC-007 | Login with empty Username field | ✅ PASSED |
| TC-008 | Login with empty Password field | ✅ PASSED |
| TC-009 | Login blocked for locked_out_user | ✅ PASSED |
| TC-010 | Display of all products | ✅ PASSED |
| TC-011 | Sorting products by name (A to Z) | ✅ PASSED |
| TC-012 | Sorting products by name (Z to A) | ✅ PASSED |
| TC-013 | Sorting products by price (low to high) | ✅ PASSED |
| TC-014 | Sorting products by price (high to low) | ✅ PASSED |
| TC-015 | Adding a product to cart from main page | ✅ PASSED |
| TC-016 | Remove a product from the cart | ✅ PASSED |
| TC-017 | Display of products in the cart | ✅ PASSED |
| TC-018 | Removing a product from the cart | ✅ PASSED |
| TC-019 | Proceed to checkout | ✅ PASSED |
| TC-020 | Successful checkout | ✅ PASSED |
| TC-021 | Checkout with empty required fields | ✅ PASSED |
| TC-022 | Cancel checkout process | ✅ PASSED |
| TC-023 | "Continue Shopping" button | ✅ PASSED |
| TC-024 | "Back Home" button after order | ✅ PASSED |
| TC-025 | Opening and closing the menu | ✅ PASSED |
| TC-026 | "All Items" menu option | ✅ PASSED |
| TC-027 | "About" menu option | ✅ PASSED |
| TC-028 | "Logout" menu option | ✅ PASSED |
| TC-031 | Visual verification for visual_user | ✅ PASSED |
| TC-032 | Testing problem_user | ✅ PASSED |
| TC-033 | Testing performance_glitch_user | ✅ PASSED |
| TC-034 | Testing error_user | ✅ PASSED |

**Pass Rate:** 29/29 = 100% ✅
