# DemoQA – Manual Testing Project

Manual functional and UI testing of **[DemoQA](https://demoqa.com)**, a practice website by ToolsQA with common web elements and a student registration form.
The project covers the full manual testing life cycle (STLC): test planning, test case design, execution, defect reporting with screenshots, traceability and test summary reporting.

![Type](https://img.shields.io/badge/Testing-Manual-blue) ![Cases](https://img.shields.io/badge/Test%20Cases-51-green) ![Bugs](https://img.shields.io/badge/Bugs%20Found-10-red) ![Modules](https://img.shields.io/badge/Modules-6-orange) ![Coverage](https://img.shields.io/badge/Requirement%20Coverage-100%25-brightgreen)

---

## 📌 Project Overview
| Item | Details |
|---|---|
| Application | DemoQA (web elements and forms practice site) |
| Testing Type | Manual – Functional, UI, Negative, Boundary Value |
| Modules | Text Box, Check Box, Radio Button, Web Tables, Buttons, Practice Form |
| Test Cases | 51 (29 Positive, 18 Negative, 4 Boundary Value) |
| Techniques | Equivalence Partitioning, Boundary Value Analysis, Positive & Negative testing |
| Tools | MS Excel, Google Chrome, GitHub |

## 📂 Project Structure
```
DemoQA-Manual-Testing/
├── README.md
├── docs/
│   ├── 01_Test_Plan.md              # Scope, approach, entry/exit criteria, risks
│   ├── 02_RTM.md                    # Requirement Traceability Matrix
│   └── 03_Test_Summary_Report.md    # Final execution report
├── test-cases/
│   ├── DemoQA_Test_Cases.xlsx       # Test Cases, RTM, Bug Log, Summary (auto-calculated)
│   └── DemoQA_Test_Cases.csv        # Same test cases, viewable directly on GitHub
├── bug-reports/
│   ├── README.md                    # List of all 10 bugs
│   ├── BUG-001.md ... BUG-010.md    # Detailed bug reports
│   └── Bug_Report_Template.md
└── screenshots/                     # BUG-001.jpg ... BUG-010.jpg
```

## 🧪 Modules & Test Coverage
| Req ID | Module | Test Cases | Key Scenarios |
|---|---|---|---|
| REQ-01 | Text Box | TC_001 – TC_008 | Valid submit, empty form, email validation, name validation, output labels |
| REQ-02 | Check Box | TC_009 – TC_015 | Select/unselect all, expand/collapse, partial and parent selection, labels |
| REQ-03 | Radio Button | TC_016 – TC_020 | Default state, Yes/Impressive, single selection, disabled 'No' |
| REQ-04 | Web Tables | TC_021 – TC_035 | Add, edit, delete, search, pagination, email/age/salary validation |
| REQ-05 | Buttons | TC_036 – TC_039 | Double click, right click, single click |
| REQ-06 | Practice Form | TC_040 – TC_051 | Mandatory fields, mobile BVA, email, date of birth, state/city, popup |

## 🎯 Test Design Techniques Used
- **Equivalence Partitioning:** valid vs invalid classes for email, name, age, salary and mobile number.
- **Boundary Value Analysis:** mobile number with 9 / 10 / 11 digits, age `0` and 3-digit age.
- **Positive & Negative Testing:** every form is tested with valid data and with invalid or missing data.

## 📈 Test Execution Results
| Executed | Passed | Failed | Pass % | Defects Logged |
|---|---|---|---|---|
| 51 / 51 | 41 | 10 | 80.4% | 10 (1 High, 3 Medium, 6 Low) |

**Key findings:** deleting a Web Tables record also deletes newly added records (data loss), the Practice Form accepts a future date of birth and its popup 'Close' button does not work, Age accepts 0, and there are spelling mistakes in the UI.

Full details: [Test Summary Report](docs/03_Test_Summary_Report.md) · [Bug Reports](bug-reports/README.md)

## 🐞 Defect Life Cycle
`New → Open → Fixed → Retest → Closed` (or `Rejected` / `Deferred`)

## 🛠️ Skills Demonstrated
STLC · Test Planning · Test Case Design · EP & BVA · Functional & UI Testing · Negative Testing · Defect Reporting · RTM · Test Reporting

## 👤 Author
**Hemank** – QA / Software Tester · [GitHub](https://github.com/HEMANK04)
