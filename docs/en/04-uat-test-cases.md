# MeraTrade - 04 UAT Test Cases

Excel version: [04-uat-test-cases.xlsx](04-uat-test-cases.xlsx). Testers record actual results and statuses there.

## 1. UAT Plan

| Item | Details |
| --- | --- |
| **Objective** | Users confirm that the system works as specified in the [SRS](02-srs.md). |
| **Scope** | 11 user stories with [39 acceptance criteria](03-user-stories.md), checked by 18 test cases. [SRS Appendix A](02-srs.md#appendix-a-requirements-traceability-matrix-rtm) traces each requirement to its test cases. |
| **Timing** | After the technical test by IT/QA and before go-live. |
| **Testers** | Employees, approvers, Finance Officers, and the System Administrator. The BA prepares the data and records the results. |
| **Entry criteria** | The requirements are approved. The test environment, the test data, and the real import template of the accounting software are available. |
| **Exit criteria** | All High-priority test cases pass. No open defect blocks a Must requirement. |
| **Defect handling** | Record the test case ID and the severity. A deviation from the requirements is a defect; a new need is a change request. |
| **Sign-off** | The Finance Manager signs off UAT. The CFO approves go-live. |
| **Outside UAT** | IT/QA test separately: SSO, requests sent outside the user interface, two people acting at the same time, response time, and email delivery failures. |

## 2. Execution Summary

UAT has not been run.

| Priority | Not run | Pass | Fail | Blocked | Total |
| --- | --- | --- | --- | --- | --- |
| High | 14 | 0 | 0 | 0 | 14 |
| Medium | 4 | 0 | 0 | 0 | 4 |
| **Total** | 18 | 0 | 0 | 0 | 18 |

## 3. Test Case List

| ID | Scenario | Priority | Status |
| --- | --- | --- | --- |
| [TC-01](#tc-01) | Main flow, from submission to payment | High | Not run |
| [TC-02](#tc-02) | Total exactly at the threshold | High | Not run |
| [TC-03](#tc-03) | Total above the threshold | High | Not run |
| [TC-04](#tc-04) | Missing receipt and missing data | High | Not run |
| [TC-05](#tc-05) | Over limit and late submission | Medium | Not run |
| [TC-06](#tc-06) | Same invoice as another employee’s claim | High | Not run |
| [TC-07](#tc-07) | Similar but valid expenses | Medium | Not run |
| [TC-08](#tc-08) | Return at Level 2 and resubmission | High | Not run |
| [TC-09](#tc-09) | Withdrawal while the approver has the claim open | Medium | Not run |
| [TC-10](#tc-10) | Employee without a line manager | High | Not run |
| [TC-11](#tc-11) | Claim without a GL account code | High | Not run |
| [TC-12](#tc-12) | Waiting for the import result, then a failed import | High | Not run |
| [TC-13](#tc-13) | Payment recorded twice | High | Not run |
| [TC-14](#tc-14) | Finance Manager submits a claim | High | Not run |
| [TC-15](#tc-15) | Finance Officer submits a claim | High | Not run |
| [TC-16](#tc-16) | Claim tracking and access rights | High | Not run |
| [TC-17](#tc-17) | Change of the approval threshold | Medium | Not run |
| [TC-18](#tc-18) | Finance Officer opens a claim they approved | High | Not run |

## 4. Test Case Details

### TC-01

**Main flow, from submission to payment** · High

| Preconditions | Steps | Expected results |
| --- | --- | --- |
| The taxi rides are below the receipt threshold and the category has a GL account code. | 1. An submits a claim with two taxi rides, 150,000 and 120,000 VND.<br>2. Bình approves it.<br>3. Hoa verifies it, exports the CSV file, and records “Imported”.<br>4. Hoa enters the payment date and reference. | • The total is 270,000 VND and only Level 1 is needed.<br>• The claim moves through Pending Approval, Finance Review, Finance Verified, and Paid.<br>• The CSV file has 2 rows. The claim cannot be exported again once it is Imported.<br>• An receives an email about the payment. |

[↑ Back to the list](#3-test-case-list)

### TC-02

**Total exactly at the threshold** · High

| Preconditions | Steps | Expected results |
| --- | --- | --- |
| The Level 2 threshold is 5,000,000 VND. | 1. An submits 4 hotel nights at 1,250,000 VND each (total 5,000,000 VND).<br>2. Bình approves it. | • Only Level 1 is needed, because the total is not above the threshold.<br>• The claim moves to Finance Review. |

[↑ Back to the list](#3-test-case-list)

### TC-03

**Total above the threshold** · High

| Preconditions | Steps | Expected results |
| --- | --- | --- |
| The Level 2 threshold is 5,000,000 VND. | 1. An submits 3 hotel nights at 1,400,000 VND each and one client entertainment line of 2,000,000 VND (total 6,200,000 VND).<br>2. Bình approves it.<br>3. Châu approves it. | • Step 1: Bình receives an email.<br>• Step 2: the claim stays in Pending Approval and goes to Châu. Châu receives an email.<br>• Step 3: the claim moves to Finance Review. |

[↑ Back to the list](#3-test-case-list)

### TC-04

**Missing receipt and missing data** · High

| Preconditions | Steps | Expected results |
| --- | --- | --- |
| Meals on business trips need a receipt above 200,000 VND. | 1. An creates a meal line of 350,000 VND and attaches a DOCX file.<br>2. An adds another line without an amount.<br>3. An submits the claim. | • Step 1: the DOCX file is refused.<br>• Step 3: the claim is not submitted. The missing receipt and the missing amount are shown at the same time, next to each line. |

[↑ Back to the list](#3-test-case-list)

### TC-05

**Over limit and late submission** · Medium

| Preconditions | Steps | Expected results |
| --- | --- | --- |
| The hotel limit is 1,500,000 VND per line. The deadline is 30 days after the expense date. | 1. An submits one hotel night of 1,700,000 VND and a taxi ride from 36 days ago, without a justification.<br>2. An enters a justification for both lines and submits again.<br>3. Bình opens the claim. | • Step 1: the claim cannot be submitted. The lines are flagged Over limit and Late.<br>• Step 2: the claim is submitted.<br>• Step 3: Bình sees the expense lines, receipts, flags, and justifications. |

[↑ Back to the list](#3-test-case-list)

### TC-06

**Same invoice as another employee’s claim** · High

| Preconditions | Steps | Expected results |
| --- | --- | --- |
| An has a Paid claim that contains a meal invoice. | 1. Minh submits a meal line of 450,000 VND with the same invoice.<br>2. Minh selects “Go back and edit”, then submits again and selects “Submit anyway”.<br>3. Bình opens the claim and approves it.<br>4. Hoa opens the claim and selects “Confirmed duplicate”.<br>5. Hoa selects Reject without a comment, then enters a comment and selects Reject. | • Step 1: Minh sees the warning but not An’s claim.<br>• Step 2: the first time, the claim is not submitted and can be edited; the second time, it is submitted.<br>• Step 3: Bình sees the details of the matching line.<br>• Step 4: Verify is locked before and after the decision. Hoa can only return or reject the claim.<br>• Step 5: the claim cannot be rejected without a comment. With a comment, it moves to Rejected and Minh receives an email with the comment. |

[↑ Back to the list](#3-test-case-list)

### TC-07

**Similar but valid expenses** · Medium

| Preconditions | Steps | Expected results |
| --- | --- | --- |
| The taxi rides are below the receipt threshold. | 1. An submits two taxi rides on the same day, 180,000 VND each, and selects “Submit anyway”.<br>2. Bình approves the claim.<br>3. Hoa selects “Not a duplicate” for each line, then selects Verify. | • Step 1: the claim is submitted and both lines are flagged Potential duplicate.<br>• Step 3: once both lines have a decision, Hoa can verify the claim. |

[↑ Back to the list](#3-test-case-list)

### TC-08

**Return at Level 2 and resubmission** · High

| Preconditions | Steps | Expected results |
| --- | --- | --- |
| A 6,200,000 VND claim from An has been approved by Bình and is waiting for Châu. | 1. Châu selects Return without a comment.<br>2. Châu enters a comment and selects Return.<br>3. An opens the claim, edits it, and resubmits it. | • Step 1: the claim cannot be returned.<br>• Step 2: the claim moves to Returned. An receives an email with the comment.<br>• Step 3: An sees the comment and can edit the claim. The resubmitted claim goes to Bình at Level 1, not straight back to Châu. |

[↑ Back to the list](#3-test-case-list)

### TC-09

**Withdrawal while the approver has the claim open** · Medium

| Preconditions | Steps | Expected results |
| --- | --- | --- |
| A claim from An is in Pending Approval. Bình has it open. | 1. An withdraws the claim.<br>2. Bình selects Approve on the open page.<br>3. An cancels the claim. | • Step 1: the claim goes back to Draft.<br>• Step 2: Bình’s action is refused.<br>• Step 3: the claim moves to Cancelled and cannot be submitted again. |

[↑ Back to the list](#3-test-case-list)

### TC-10

**Employee without a line manager** · High

| Preconditions | Steps | Expected results |
| --- | --- | --- |
| Lan has no line manager. | 1. Lan submits a taxi claim of 100,000 VND.<br>2. The System Administrator assigns a line manager to Lan.<br>3. Lan submits the claim again. | • Step 1: the claim cannot be submitted, and Lan is told to contact the System Administrator.<br>• Step 3: the claim goes to the assigned line manager. |

[↑ Back to the list](#3-test-case-list)

### TC-11

**Claim without a GL account code** · High

| Preconditions | Steps | Expected results |
| --- | --- | --- |
| Two claims are in Finance Verified. One has a Training line, a category without a GL account code. | 1. Hoa selects both claims and creates the CSV file. | • The claim without the code is excluded, with a reason.<br>• The file contains only the other claim, which moves to Pending Import Result. |

[↑ Back to the list](#3-test-case-list)

### TC-12

**Waiting for the import result, then a failed import** · High

| Preconditions | Steps | Expected results |
| --- | --- | --- |
| A claim is in Pending Import Result. | 1. Hoa opens the claim.<br>2. Hoa records “Not imported” with the reason “Cost center not found”.<br>3. Hoa returns the claim with a comment. | • Step 1: the claim cannot be exported again, returned, or paid.<br>• Step 2: the export status is Import Failed. The claim can be exported again but not paid.<br>• Step 3: the claim moves to Returned. The employee sees the comment and can edit and resubmit the claim. |

[↑ Back to the list](#3-test-case-list)

### TC-13

**Payment recorded twice** · High

| Preconditions | Steps | Expected results |
| --- | --- | --- |
| A claim is Imported. Hoa has it open in two tabs. | 1. Hoa records the payment in the first tab.<br>2. Hoa records it again in the second tab. | • Step 1: the claim moves to Paid.<br>• Step 2: the action is refused. The history shows only one payment. |

[↑ Back to the list](#3-test-case-list)

### TC-14

**Finance Manager submits a claim** · High

| Preconditions | Steps | Expected results |
| --- | --- | --- |
| Châu’s line manager is Dũng. | 1. Châu submits a claim of 6,000,000 VND.<br>2. Châu opens the submitted claim.<br>3. Dũng approves it once. | • Step 1: both levels are assigned to Dũng.<br>• Step 2: Châu cannot approve their own claim.<br>• Step 3: the claim moves to Finance Review. |

[↑ Back to the list](#3-test-case-list)

### TC-15

**Finance Officer submits a claim** · High

| Preconditions | Steps | Expected results |
| --- | --- | --- |
| Hoa’s line manager is Châu. | 1. Hoa submits a claim and Châu approves it.<br>2. Hoa opens the claim in the Finance list.<br>3. Khánh verifies it, exports it, and records “Imported”.<br>4. Hoa opens the claim again.<br>5. Khánh records the payment. | • Step 2: Hoa does not have the Verify, Return, and Reject buttons.<br>• Step 4: Hoa does not have the Record payment button.<br>• Khánh can review the claim and record the payment. |

[↑ Back to the list](#3-test-case-list)

### TC-16

**Claim tracking and access rights** · High

| Preconditions | Steps | Expected results |
| --- | --- | --- |
| An’s claim from TC-08 has a history. | 1. An opens My Claims and the history of the claim.<br>2. Minh opens that claim through its link. | • Step 1: An sees the status, the total, the person handling the claim, and each action with its comment.<br>• Step 2: Minh is denied access. |

[↑ Back to the list](#3-test-case-list)

### TC-17

**Change of the approval threshold** · Medium

| Preconditions | Steps | Expected results |
| --- | --- | --- |
| The Level 2 threshold is 5,000,000 VND. Minh has already submitted a claim of 4,000,000 VND. | 1. The System Administrator lowers the threshold to 3,000,000 VND.<br>2. Minh submits another claim of 4,000,000 VND.<br>3. The System Administrator opens the change history. | • Step 1: the submitted claim still needs only Level 1.<br>• Step 2: the new claim needs Level 1 and Level 2.<br>• Step 3: the history shows the old value, the new value, who changed it, and when. |

[↑ Back to the list](#3-test-case-list)

### TC-18

**Finance Officer opens a claim they approved** · High

| Preconditions | Steps | Expected results |
| --- | --- | --- |
| Hoa is Nam’s line manager. The taxi ride is below the receipt threshold. | 1. Nam submits a taxi claim of 150,000 VND.<br>2. Hoa approves the claim.<br>3. Hoa opens the claim in the Finance list.<br>4. Khánh opens the claim and selects Verify. | • Step 1: the claim goes to Hoa.<br>• Step 2: the claim moves to Finance Review.<br>• Step 3: Hoa does not have the Verify, Return, and Reject buttons.<br>• Step 4: the claim moves to Finance Verified. |

[↑ Back to the list](#3-test-case-list)

## 5. Test Data

### 5.1 Expense Categories

| Expense category | GL account code | Receipt required above (VND) | Limit per line (VND) |
| --- | --- | --- | --- |
| Taxi and transport | 6418 | 200,000 | No limit |
| Hotel | 6418 | Always | 1,500,000 |
| Meals on business trips | 6418 | 200,000 | 500,000 |
| Client entertainment | 6428 | Always | 3,000,000 |
| Office supplies | 6428 | 200,000 | 1,000,000 |
| Training | Not set | Always | No limit |

### 5.2 General Settings

| Setting | Value | Business rule |
| --- | --- | --- |
| Submission deadline, from the expense date (days) | 30 | BR-02 |
| Level 2 required when the total is above (VND) | 5,000,000 | BR-03 |

### 5.3 Test Users

| Name in test cases | Role | Line manager | Test cases |
| --- | --- | --- | --- |
| An | Employee | Bình | TC-01, TC-02, TC-03, TC-04, TC-05, TC-06, TC-07, TC-08, TC-09, TC-16 |
| Minh | Employee | Bình | TC-06, TC-16, TC-17 |
| Lan | Employee | None, assigned in TC-10 | TC-10 |
| Nam | Employee | Hoa | TC-18 |
| Bình | Line Manager (Level 1) | Dũng | TC-01, TC-02, TC-03, TC-05, TC-06, TC-07, TC-08, TC-09 |
| Châu | Finance Manager (Level 2) | Dũng | TC-03, TC-08, TC-14, TC-15 |
| Hoa | Finance Officer | Châu | TC-01, TC-06, TC-07, TC-11, TC-12, TC-13, TC-15, TC-18 |
| Khánh | Finance Officer | Châu | TC-15, TC-18 |
| Dũng | General Director | – | TC-14 |
| System Administrator | System Administrator | – | TC-10, TC-17 |
