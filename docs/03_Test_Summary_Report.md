# Test Summary Report – DemoQA

| Field | Details |
|---|---|
| Project | DemoQA – Manual Functional Testing |
| Application URL | https://demoqa.com |
| Test Cycle | Cycle 1 |
| Environment | Google Chrome on Windows |

## 1. Summary
Manual functional and UI testing was done on 6 modules of DemoQA: Text Box, Check Box, Radio Button, Web Tables, Buttons and Practice Form.
51 test cases were designed using Positive/Negative testing, Equivalence Partitioning and Boundary Value Analysis.
All 51 test cases were executed. 41 passed and 10 failed, and 10 defects were logged with screenshots.

## 2. Execution Metrics
| Metric | Count |
|---|---|
| Total test cases | 51 |
| Executed | 51 |
| Passed | 41 |
| Failed | 10 |
| Blocked | 0 |
| Not executed | 0 |
| Execution % | 100 % |
| Pass % | 80.4 % |

## 3. Module-wise Results
| Module | Total | Pass | Fail |
|---|---|---|---|
| Text Box | 8 | 5 | 3 |
| Check Box | 7 | 6 | 1 |
| Radio Button | 5 | 5 | 0 |
| Web Tables | 15 | 12 | 3 |
| Buttons | 4 | 4 | 0 |
| Practice Form | 12 | 9 | 3 |
| **Total** | **51** | **41** | **10** |

## 4. Defect Summary
| Severity | Count |
|---|---|
| Critical | 0 |
| High | 1 |
| Medium | 3 |
| Low | 6 |
| **Total** | **10** |

### High & Medium Defects
| Bug ID | Title | Severity |
|---|---|---|
| [BUG-006](../bug-reports/BUG-006.md) | Deleting a record also deletes newly added records | High |
| [BUG-005](../bug-reports/BUG-005.md) | Web Tables accepts Age 0 | Medium |
| [BUG-009](../bug-reports/BUG-009.md) | Practice Form accepts a future Date of Birth | Medium |
| [BUG-010](../bug-reports/BUG-010.md) | 'Close' button does not close the confirmation popup | Medium |

The full list is in [bug-reports/README.md](../bug-reports/README.md).

## 5. Observations
- **Web Tables** has a data-loss defect: deleting one record also removes records added in the same session.
- **Input validation gaps:** Full Name accepts special characters and spaces only; Age accepts 0; Date of Birth accepts future dates and defaults to today.
- **UI text issues:** "Permananet Address" and "Veu" are misspelled.
- **Radio Button and Buttons** modules passed all test cases.
- Mandatory field, email and mobile number validations work correctly in all forms.

## 6. Exit Criteria Status
| Criteria | Met? |
|---|---|
| 100% test cases executed | Yes |
| Every failed case has a defect with screenshot | Yes |
| Test Summary Report prepared | Yes |

## 7. Conclusion & Recommendation
Most UI elements work as expected (80.4% pass rate). The High-severity data-loss defect in Web Tables and the Date of Birth and popup defects in the Practice Form should be fixed first, followed by the validation and spelling issues. All failed cases should be re-tested in Cycle 2 after the fixes.
