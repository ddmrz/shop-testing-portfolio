# Test Plan

## Objective

To verify the core functionality of the SauceDemo e-commerce application, focusing on:
- Authentication (login/logout)
- Product catalog (display, sorting)
- Cart management
- Checkout process
- Sidebar menu
- Special user scenarios

## Scope

### In Scope
- ✅ Functional testing of all user flows
- ✅ Negative testing (invalid inputs, locked users)
- ✅ UI/visual testing for special users
- ✅ Smoke testing for critical paths

### Out of Scope
- ❌ Performance/Load testing
- ❌ Security testing
- ❌ Mobile responsiveness
- ❌ API testing

## Users Tested

| User Type | Purpose |
|:---|:---|
| `standard_user` | Main functional testing |
| `locked_out_user` | Negative testing (blocked access) |
| `problem_user` | Expected issues testing |
| `performance_glitch_user` | Timing/performance testing |
| `error_user` | Error message verification |
| `visual_user` | Visual regression testing |

## Test Deliverables

- ✅ 29 test cases documented
- ✅ Bug reports (BUG-001)
- ✅ Test execution results (100% pass rate)

## Timeline

| Phase | Duration |
|:---|:---|
| Test design | 2 days |
| Test execution | 1 day |
| Bug reporting | 1 day |

---

**Created:** 2026-07-15  
**Author:** ddmrz  
**Version:** 1.0
