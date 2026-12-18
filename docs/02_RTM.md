# Requirement Traceability Matrix (RTM) – DemoQA

Live pass/fail counts are in the **RTM** sheet of `test-cases/DemoQA_Test_Cases.xlsx`.

| Req ID | Module | Requirement | Test Case IDs | Total | Pass | Fail | Coverage |
|---|---|---|---|---|---|---|---|
| REQ-01 | Text Box | User can enter Full Name, Email, Current Address and Permanent Address and see the submitted details. Email must be in a valid format; Full Name should accept only valid name characters. | TC_001 – TC_008 | 8 | 5 | 3 | Covered |
| REQ-02 | Check Box | User can expand/collapse the folder tree and select/unselect items. Parent and child selections stay in sync and the selected items are listed. | TC_009 – TC_015 | 7 | 6 | 1 | Covered |
| REQ-03 | Radio Button | User can select one option (Yes or Impressive) at a time and see the selected value. The 'No' option is disabled. | TC_016 – TC_020 | 5 | 5 | 0 | Covered |
| REQ-04 | Web Tables | User can view, add, edit, delete and search employee records. Add/Edit form validates mandatory fields, email, age and salary. | TC_021 – TC_035 | 15 | 12 | 3 | Covered |
| REQ-05 | Buttons | Double click, right click and single click buttons show the correct confirmation message. | TC_036 – TC_039 | 4 | 4 | 0 | Covered |
| REQ-06 | Practice Form | Student can submit the registration form. First Name, Last Name, Gender and a 10-digit Mobile number are mandatory; email and date of birth must be valid; submitted data is shown in a confirmation popup. | TC_040 – TC_051 | 12 | 9 | 3 | Covered |

**Total requirements:** 6 &nbsp;|&nbsp; **Total test cases:** 51 &nbsp;|&nbsp; **Requirement coverage:** 100%

## Test Case List

| TC ID | Req ID | Module | Test Case Title | Technique | Priority | Status | Bug ID |
|---|---|---|---|---|---|---|---|
| TC_001 | REQ-01 | Text Box | Verify submission with all fields valid | Positive | High | Pass |  |
| TC_002 | REQ-01 | Text Box | Verify Submit with all fields empty | Negative | Medium | Pass |  |
| TC_003 | REQ-01 | Text Box | Verify Email without '@' is rejected | Negative | High | Pass |  |
| TC_004 | REQ-01 | Text Box | Verify Email without domain extension is rejected | Negative | Medium | Pass |  |
| TC_005 | REQ-01 | Text Box | Verify submission with only Full Name | Positive | Medium | Pass |  |
| TC_006 | REQ-01 | Text Box | Verify Full Name with numbers and special characters | Negative | Low | Fail | BUG-001 |
| TC_007 | REQ-01 | Text Box | Verify Full Name with only spaces | Negative | Low | Fail | BUG-002 |
| TC_008 | REQ-01 | Text Box | Verify labels in the output box are spelled correctly | Positive | Low | Fail | BUG-003 |
| TC_009 | REQ-02 | Check Box | Verify selecting Home selects all items | Positive | High | Pass |  |
| TC_010 | REQ-02 | Check Box | Verify unselecting Home clears the selection | Positive | Medium | Pass |  |
| TC_011 | REQ-02 | Check Box | Verify expanding Home shows its child folders | Positive | Medium | Pass |  |
| TC_012 | REQ-02 | Check Box | Verify selecting one child shows parent as partially selected | Positive | Medium | Pass |  |
| TC_013 | REQ-02 | Check Box | Verify selecting all children selects the parent | Positive | Medium | Pass |  |
| TC_014 | REQ-02 | Check Box | Verify collapsing Home hides child items | Positive | Low | Pass |  |
| TC_015 | REQ-02 | Check Box | Verify node names under WorkSpace are spelled correctly | Positive | Low | Fail | BUG-004 |
| TC_016 | REQ-03 | Radio Button | Verify no option is selected by default | Positive | Low | Pass |  |
| TC_017 | REQ-03 | Radio Button | Verify selecting 'Yes' | Positive | High | Pass |  |
| TC_018 | REQ-03 | Radio Button | Verify selecting 'Impressive' | Positive | High | Pass |  |
| TC_019 | REQ-03 | Radio Button | Verify only one option can be selected at a time | Positive | Medium | Pass |  |
| TC_020 | REQ-03 | Radio Button | Verify 'No' option is disabled | Negative | Medium | Pass |  |
| TC_021 | REQ-04 | Web Tables | Verify default records are displayed | Positive | Medium | Pass |  |
| TC_022 | REQ-04 | Web Tables | Verify adding a record with valid data | Positive | High | Pass |  |
| TC_023 | REQ-04 | Web Tables | Verify Submit with all fields empty | Negative | High | Pass |  |
| TC_024 | REQ-04 | Web Tables | Verify invalid email in Add form | Negative | Medium | Pass |  |
| TC_025 | REQ-04 | Web Tables | Verify Age with alphabets | Negative | Medium | Pass |  |
| TC_026 | REQ-04 | Web Tables | Verify Salary with alphabets | Negative | Medium | Pass |  |
| TC_027 | REQ-04 | Web Tables | Verify Age = 0 is rejected | Boundary Value | Medium | Fail | BUG-005 |
| TC_028 | REQ-04 | Web Tables | Verify Age field accepts maximum 2 digits | Boundary Value | Low | Pass |  |
| TC_029 | REQ-04 | Web Tables | Verify editing a record | Positive | High | Pass |  |
| TC_030 | REQ-04 | Web Tables | Verify deleting a record | Positive | High | Pass |  |
| TC_031 | REQ-04 | Web Tables | Verify deleting a record when a new record has been added | Positive | High | Fail | BUG-006 |
| TC_032 | REQ-04 | Web Tables | Verify search by first name | Positive | Medium | Pass |  |
| TC_033 | REQ-04 | Web Tables | Verify search by department | Positive | Low | Pass |  |
| TC_034 | REQ-04 | Web Tables | Verify search with a non-existing value | Negative | Low | Fail | BUG-007 |
| TC_035 | REQ-04 | Web Tables | Verify changing rows per page | Positive | Low | Pass |  |
| TC_036 | REQ-05 | Buttons | Verify double click message | Positive | High | Pass |  |
| TC_037 | REQ-05 | Buttons | Verify right click message | Positive | High | Pass |  |
| TC_038 | REQ-05 | Buttons | Verify single click message | Positive | High | Pass |  |
| TC_039 | REQ-05 | Buttons | Verify single click on 'Double Click Me' shows no message | Negative | Low | Pass |  |
| TC_040 | REQ-06 | Practice Form | Verify form submission with all fields valid | Positive | High | Pass |  |
| TC_041 | REQ-06 | Practice Form | Verify Submit with all fields empty | Negative | High | Pass |  |
| TC_042 | REQ-06 | Practice Form | Verify submission with only mandatory fields | Positive | High | Pass |  |
| TC_043 | REQ-06 | Practice Form | Verify Mobile with 9 digits | Boundary Value | High | Pass |  |
| TC_044 | REQ-06 | Practice Form | Verify Mobile with 11 digits | Boundary Value | Medium | Pass |  |
| TC_045 | REQ-06 | Practice Form | Verify Mobile with alphabets | Negative | High | Pass |  |
| TC_046 | REQ-06 | Practice Form | Verify invalid email | Negative | Medium | Pass |  |
| TC_047 | REQ-06 | Practice Form | Verify submission without selecting Gender | Negative | High | Pass |  |
| TC_048 | REQ-06 | Practice Form | Verify City is disabled until State is selected | Positive | Medium | Pass |  |
| TC_049 | REQ-06 | Practice Form | Verify Date of Birth does not default to today's date | Negative | Low | Fail | BUG-008 |
| TC_050 | REQ-06 | Practice Form | Verify a future Date of Birth is rejected | Negative | Medium | Fail | BUG-009 |
| TC_051 | REQ-06 | Practice Form | Verify 'Close' button closes the confirmation popup | Positive | Medium | Fail | BUG-010 |
