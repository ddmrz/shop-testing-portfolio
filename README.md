# Shop Testing Portfolio

> Comprehensive test documentation for the SauceDemo e-commerce application (https://www.saucedemo.com)

---

## Project Overview

This portfolio demonstrates my skills in **functional testing**, **test case design**, and **bug reporting** using a real-world e-commerce application. The project includes test cases for all critical modules: authentication, catalog, cart, checkout, sidebar menu, and user-specific scenarios.

---

## Project Statistics

| Parameter | Value |
|:---|:---|
| **Total Test Cases** | 29 |
| **Modules Covered** | 7 |
| **Smoke Tests** | 3 |
| **Functional Tests** | 25 |
| **Visual / Other Tests** | 1 |
| **Positive Scenarios** | 19 |
| **Negative Scenarios** | 10 |

### Distribution by Severity

| Severity | Count |
|:---|:---|
| Critical | 14 |
| Major | 7 |
| Normal | 4 |
| Minor | 3 |
| Trivial | 1 |

---

## Project Structure


---

## Test Cases (Quick Overview)

| ID | Title | Module | Type | Tags |
|:---|:---|:---|:---|:---|
| TC‑002 | Login with valid creds | Auth | Smoke | `critical` `positive` |
| TC‑005 | Login with valid username and invalid password | Auth | Functional | `invalid creds` `negative` |
| TC‑006 | Login with invalid username | Auth | Functional | `invalid creds` `negative` |
| TC‑007 | Login with empty Username field | Auth | Functional | `validation` `negative` |
| TC‑008 | Login with empty Password field | Auth | Functional | `validation` `negative` |
| TC‑009 | Login blocked for locked_out_user | Auth | Smoke | `blocked_user` `negative` |
| TC‑010 | Display of all products | Catalog | Smoke | `catalog` `UI` `positive` |
| TC‑011 | Sorting products by name (A to Z) | Catalog | Functional | `sorting` `positive` |
| TC‑012 | Sorting products by name (Z to A) | Catalog | Functional | `sorting` `positive` |
| TC‑013 | Sorting products by price (low to high) | Catalog | Functional | `sorting` `positive` |
| TC‑014 | Sorting products by price (high to low) | Catalog | Functional | `sorting` `positive` |
| TC‑015 | Adding a product to cart from main page | Catalog | Functional | `cart` `critical` `positive` |
| TC‑016 | Remove a product from the cart | Catalog | Functional | `cart` `critical` `positive` |
| TC‑017 | Display of products in the cart | Cart | Functional | `cart` `UI` `positive` |
| TC‑018 | Removing a product from the cart | Cart | Functional | `cart` `UI` `positive` |
| TC‑019 | Proceed to checkout | Checkout | Functional | `checkout` `critical` `positive` |
| TC‑020 | Successful checkout | Checkout | Functional | `checkout` `critical` `positive` |
| TC‑021 | Checkout with empty required fields | Checkout | Functional | `checkout` `negative` |
| TC‑022 | Cancel checkout process | Checkout | Functional | `checkout` `critical` `positive` |
| TC‑023 | "Continue Shopping" button | Cart | Functional | `cart` `UI` `positive` |
| TC‑024 | "Back Home" button after order | Checkout | Functional | `checkout` `positive` |
| TC‑025 | Opening and closing the menu | Sidebar | Functional | `sidebar_menu` `UI` |
| TC‑026 | "All Items" menu option | Sidebar | Functional | `sidebar_menu` `UI` |
| TC‑027 | "About" menu option | Sidebar | Functional | `sidebar_menu` `UI` |
| TC‑028 | "Logout" menu option | Sidebar | Functional | `logout` `critical` `positive` |
| TC‑031 | Visual verification for visual_user | Catalog | Other | `visual` `special-user` `UI` |
| TC‑032 | Testing problem_user | User-Specific | Functional | `problem_user` `negative` |
| TC‑033 | Testing performance_glitch_user | User-Specific | Functional | `performance` `glitch` `timing` |
| TC‑034 | Testing error_user | User-Specific | Functional | `error_user` `negative` |

**Full test cases:** [test-cases/login-tests.md](test-cases/login-tests.md)

---

## Bug Reports

| ID | Title | Priority | Severity | Status |
|:---|:---|:---|:---|:---|
| [BUG-001](bug-reports/BUG-001-reset-app-state.md) | Reset App State — UI inconsistency | Medium | Minor | Reported |

---

## Tools Used

| Tool | Purpose |
|:---|:---|
| **Qase.io** | Test case management |
| **Markdown** | Documentation |
| **Git & GitHub** | Version control & portfolio hosting |
| **GitHub Pages** | Hosting static reports (optional) |
| **JSON** | Test case export format |

---

## Contact

- **GitHub:** [github.com/ddmrz](https://github.com/ddmrz)
- **Email:** stepan.zabolotny@gmail.com

---

