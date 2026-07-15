# BUG-001: Reset App State does not fully reset the application state

---

## Basic Information

| Parameter | Value |
|:---|:---|
| **ID** | BUG-001 |
| **Priority** | Medium |
| **Severity** | Minor |
| **Status** | Reported |
| **Type** | Functional / UI |
| **Component** | Sidebar Menu → Reset App State |
| **Found in Version** | v2.1.0 (SauceDemo) |
| **Reported by** | ddmrz |
| **Date Found** | 2026-07-15 |

---

## Summary

When using the **"Reset App State"** option from the sidebar menu, the application performs a **partial state reset**:

- ✅ Cart is cleared (icon shows `0`)
- ❌ **"Remove"** buttons remain visible on product cards
- ❌ Selected sorting **does not reset** to default value
- ❌ **"Remove"** buttons become **non-functional** (clicking does nothing)

This creates a **visual inconsistency** and misleads the user about the actual application state.

---

## Steps to Reproduce

| Step | Action | Expected Result | Actual Result |
|:---|:---|:---|:---|
| 1 | Log in as `standard_user` | Successful login to catalog page | ✅ |
| 2 | Add **2 items** to cart (e.g., Backpack and Bike Light) | Buttons change to `"Remove"`, cart icon shows `2` | ✅ |
| 3 | Change sorting to `"Price (low to high)"` | Products sorted by price (ascending) | ✅ |
| 4 | Open sidebar menu (hamburger icon) | Menu opens | ✅ |
| 5 | Click **"Reset App State"** | Cart clears, sorting resets, buttons become `"Add to cart"` | ❌ Partial |
| 6 | Check cart icon | `0` | ✅ |
| 7 | Check buttons on product cards | `"Add to cart"` | ❌ Still show `"Remove"` |
| 8 | Check sorting dropdown | `"Name (A to Z)"` (default) | ❌ Still shows `"Price (low to high)"` |
| 9 | Click any `"Remove"` button | Button changes to `"Add to cart"` | ❌ Nothing happens |

---

## Environment

| Parameter | Value |
|:---|:---|
| **URL** | https://www.saucedemo.com |
| **Browser** | Google Chrome 115.0.5790.171 |
| **OS** | Windows 11 Pro (22H2) |
| **Screen Resolution** | 1920x1080 |
| **User** | `standard_user` |

---

## Additional Observations

| Checked | Result |
|:---|:---|
| Cart cleared | ✅ Yes |
| Sorting reset | ❌ No |
| Buttons reset on cards | ❌ No |
| `"Remove"` buttons work after reset | ❌ No (buttons are inactive) |
| Behavior after page refresh | ✅ Everything returns to normal |

---

## Recommendations for Fix

1. **State reset should be complete:**
   - Clear the cart
   - Reset sorting to `"Name (A to Z)"`
   - Change all buttons to `"Add to cart"`
   - Update cart icon

2. **Additional improvements:**
   - Add animation or notification confirming successful reset
   - Auto-close sidebar menu after clicking `"Reset App State"`

---

## Related Test Cases

- **TC-028:** Logout menu option
- **TC-025:** Opening and closing the menu

---

## History

| Date | Action | Author |
|:---|:---|:---|
| 2026-07-15 | Bug report created | ddmrz |
| 2026-07-16 | Sent to development team | - |

---

## Tags

`UI` `inconsistency` `sidebar` `reset-app-state` `known-issue` `visual-bug`

---

## Status

- [ ] Open
- [ ] In Progress
- [x] Reported
- [ ] Fixed
- [ ] Verified
- [ ] Closed

---

**Reported by:** ddmrz  
**Role:** QA Engineer  
**Contact:** stepan.zabolotny@gmail.com  
**Date:** 2026-07-15
