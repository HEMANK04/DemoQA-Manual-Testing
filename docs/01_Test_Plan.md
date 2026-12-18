# Test Plan – DemoQA Web Application

| Field | Details |
|---|---|
| Project | DemoQA – Manual Functional Testing |
| Application URL | https://demoqa.com |
| Document Version | 1.0 |
| Prepared By | Hemank |
| Test Type | Manual – Functional, UI, Negative, Boundary |

---

## 1. Introduction
DemoQA (by ToolsQA) is a practice website with common web UI elements: text boxes, check boxes, radio buttons, web tables, buttons and a student registration form.
This test plan covers manual functional and UI testing of these elements.

## 2. Objectives
- Check that each UI element works as an end user expects.
- Check that forms reject invalid and missing input.
- Find defects, report them clearly with evidence, and track them.
- Show requirement coverage through a Requirement Traceability Matrix (RTM).

## 3. Scope

### 3.1 In Scope
| Module | Features Covered |
|---|---|
| Text Box | Valid submission, empty form, email validation, name validation, output labels |
| Check Box | Select/unselect all, expand/collapse, partial selection, parent auto-select, labels |
| Radio Button | Default state, select options, single selection, disabled option |
| Web Tables | View, add, edit, delete, search, pagination, form validation (email, age, salary) |
| Buttons | Double click, right click, single click, wrong action |
| Practice Form | Valid submission, mandatory fields, mobile/email validation, date of birth, state/city dropdowns, confirmation popup |

### 3.2 Out of Scope
- Links, Broken Links, Upload/Download, Dynamic Properties
- Alerts, Frames, Widgets, Interactions and Book Store sections
- Performance, security and API testing
- Cross-browser and mobile testing
- Automation testing

## 4. Test Approach
| Item | Approach |
|---|---|
| Testing type | Black-box functional testing, UI testing, negative testing |
| Test design techniques | **Equivalence Partitioning (EP)** – valid vs invalid classes for email, name, age, salary and mobile<br>**Boundary Value Analysis (BVA)** – mobile 9 / 10 / 11 digits, age 0 and 3 digits<br>**Positive / Negative testing** for every form |
| Test levels | System testing |
| Defect process | New → Open → Fixed → Retest → Closed (or Rejected / Deferred) |

## 5. Test Environment
| Item | Details |
|---|---|
| Application | DemoQA (public demo site) |
| Browser | Google Chrome (latest) |
| OS | Windows |
| Tools | MS Excel (test cases, RTM, bug log), screenshots, GitHub |
| Test data | Dummy data only |

## 6. Entry Criteria
- Application URL is accessible.
- Test cases are written and reviewed.
- Browser and internet are ready.

## 7. Exit Criteria
- 100% of planned test cases are executed.
- All failed test cases have a logged defect with a screenshot.
- Test Summary Report is prepared.

## 8. Suspension & Resumption Criteria
- **Suspend** if the site is down or a module does not load.
- **Resume** when the site is available again.

## 9. Deliverables
| Deliverable | Location |
|---|---|
| Test Plan | `docs/01_Test_Plan.md` |
| Test Cases (51) | `test-cases/DemoQA_Test_Cases.xlsx` → sheet *Test Cases* |
| Requirement Traceability Matrix | `docs/02_RTM.md` and Excel sheet *RTM* |
| Bug Reports | `bug-reports/` and Excel sheet *Bug Log* |
| Test Summary Report | `docs/03_Test_Summary_Report.md` and Excel sheet *Summary* |
| Screenshots | `screenshots/` |

## 10. Severity & Priority Definitions
| Severity | Meaning |
|---|---|
| Critical | Main feature broken, no workaround |
| High | Feature gives a wrong result or loses data |
| Medium | Feature works but validation or behaviour is wrong |
| Low | Cosmetic, spelling or minor UI issue |

## 11. Risks & Mitigation
| Risk | Mitigation |
|---|---|
| Ads on the site may cover elements | Scroll or close ads before the step |
| Site layout may change | Re-check locators/steps before each cycle |
| No official requirement document | Expected results based on standard web form behaviour (see Assumptions) |

## 12. Assumptions
- DemoQA does not publish a requirement specification. Requirements (REQ-01 to REQ-06) were written from the visible UI and common web form rules, for example "a name should not be only spaces" and "date of birth cannot be in the future".
- Data on DemoQA resets on page refresh, so each test starts from the default state.
