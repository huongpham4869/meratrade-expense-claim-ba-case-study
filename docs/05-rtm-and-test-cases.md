# Validation Workbook: RTM and Test Cases

*MeraTrade Distribution – Expense Claim & Approval System*

**Author:** Pham Truong Que Huong · **Version:** 1.0 · **Date:** November 2026 · **Status:** Draft for portfolio, not approved

[← Product Backlog](04-product-backlog-and-delivery-plan.md) · [README](../README.md)

---

**Contents**

- [1. UAT overview](#1-uat-overview)
- [2. Requirements Traceability Matrix](#2-requirements-traceability-matrix)
- [3. Test cases](#3-test-cases)
- [4. Planned technical tests](#4-planned-technical-tests)
- [5. Test data](#5-test-data)
- [6. Sample change request: CR-01](#6-sample-change-request-cr-01)

> [!NOTE]
> No test has been run. Every test case has the status **Not executed**, and nobody has signed anything off.

**How to read it.** Requirement (SRS) → business rules → user story (Product Backlog) → test cases. Stories US-01 to US-16 match FR-01 to FR-16. A test case names the acceptance criteria it checks, for example "US-02 · AC 1". Requirement and rule text is in the [SRS](03-srs.md); acceptance criteria text is in the [Product Backlog](04-product-backlog-and-delivery-plan.md). This page uses their IDs. The same content is in [`05_MeraTrade_Validation_Workbook.xlsx`](../source-files/05_MeraTrade_Validation_Workbook.xlsx).

## 1. UAT overview

A short plan for user acceptance testing.

| Item | Detail |
|---|---|
| Objective | Confirm that the Must requirements and selected Should requirements meet the agreed business scenarios before go-live. UAT checks business behavior on the screens. It does not prove that the success measures will improve. |
| Participants | Claimants, line managers, the Finance Manager and Finance Officers run the UAT cases with the test data. The BA prepares the cases and records results. IT/QA runs the technical tests separately. |
| Scope | In scope: the MVP flows of FR-01 to FR-16, without FR-14, through the screens (test cases of type UAT). Out of scope: technical tests (requests sent outside the screens, simultaneous actions, forced failures, sign-in, response time) and items that wait for a confirmation (retention, the real import template). |
| Entry criteria | The requirements baseline is approved. The system is available in a test environment. The data on the test data (section 5) is loaded. The real accounting import template is known (SRS OQ-02). Testers are briefed. |
| Exit criteria | Every High-priority UAT case has passed. No open defect blocks a Must requirement. Each remaining defect has an owner and an agreed plan. |
| Defect handling | A failed step is recorded with the test case ID, the step, and the expected and actual result. The BA checks it against the requirement: a defect goes to the delivery team and is retested after the fix; a new need becomes a change request, as in CR-01. |
| Approval | Proposed: the Finance Manager signs off UAT for the business users, and the sponsor (CFO) approves go-live. To be confirmed with the stakeholders. |

**Coverage types used in the RTM**

- **UAT:** the test cases check the requirement.
- **UAT + technical test:** UAT checks what users see, and a technical test by IT/QA is also needed.
- **Technical test:** run by IT/QA outside UAT.
- **Go-live confirmation:** the item is confirmed before go-live and has no test case yet.

**Separation of duties.** SRS BR-05 restricts actions by risk: nobody approves their own claim; a Finance Officer does not review or record payment for their own claim, and does not review a claim they approved. TC-16, TC-17, TC-20 and TC-22 check these rules; they must be reviewed if SRS OQ-19 is answered differently.

## 2. Requirements Traceability Matrix

One row per requirement. **Coverage** shows which kind of test is designed, not whether it has passed. Technical tests are run by IT/QA outside UAT. Only TC-21 has a detailed case; the others are listed in [section 4](#4-planned-technical-tests) as planned.

| Summary | Count |
|---|---|
| Requirements | 24 |
| Coverage: UAT | 13 |
| Coverage: UAT + technical test | 7 |
| Coverage: technical test | 2 |
| Coverage: go-live confirmation | 1 |
| Not in the MVP (no test case) | 1 |
| Test cases designed | 22 |
| Test cases executed | 0 |

| Req ID | Type | Requirement | Priority | Objective | Business rules | Open questions | User story | Test cases | Coverage | Note |
|---|---|---|---|---|---|---|---|---|---|---|
| FR-01 | Functional | Create and edit a claim | Must | Status visibility | BR-01, BR-02, BR-07 | OQ-05, OQ-14 | US-01 | TC-01, TC-04 | UAT |  |
| FR-02 | Functional | Check the claim on submit | Must | Consistent policy | BR-01, BR-02, BR-03, BR-09 | OQ-05, OQ-14 | US-02 | TC-01, TC-03, TC-04, TC-05, TC-19 | UAT |  |
| FR-03 | Functional | Warn about potential duplicates | Must | Stronger financial controls | BR-10 | OQ-04 | US-03 | TC-08, TC-09 | UAT |  |
| FR-04 | Functional | Withdraw or cancel | Must | Faster approval | BR-07 | OQ-23 | US-04 | TC-10, TC-18 | UAT |  |
| FR-05 | Functional | Correct and resubmit | Must | Consistent policy | BR-03, BR-08, BR-10 | OQ-04, OQ-05, OQ-07 | US-05 | TC-06, TC-07, TC-08 | UAT |  |
| FR-06 | Functional | Set the approval route | Must | Faster approval; consistent policy | BR-04, BR-05, BR-09 | OQ-01, OQ-06, OQ-14, OQ-23 | US-06 | TC-01, TC-02, TC-10, TC-11 | UAT |  |
| FR-07 | Functional | Approve, return or reject | Must | Faster approval | BR-05, BR-06 | OQ-01, OQ-04, OQ-19, OQ-23 | US-07 | TC-01, TC-02, TC-05, TC-07, TC-08, TC-17 | UAT |  |
| FR-08 | Functional | Finance review | Must | Stronger financial controls; less repetitive Finance work | BR-05, BR-06, BR-10 | OQ-04, OQ-19 | US-08 | TC-01, TC-08, TC-09, TC-13, TC-14, TC-16, TC-17, TC-20 | UAT |  |
| FR-09 | Functional | Generate an export batch | Must | Less repetitive Finance work | BR-11 | OQ-02 | US-09 | TC-01, TC-12, TC-14, TC-15, TC-21 | UAT + technical test | TC-21 forces a file-generation failure and is a technical test. All-or-nothing saving and two exports at the same moment are covered under NFR-04; that technical test is planned and has no test case yet. |
| FR-10 | Functional | Record the import result | Must | Stronger financial controls | BR-11 | OQ-02 | US-10 | TC-01, TC-13, TC-14, TC-15, TC-17, TC-22 | UAT + technical test | TC-17 and TC-22 check the screens. Refusal of batch and import-result requests sent outside the screens, by users who are not Finance Officers, needs a technical test. This technical test is planned; it has no test case yet. |
| FR-11 | Functional | Record payment | Must | Status visibility; stronger financial controls | BR-05, BR-12 | OQ-03, OQ-19 | US-11 | TC-01, TC-13, TC-14, TC-16, TC-22 | UAT |  |
| FR-12 | Functional | Claim status and history | Must | Status visibility | – | – | US-12 | TC-07, TC-16, TC-17, TC-18, TC-22 | UAT |  |
| FR-13 | Functional | E-mail notifications | Must | Faster approval | BR-06 | – | US-13 | TC-01, TC-02, TC-07, TC-16, TC-21 | UAT + technical test | UAT checks that the e-mails arrive (TC-01, TC-02, TC-07, TC-16). TC-21 forces an e-mail failure and is a technical test run with IT/QA. |
| FR-14 | Functional | Expense Claim Report | Won’t (later) | – | – | OQ-11 | US-14 | – | Not in the MVP | Planned for a later release. US-14 keeps its acceptance criteria in the Product Backlog; no test case is designed yet. |
| FR-15 | Functional | Maintain categories and settings | Must | Consistent policy | BR-01, BR-09 | OQ-14 | US-15 | TC-19 | UAT |  |
| FR-16 | Functional | Maintain employees and departments | Must | Stronger financial controls; consistent policy | BR-04, BR-05 | OQ-08, OQ-19 | US-16 | TC-10, TC-17, TC-20 | UAT |  |
| NFR-01 | Non-functional | Access control by role; requests outside the screens refused | Must | – | – | – | – | TC-16, TC-17, TC-20, TC-22 | UAT + technical test | UAT checks the screens only. Refusal of requests sent outside the screens needs a technical test. This technical test is planned; it has no test case yet. |
| NFR-02 | Non-functional | Sign-in with the company account (single sign-on) | Must | – | – | – | – | – | Technical test | Checked by IT when single sign-on is set up. This technical test is planned; it has no test case yet. |
| NFR-03 | Non-functional | Claim history and change history cannot be edited or deleted | Must | – | – | – | – | TC-17, TC-19, TC-20 | UAT + technical test | UAT checks that the screens offer no edit or delete. Protection of the stored history needs a technical test. This technical test is planned; it has no test case yet. |
| NFR-04 | Non-functional | Outdated or repeated actions refused; records saved together | Must | – | – | – | – | TC-15, TC-16, TC-18 | UAT + technical test | UAT repeats actions one after another. Simultaneous requests, including two exports of the same claim, and all-or-nothing saving need a technical test. This technical test is planned; it has no test case yet. |
| NFR-05 | Non-functional | Attachments: PDF, JPG or PNG up to [10 MB] | Must | – | – | – | – | TC-04 | UAT |  |
| NFR-06 | Non-functional | Messages next to the field; Chrome and Edge on desktop | Should | – | – | – | – | TC-03 | UAT + technical test | Browser checks on current Chrome and Edge by QA. This technical test is planned; it has no test case yet. |
| NFR-07 | Non-functional | Lists and details open within [3 seconds] | Should | – | – | – | – | – | Technical test | Performance check by IT/QA once IT confirms the target and how it is measured, before performance testing. This technical test is planned; it has no test case yet. |
| NFR-08 | Non-functional | Retention as required by the accounting-record policy | Must | – | – | – | – | – | Go-live confirmation | The retention period is confirmed before go-live (go-live checklist in the Product Backlog and Delivery Plan). No test case yet. |

## 3. Test cases

Business-level test cases. UAT cases are run by business users; the technical test is run by IT/QA. The data comes from [section 5](#5-test-data). Each case has an **Actual result** field that stays empty until the case is run.

22 test cases: 21 UAT and 1 technical test.

| TC ID | Title | Priority | Type | Status |
|---|---|---|---|---|
| [TC-01](#tc-01) | Happy path below the threshold: submit to Paid | High | UAT | Not executed |
| [TC-02](#tc-02) | Approval route at and above the threshold | High | UAT | Not executed |
| [TC-03](#tc-03) | Missing receipt and missing data block submission | High | UAT | Not executed |
| [TC-04](#tc-04) | Invalid values and files are refused | Medium | UAT | Not executed |
| [TC-05](#tc-05) | Over-limit and late lines need a justification | Medium | UAT | Not executed |
| [TC-06](#tc-06) | Late check after a return | Medium | UAT | Not executed |
| [TC-07](#tc-07) | Return, reject and resubmit | High | UAT | Not executed |
| [TC-08](#tc-08) | Duplicate warning, Finance decision and resubmission | High | UAT | Not executed |
| [TC-09](#tc-09) | Duplicate check rules | Medium | UAT | Not executed |
| [TC-10](#tc-10) | Approver taken from line-manager data | High | UAT | Not executed |
| [TC-11](#tc-11) | Own claim re-routed; one person at both levels | High | UAT | Not executed |
| [TC-12](#tc-12) | Export file content and claims left out | High | UAT | Not executed |
| [TC-13](#tc-13) | Import result not known yet | High | UAT | Not executed |
| [TC-14](#tc-14) | Claim not imported by accounting | High | UAT | Not executed |
| [TC-15](#tc-15) | Outdated export screen and download again | High | UAT | Not executed |
| [TC-16](#tc-16) | Payment rules | High | UAT | Not executed |
| [TC-17](#tc-17) | Access by role and history protection | High | UAT | Not executed |
| [TC-18](#tc-18) | Withdraw, cancel and My Claims | Medium | UAT | Not executed |
| [TC-19](#tc-19) | Settings changes and category deactivation | Medium | UAT | Not executed |
| [TC-20](#tc-20) | Separation of duties and administrator controls | High | UAT | Not executed |
| [TC-21](#tc-21) | Technical failures leave the data correct (technical test, run with IT/QA) | Low | Technical test | Not executed |
| [TC-22](#tc-22) | Import results for a batch and their history | High | UAT | Not executed |

### TC-01

**Happy path below the threshold: submit to Paid**

**Priority:** High · **Type:** UAT · **Status:** Not executed

**Checks:** US-01 · AC 1, 3; US-02 · AC 1; US-06 · AC 1; US-07 · AC 2; US-08 · AC 2; US-09 · AC 2; US-10 · AC 2; US-11 · AC 1; US-13 · AC 1, 2

**Preconditions and data:** E-1001 signed in. Settings as on the [test data](#5-test-data).

| # | Step | Expected result |
|---|---|---|
| 1 | E-1001 creates a claim "Taxi to customer – Hai Chau" with two Taxi lines dated 15/10/2026: 150,000 VND "Taxi to customer" and 120,000 VND "Taxi back to office". No receipts. Submits. | Pending Approval, route "Level 1 only", total 270,000 VND; no receipt is asked for, because both lines are below the Taxi receipt threshold. E-0501 gets an e-mail with the claim ID and a link. |
| 2 | E-1001 opens the claim and tries to edit a line. | The lines cannot be edited. |
| 3 | E-0501 approves. | Finance Review. |
| 4 | E-0301 verifies. | Finance Verified; export status Not Exported. |
| 5 | E-0301 exports the claim and opens the file. | Pending Import Result with a batch ID. The file has 2 rows with AccountCode 6418 and CostCenter CC-SDN. |
| 6 | E-0301 records "Imported". | Imported. |
| 7 | E-0301 records payment: 16/10/2026, reference FT2610160001. | Paid. E-1001 gets an e-mail with the payment date. |

**Actual result:** –

### TC-02

**Approval route at and above the threshold**

**Priority:** High · **Type:** UAT · **Status:** Not executed

**Checks:** US-06 · AC 1; US-07 · AC 2; US-13 · AC 1

**Preconditions and data:** E-1001 signed in. Level 2 threshold 5,000,000 VND. Receipts attached to every line.

| # | Step | Expected result |
|---|---|---|
| 1 | E-1001 submits claim A: four Hotel lines, 01/10 to 04/10/2026, 1,250,000 VND each (total 5,000,000 VND). | Route "Level 1 only": a total equal to the threshold is not above it. Approver E-0501. |
| 2 | E-1001 submits claim B: three Hotel lines, 07/10 to 09/10/2026, 1,400,000 VND each, and one Client entertainment line, 09/10/2026, 2,000,000 VND (total 6,200,000 VND). | Route "Level 1 + Level 2". Approver E-0501. |
| 3 | E-0501 approves claim B. | Still Pending Approval; current level 2; approver E-0201, who gets an e-mail. |
| 4 | E-0201 approves claim B. | Finance Review. |

**Actual result:** –

### TC-03

**Missing receipt and missing data block submission**

**Priority:** High · **Type:** UAT · **Status:** Not executed

**Checks:** US-02 · AC 1, 2

**Preconditions and data:** E-1001 signed in. Today is 16/10/2026.

| # | Step | Expected result |
|---|---|---|
| 1 | E-1001 creates a claim with three lines: (1) Meals, 15/10/2026, 350,000 VND, "Dinner with dealer", no receipt; (2) Taxi, 15/10/2026, 80,000 VND, "Taxi to dealer"; (3) only the description "Parking". Submits. | Blocked; the claim stays Draft. Line 1 shows "Receipt required"; line 3 shows messages on category, date and amount. All issues appear together, next to their lines. |
| 2 | E-1001 creates a claim with no purpose and no lines and submits it. | Blocked. Messages say that a purpose and at least one line are needed. |
| 3 | In the first claim, E-1001 deletes line 3, attaches a receipt to line 1 and submits. | Pending Approval; total 430,000 VND. |

**Actual result:** –

### TC-04

**Invalid values and files are refused**

**Priority:** Medium · **Type:** UAT · **Status:** Not executed

**Checks:** US-01 · AC 2, 3; US-02 · AC 2

**Preconditions and data:** E-1001 has a Draft claim with one Meals line: 15/10/2026, 300,000 VND, "Lunch with dealer". Today is 16/10/2026.

| # | Step | Expected result |
|---|---|---|
| 1 | Attach a JPG of 2 MB and a PDF of exactly 10 MB to the Meals line. | Both files are shown on the line. |
| 2 | Attach a DOCX file of 1 MB, then a PNG of 10.5 MB. | Both files are refused with a message. |
| 3 | Add six lines: Taxi 0 VND; Taxi -50,000 VND; Taxi 45,500.5 VND; Taxi dated 17/10/2026; Office supplies 150,000 VND with no description; Office supplies 150,000 VND with a 201-character description. Submit. | Blocked. Messages on the amount (three lines), the date (one line) and the description (two lines), all shown at once. |

**Actual result:** –

### TC-05

**Over-limit and late lines need a justification**

**Priority:** Medium · **Type:** UAT · **Status:** Not executed

**Checks:** US-02 · AC 3; US-07 · AC 1

**Preconditions and data:** E-1001 signed in. Today is 16/10/2026.

| # | Step | Expected result |
|---|---|---|
| 1 | E-1001 submits a claim: line 1 Hotel, 14/10/2026, 1,700,000 VND, "Hotel Quy Nhon, 1 night", receipt attached; line 2 Taxi, 10/09/2026, 120,000 VND, "Taxi to dealer". No justification. | Blocked. Line 1 is flagged "Over limit" (limit 1,500,000 VND) and line 2 "Late" (36 days); both ask for a justification. |
| 2 | E-1001 enters a justification on both lines and submits. | Pending Approval, route "Level 1 only" (total 1,820,000 VND); both flags stay. |
| 3 | E-0501 opens the approval list and the claim. | E-0501 sees the claim, both flags and both justifications. |

**Actual result:** –

### TC-06

**Late check after a return**

**Priority:** Medium · **Type:** UAT · **Status:** Not executed

**Checks:** US-05 · AC 3

**Preconditions and data:** Deadline 30 days. Claim L of E-1001 was first submitted on 05/10/2026 and returned by E-0501 on 14/10/2026 with "Line 2: the date is wrong." Line 1: Taxi, 10/09/2026, 120,000 VND (25 days, not Late). Line 2: Meals, 01/09/2026, 150,000 VND, flagged Late with a justification. Today is 16/10/2026.

| # | Step | Expected result |
|---|---|---|
| 1 | E-1001 changes line 2's date to 12/09/2026, adds line 3: Taxi, 12/09/2026, 90,000 VND, "Taxi back to office", with no justification, and resubmits. | Blocked. Line 3 is "Late" (34 days to its own first submission on 16/10/2026). Line 2 is no longer Late (23 days to its original first submission on 05/10/2026). Line 1 is not Late (25 days to 05/10/2026, although 36 days have passed since). |
| 2 | E-1001 enters a justification on line 3 and resubmits. | Pending Approval at Level 1; approver E-0501. |

**Actual result:** –

### TC-07

**Return, reject and resubmit**

**Priority:** High · **Type:** UAT · **Status:** Not executed

**Checks:** US-05 · AC 1, 2; US-07 · AC 3; US-12 · AC 2; US-13 · AC 2

**Preconditions and data:** Claim B of E-1001 is at Level 2 with approver E-0201 (as after TC-02 step 3). Claim R of E-1001 is Pending Approval at Level 1, route "Level 1 only": two Hotel lines, 01/10 and 02/10/2026, 1,300,000 VND each, receipts attached. Claim T of E-1003 is Pending Approval at Level 1: one Meals line, 12/10/2026, 400,000 VND, receipt attached.

| # | Step | Expected result |
|---|---|---|
| 1 | E-0201 selects Return on claim B without a comment, then returns it with "Line 4: please add the client name and number of guests." | Without a comment: not accepted. With a comment: Returned; E-1001 gets an e-mail with the comment. |
| 2 | E-1001 opens claim B, adds the details to line 4 and resubmits. | The comment is shown and the lines can be edited. After resubmission: Pending Approval at Level 1, approver E-0501; the route is still "Level 1 + Level 2". |
| 3 | E-0501 returns claim R with "Please add the hotel nights of 03/10 and 04/10." E-1001 adds two Hotel lines (03/10 and 04/10/2026, 1,300,000 VND each, receipts attached) and resubmits. | After resubmission the route is recalculated to "Level 1 + Level 2" (total 5,200,000 VND); current level 1. |
| 4 | E-0501 rejects claim T without a comment, then with "Personal meal, not a business expense." | Without a comment: not accepted. With a comment: Rejected; E-1003 gets an e-mail with the comment; the claim can no longer be edited or resubmitted. |
| 5 | E-1001 opens the history of claim B. | Each action is listed with user, date, time and comment. |

**Actual result:** –

### TC-08

**Duplicate warning, Finance decision and resubmission**

**Priority:** High · **Type:** UAT · **Status:** Not executed

**Checks:** US-03 · AC 1, 3; US-07 · AC 1; US-08 · AC 1, 2, 3; US-05 · AC 4

**Preconditions and data:** Paid claim EC-2026-00005 of E-1001 has line 1 with seller tax code 0401234567, invoice symbol 1C26TAA and invoice number 0000123.

| # | Step | Expected result |
|---|---|---|
| 1 | E-1003 creates a claim with one Meals line, 12/10/2026, 450,000 VND, receipt attached, with the same three invoice details, and submits. | A "Potential duplicate" warning that does not show E-1001's claim. Nothing is submitted yet. |
| 2 | E-1003 selects "Go back and edit". | The claim stays Draft; the history has no submission; E-0501 gets no e-mail. |
| 3 | E-1003 submits again and selects "Submit anyway". | Pending Approval; the flag stays on the line; the history records the choice. |
| 4 | E-0501 opens the claim and approves it. | E-0501 sees the flag and a summary of the matched line: EC-2026-00005, line 1, with claimant, expense date, category, amount and status Paid. |
| 5 | E-0301 opens the Finance list, opens the claim and tries to verify. | The list shows the claim with claimant, total and flag. Verification is blocked until the line has a decision. |
| 6 | E-0301 records "Confirmed duplicate" on the line. E-0301 returns the claim without a comment, then with "This invoice was already claimed. Please explain or remove the line." | Verify is not available. Return without a comment is not accepted; with a comment the claim is Returned and E-1003 gets the comment. |
| 7 | E-1003 adds an explanation to the description and resubmits with "Submit anyway". E-0501 approves again. E-0301 opens the claim. | The line is flagged again and has no decision; the earlier "Confirmed duplicate" decision is still in the history. |

**Actual result:** –

### TC-09

**Duplicate check rules**

**Priority:** Medium · **Type:** UAT · **Status:** Not executed

**Checks:** US-03 · AC 1, 2; US-08 · AC 2

**Preconditions and data:** E-1001 has claim X1 (Pending Approval) with a Taxi line, 08/10/2026, 180,000 VND, no invoice details, and Rejected claim X2 with a Meals line, 09/10/2026, 250,000 VND, invoice 0309876543 / 1C26TBB / 0000456. Paid claim EC-2026-00005 has invoice 0401234567 / 1C26TAA / 0000123.

| # | Step | Expected result |
|---|---|---|
| 1 | E-1001 creates claim Y, with receipts where needed: (1) Taxi, 08/10/2026, 180,000 VND; (2) Meals, 09/10/2026, 250,000 VND, with X2's invoice details; (3) Meals, 11/10/2026, 320,000 VND, with seller tax code 0401234567 and symbol 1C26TAA but no invoice number. Submits and selects "Submit anyway". | Only line 1 is flagged (same claimant, date, category and amount as X1). Line 2 is not flagged because X2 is Rejected. Line 3 is not flagged because the invoice check needs all three details. |
| 2 | E-0501 approves claim Y. | Finance Review. |
| 3 | E-0301 records "Not a duplicate" on line 1 and verifies. | Finance Verified; export status Not Exported. |

**Actual result:** –

### TC-10

**Approver taken from line-manager data**

**Priority:** High · **Type:** UAT · **Status:** Not executed

**Checks:** US-06 · AC 2; US-16 · AC 1, 4; US-04 · AC 4

**Preconditions and data:** E-1002 has no line manager. E-1003 has claim Q, Pending Approval at Level 1 with E-0501.

| # | Step | Expected result |
|---|---|---|
| 1 | E-1002 submits a claim: Taxi, 15/10/2026, 100,000 VND. | Blocked, with a message to contact the System Administrator. |
| 2 | E-0401 changes E-1003's line manager to E-0101. E-1003 submits a new claim: Office supplies, 15/10/2026, 500,000 VND, receipt attached. | Claim Q still waits for E-0501 (the route was set at submission). The new claim goes to E-0101. |
| 3 | E-1003 withdraws claim Q and submits it again. | Claim Q is Pending Approval at Level 1 with E-0101, the new line manager. |
| 4 | E-0401 deactivates E-0501. E-1001 submits a claim: Taxi, 15/10/2026, 100,000 VND. | Blocked with the same message, because the line manager is inactive. |
| 5 | E-0401 tries to set E-1003 as E-1003's own line manager. | Refused with a message; E-1003's line manager stays E-0101. |
| 6 | Clean-up: reset E-1003's line manager to E-0501 and reactivate E-0501. | – |

**Actual result:** –

### TC-11

**Own claim re-routed; one person at both levels**

**Priority:** High · **Type:** UAT · **Status:** Not executed

**Checks:** US-06 · AC 3

**Preconditions and data:** E-0201 (Finance Manager) has line manager E-0101. E-0301 has line manager E-0201. Receipts attached to every line.

| # | Step | Expected result |
|---|---|---|
| 1 | E-0201 submits four Hotel lines, 06/10 to 09/10/2026, 1,500,000 VND each (total 6,000,000 VND). | Route "Level 1 + Level 2". Both levels go to E-0101 (Level 2 is re-routed away from E-0201). |
| 2 | E-0101 approves once. | Finance Review. The history shows one approval by E-0101 for both levels. |
| 3 | E-0301 submits the same kind of claim (total 6,000,000 VND). | Level 1 and Level 2 are both E-0201 (line manager and Finance Manager). |
| 4 | E-0201 approves once. | Finance Review; no second approval is asked. The history shows one approval by E-0201 for both levels. |

**Actual result:** –

### TC-12

**Export file content and claims left out**

**Priority:** High · **Type:** UAT · **Status:** Not executed

**Checks:** US-09 · AC 1, 2, 3

**Preconditions and data:** Finance Verified claims with export status Not Exported: 12A of E-1001 with a Training fees line (no GL account code); 12B of E-0201 (Finance department) with a Taxi line, 100,000 VND, verified by E-0302; 12C of E-1001 with two lines: Taxi, 06/10/2026, 95,000 VND, "Taxi to dealer" and Office supplies, 07/10/2026, 160,000 VND, approved by E-0501 on 14/10/2026 and verified by E-0301 on 15/10/2026; 12D of E-1003 with one Taxi line (E-1003 has since been deactivated); 12E, an own claim of E-0301. The cost center code of Finance is cleared before the test.

| # | Step | Expected result |
|---|---|---|
| 1 | E-0301 opens the export screen. | 12A to 12E are listed. E-0301's own claim 12E can be exported like any other. |
| 2 | E-0301 selects 12A, 12B, 12C and 12D and generates the file. | 12A is left out: "Category has no GL account code". 12B is left out: "Department has no cost center code". Both stay Not Exported. One batch is saved with 12C and 12D, both Pending Import Result. |
| 3 | E-0301 opens the CSV file. | One header row and three data rows. 12C rows: DocRef = claim ID, DocLine 1 and 2, EmployeeCode E-1001, TxnDate 06/10/2026 and 07/10/2026, AccountCode 6418 and 6428, CostCenter CC-SDN, Amount 95000 and 160000, ApprovalRef E-0501 14/10/2026, VerifiedBy E-0301. 12D is included although E-1003 is inactive. |
| 4 | Clean-up: restore CC-FIN and reactivate E-1003. | – |

**Actual result:** –

### TC-13

**Import result not known yet**

**Priority:** High · **Type:** UAT · **Status:** Not executed

**Checks:** US-10 · AC 1; US-08 · AC 4; US-11 · AC 2

**Preconditions and data:** Claim B2 of E-1001 is Finance Verified and Pending Import Result in batch EXP-20261014-01. No result has been recorded.

| # | Step | Expected result |
|---|---|---|
| 1 | E-0301 opens the export screen. | B2 is not listed and cannot be added to a new file. |
| 2 | E-0301 opens claim B2. | Record payment and Return are not available. |
| 3 | E-0301 opens the batch list. | EXP-20261014-01 is shown as needing a result. |

**Actual result:** –

### TC-14

**Claim not imported by accounting**

**Priority:** High · **Type:** UAT · **Status:** Not executed

**Checks:** US-10 · AC 3; US-11 · AC 2; US-08 · AC 4; US-09 · AC 1

**Preconditions and data:** Claims R1 and R2 of E-1003 are Finance Verified and Pending Import Result. R1 is in batch EXP-20261014-01; accounting did not import it because the cost center was entered as "SALES-DN". R2 is in batch EXP-20261013-01, which was never imported.

| # | Step | Expected result |
|---|---|---|
| 1 | E-0301 records "Not imported" for R1 without a reason, then with "Cost center SALES-DN not found". | Without a reason: not saved. With a reason: R1 is Import Failed; the claim stays Finance Verified; the history shows the result, reason, user and time. |
| 2 | E-0301 records "Not imported" for R2 with "File EXP-20261013-01 was not imported". | R2 is Import Failed. |
| 3 | E-0301 opens R1 and R2. | Record payment is not available on either claim; Return is available. |
| 4 | E-0401 corrects the cost center of Sales Da Nang to CC-SDN. E-0301 exports R1 again. | R1 is listed as eligible. A new batch is saved and R1 is Pending Import Result in it. The history shows both batches. |
| 5 | E-0301 returns R2 with "Please check the hotel invoice." | R2 is Returned and its export status is reset to Not Exported. E-1003 gets the comment. |

**Actual result:** –

### TC-15

**Outdated export screen and download again**

**Priority:** High · **Type:** UAT · **Status:** Not executed

**Checks:** US-09 · AC 4; US-10 · AC 4

**Preconditions and data:** Claims M and N of E-1001 are Finance Verified with export status Not Exported. The steps run one after another, not at the same moment.

| # | Step | Expected result |
|---|---|---|
| 1 | E-0301 and E-0302 open the export screen. | Both see M and N. |
| 2 | E-0302 exports claim M. | Batch 1 with M; M is Pending Import Result. |
| 3 | Without refreshing, E-0301 selects only M and generates a file. | No batch is saved. E-0301 is told that no selected claim is eligible (M: "No longer eligible"). |
| 4 | Without refreshing, E-0301 selects M and N, generates a file and cancels the download. | Batch 2 with N only; M is left out as "No longer eligible". |
| 5 | E-0301 downloads the batch file again from the batch list. | The same file with the same batch ID; no new batch and no status change. |

**Actual result:** –

### TC-16

**Payment rules**

**Priority:** High · **Type:** UAT · **Status:** Not executed

**Checks:** US-11 · AC 1, 3, 4, 5; US-12 · AC 1; US-08 · AC 4; US-13 · AC 2

**Preconditions and data:** Claim P1 of E-1001 is Finance Verified and Imported in batch EXP-20261014-01, not paid. Claim P2 of E-0301 is Finance Verified and Imported (verified and exported by E-0302).

| # | Step | Expected result |
|---|---|---|
| 1 | E-0301 opens P1. | Return is not available; Record payment is. |
| 2 | E-0301 records payment without a date, then without a reference. | Not saved; a message on the missing field each time. |
| 3 | E-0301 records payment: 16/10/2026, FT2610160001. | Paid. E-1001 gets an e-mail with the payment date. |
| 4 | From a page opened before step 3, E-0301 records payment again. | Refused. The history shows one payment, and E-1001 gets one e-mail only. |
| 5 | E-1001 opens P1. | Paid; export status Imported with batch EXP-20261014-01. |
| 6 | E-0301 opens P2. | Record payment is not available to E-0301; E-0302 can record it. |
| 7 | E-0301 corrects the payment reference of P1 to FT2610160010. | P1 stays Paid and shows the new reference. The history shows the old and new reference, E-0301 and the date and time. |

**Actual result:** –

### TC-17

**Access by role and history protection**

**Priority:** High · **Type:** UAT · **Status:** Not executed

**Checks:** US-07 · AC 4; US-08 · AC 5; US-10 · AC 6; US-12 · AC 3, 4, 5; US-16 · AC 2, 3

**Preconditions and data:** Claim P of E-1001 is Pending Approval at Level 1 with E-0501. Claim F of E-0301 is in Finance Review and has one line flagged as a potential duplicate. These steps check the screens only.

| # | Step | Expected result |
|---|---|---|
| 1 | E-1003 opens claim P by its link. | Access refused. |
| 2 | E-0101 opens claim P and tries to approve it. | Access and approval refused: E-0101 is not E-1001's line manager. |
| 3 | E-0401 opens claim P. | Access refused (System Administrator). |
| 4 | E-1001 opens the history of claim P and tries to edit or delete an entry. | No edit or delete option. |
| 5 | E-0301 opens claim F. | No duplicate decision, Verify, Return or Reject is available; E-0302 can act on the claim. |
| 6 | E-0401 opens the employee record of E-0301 and then the Finance batch list by its link. | The record shows one system role (Finance Officer). The batch list is refused: the System Administrator role gives no Finance access. |
| 7 | E-1003, E-0501, E-0301 and E-0401 each sign in and look at the menu. | E-1003 sees My Claims only. E-0501 also sees Approvals. E-0301 sees My Claims and Finance. E-0401 sees My Claims and Administration. |
| 8 | E-0401 deactivates E-1003; E-1003 tries to sign in. Clean-up: reactivate E-1003. | Sign-in refused; E-1003's submitted claims do not change. |

**Actual result:** –

### TC-18

**Withdraw, cancel and My Claims**

**Priority:** Medium · **Type:** UAT · **Status:** Not executed

**Checks:** US-04 · AC 1, 2, 3; US-12 · AC 1

**Preconditions and data:** Claims of E-1001: W1 Pending Approval at Level 2 (approved at Level 1 by E-0501; approver E-0201); W2 Pending Approval at Level 1 (E-0501); W3 Draft; W4 Returned; W5 Finance Review; W6 Finance Verified, Pending Import Result.

| # | Step | Expected result |
|---|---|---|
| 1 | E-0501 opens W2. E-1001 then withdraws W2. | W2 is Draft; the history shows the withdrawal. |
| 2 | On the page opened in step 1, E-0501 selects Approve. | Refused; no approval is recorded. |
| 3 | E-1001 withdraws W1, then submits it again without changes. | After withdrawal: Draft. After resubmission: Pending Approval at Level 1 with E-0501; the earlier Level 1 approval no longer counts. |
| 4 | E-1001 cancels W3 and W4. | Both are Cancelled and cannot be edited or submitted. |
| 5 | E-1001 opens W5. | Withdraw and Cancel are not available. |
| 6 | E-1001 opens My Claims. | Each claim shows its status and total; W1 shows approver E-0501; W6 shows export status Pending Import Result. |

**Actual result:** –

### TC-19

**Settings changes and category deactivation**

**Priority:** Medium · **Type:** UAT · **Status:** Not executed

**Checks:** US-15 · AC 1, 2, 3, 4; US-02 · AC 4

**Preconditions and data:** Level 2 threshold 5,000,000 VND. Claim S1 of E-1003 (four Hotel lines, 01/10 to 04/10/2026, 1,000,000 VND each, total 4,000,000 VND) is Pending Approval with route "Level 1 only".

| # | Step | Expected result |
|---|---|---|
| 1 | E-0401 changes the Level 2 threshold to 3,000,000 VND. | The new value is saved. The change history shows the threshold changing from 5,000,000 to 3,000,000 VND, with E-0401 and the date and time; the entry cannot be edited or deleted. |
| 2 | E-1003 submits claim S2: four Hotel lines, 06/10 to 09/10/2026, 1,000,000 VND each (total 4,000,000 VND). | Route "Level 1 + Level 2". |
| 3 | E-0501 approves S1. | S1 moves to Finance Review; no Level 2 step is added. |
| 4 | E-0401 creates category "Parking" (GL 6418, receipt above 200,000 VND, no limit). E-1003 submits a claim with a Parking line (15/10/2026, 50,000 VND). E-1001 saves a Draft with a Parking line (15/10/2026, 30,000 VND, "Parking at warehouse"). | Parking can be chosen; both claims are saved. |
| 5 | E-0401 deactivates Parking. E-1001 starts a new claim, then submits the Draft. E-1003 opens the submitted Parking claim. | Parking is not offered on the new claim. The Draft is blocked with a message that its category is no longer available. E-1003's submitted claim still shows Parking. |
| 6 | Clean-up: reset the threshold to 5,000,000 VND. | – |

**Actual result:** –

### TC-20

**Separation of duties and administrator controls**

**Priority:** High · **Type:** UAT · **Status:** Not executed

**Checks:** US-08 · AC 6; US-16 · AC 5, 6

**Preconditions and data:** E-1002 has no line manager. For this test, E-0401 sets E-0302 (Finance Officer) as E-1002's line manager.

| # | Step | Expected result |
|---|---|---|
| 1 | E-1002 submits a claim: Taxi, 15/10/2026, 100,000 VND. E-0302 approves it as line manager. | Pending Approval at Level 1 with E-0302, then Finance Review. |
| 2 | E-0302 opens the claim from the Finance list. | No duplicate decision, Verify, Return or Reject is available to E-0302; a message says that another Finance Officer reviews the claim. |
| 3 | E-0301 verifies the claim. | Finance Verified; export status Not Exported. |
| 4 | E-0401 opens the change history of employee E-1002. | The history shows the line manager changing from none to E-0302, with E-0401 and the date and time. No entry can be edited or deleted. |
| 5 | E-0401 tries to change their own system role, then their own line manager. | Both changes are refused with a message. |
| 6 | Clean-up: E-0401 removes E-1002's line manager. | – |

**Actual result:** –

### TC-21

**Technical failures leave the data correct (technical test, run with IT/QA)**

**Priority:** Low · **Type:** Technical test · **Status:** Not executed

**Checks:** US-09 · AC 5; US-13 · AC 3

**Preconditions and data:** The test team can force a failure in the test environment (method agreed with IT/QA). (a) Two Finance Verified claims of E-1001 and E-1003 with export status Not Exported. (b) Claim J of E-1001 is Pending Approval at Level 1, route "Level 1 + Level 2" (four Hotel lines, 1,450,000 VND each).

| # | Step | Expected result |
|---|---|---|
| 1 | With file generation failing, E-0301 selects both claims and generates the file. | An error message; no file is offered. |
| 2 | E-0301 opens the batch list and both claims. | No new batch; both claims are still Not Exported. |
| 3 | With e-mail sending failing, E-0501 approves claim J. | The approval is saved; claim J is at Level 2 with approver E-0201. |
| 4 | IT checks the e-mail failure log. E-0201 opens the approval list. | The log shows the failed e-mail for claim J; claim J is in E-0201's approval list. |

**Actual result:** –

### TC-22

**Import results for a batch and their history**

**Priority:** High · **Type:** UAT · **Status:** Not executed

**Checks:** US-10 · AC 2, 3, 5; US-11 · AC 3; US-12 · AC 2

**Preconditions and data:** Batch EXP-20261015-01 was exported by E-0302 and holds two Finance Verified claims, both Pending Import Result: G of E-0301 (Finance Officer) and H of E-1001. In the accounting software, G was imported and H was not, because the employee code was not recognized. These steps check the screens only.

| # | Step | Expected result |
|---|---|---|
| 1 | E-0301 opens the batch list and batch EXP-20261015-01. | Both claims have result options; recording a result is not restricted for E-0301's own claim G. |
| 2 | E-0301 records "Imported" for G and "Not imported" for H with the reason "Employee code not recognized", and saves. | G is Imported and H is Import Failed; both stay Finance Verified. |
| 3 | E-0301 opens claim G and its history. | G shows export status Imported. Its history shows batch EXP-20261015-01, result Imported, user E-0301 and the date and time. Record payment is not available to E-0301 on G; E-0302 can record it. |
| 4 | E-1001 opens claim H and its history. | H shows export status Import Failed. Its history shows the export in EXP-20261015-01 and the result "Not imported" with the reason, user E-0301 and the date and time. |

**Actual result:** –

## 4. Planned technical tests

Owner: IT/QA, in a test environment. Only the forced failures have a detailed test case (TC-21). The others are planned; they do not count as covered until their cases are written.

| Area | What is checked |
|---|---|
| Requests outside the screens | Requests sent directly to the application, including batch and import-result requests, are refused for users without the permission. |
| Sign-in | Users sign in with the company account through single sign-on. |
| Stored history | History entries cannot be changed or deleted in the stored data. |
| Simultaneous actions | Two actions at the same moment, including two exports of the same claim, change the claim once. Batch, statuses and history are saved together or not at all. |
| Forced failures | File generation or e-mail sending fails and no data is left half-saved (TC-21). |
| Browsers and response time | Current Chrome and Edge on desktop. Response time, once IT confirms the target and how it is measured. |

## 5. Test data

Employees, departments and example settings used by the test cases.

**Employees**

| Employee ID | Name | Department | System role | Job title | Line manager | Used for |
|---|---|---|---|---|---|---|
| E-1001 | Nguyen Van An | Sales Da Nang | (none) | Sales Executive | E-0501 | Main claimant |
| E-1003 | Hoang Van Minh | Sales Da Nang | (none) | Sales Executive | E-0501 | Second claimant; duplicate, access and deactivation tests |
| E-1002 | Bui Thi Lan | Sales Ha Noi | (none) | Sales Executive | (none - on purpose) | No line manager: submission must be blocked (TC-10); gets a temporary line manager in TC-20 |
| E-0501 | Tran Thi Binh | Sales Da Nang | (none) | Sales Team Leader | E-0101 | Line manager of E-1001 and E-1003 (Level 1 approver) |
| E-0201 | Le Minh Chau | Finance | Finance Manager | Finance Manager | E-0101 | Level 2 approver; line manager of E-0301 and E-0302 |
| E-0301 | Vo Thi Hoa | Finance | Finance Officer | Accountant | E-0201 | Finance Officer in most tests; has own claims (TC-12, TC-16, TC-17, TC-22) |
| E-0302 | Dang Quoc Khanh | Finance | Finance Officer | Accountant | E-0201 | Second Finance Officer; reviews and pays E-0301's own claims; temporary line manager of E-1002 in TC-20 |
| E-0101 | Pham Quoc Dung | Management | (none) | General Director | (none - designated approver to be confirmed, SRS OQ-01) | Line manager of E-0201 and E-0501 |
| E-0401 | Ngo Thanh Tung | IT | System Administrator | IT Officer | E-0101 | Maintains settings and employees; cannot open other people's claims or Finance batches |

**Departments**

| Department | Cost center code | Note |
|---|---|---|
| Sales Da Nang | CC-SDN | TC-14 starts from a wrong value (SALES-DN). |
| Sales Ha Noi | CC-SHN |  |
| Finance | CC-FIN | TC-12 clears this code before the test. |
| Management | CC-MGT |  |
| IT | CC-IT |  |

**Expense categories**

| Category | GL account code | Receipt needed above (VND) | Limit per line (VND) |
|---|---|---|---|
| Taxi and local transport | 6418 | 200,000 | No limit |
| Hotel | 6418 | 0 (always) | 1,500,000 |
| Meals while travelling | 6418 | 200,000 | 500,000 |
| Client entertainment | 6428 | 0 (always) | 3,000,000 |
| Office supplies | 6428 | 200,000 | 1,000,000 |
| Training fees | (not set) | 0 (always) | No limit |

**Global settings**

| Setting | Value |
|---|---|
| Submission deadline | 30 days after the expense date |
| Level 2 threshold | Claim total above 5,000,000 VND |

## 6. Sample change request: CR-01

**Client entertainment claims always need Finance Manager approval**

| Item | Detail |
|---|---|
| Status | Proposed. Not approved and not applied to any document. |
| Requested by | Finance Manager (sample request) |
| Reason | Client entertainment is a sensitive cost. The Finance Manager wants a second check on every such claim, even below the Level 2 threshold. |
| Current rule | BR-04: the route depends only on the claim total. Level 2 is added when the total is above [5,000,000 VND], so a Client entertainment claim at or below the threshold goes to Level 1 only. |
| Requested change | Add a category setting "Always needs Level 2". If a claim has at least one line in such a category, the route is "Level 1 + Level 2" whatever the total. |
| Configuration or requirement change? | FR-15 lets the System Administrator change existing values (limits, thresholds). This request adds a new kind of rule, so it is a requirement change that needs development. |
| Effort (qualitative) | Small: one new category field and one rule change. 15 items to update or add (below) and 5 test cases to re-run. |
| Risk | More Level 2 work for the Finance Manager. The number of entertainment claims per month is unknown; ask Finance (Elicitation Plan). |
| Decision | Waiting for the Product Owner. If approved, the items below are updated together. |

**Impact if CR-01 is approved**

| Group | Document | Item | Change needed | Action |
|---|---|---|---|---|
| Direct | SRS | BR-04 Approval route | Add the category condition to the route rule. | Update |
| Direct | SRS | FR-15 Maintain categories and settings | Add the new category field. | Update |
| Direct | SRS | §3.4.2 Illustrative policy settings (Table 24) | Add a column "Always needs Level 2"; set Client entertainment to Yes. | Update |
| Direct | SRS | §7 Data model (Figure 8 and Table 36) | Add the new field to Expense Category. | Update |
| Direct | Diagram source | fig08_erd.drawio | Add the field to Expense Category and export Figure 8 again. | Update |
| Direct | SRS | §1.2 Scope and §2.3 Users (Finance Manager) | "Claims above the threshold" becomes "claims above the threshold or in a category that always needs Level 2". | Update |
| Direct | SRS | Appendix B, OQ-06 (Level 2 per claim) | Note that Level 2 can also come from the category, not only from the total. | Update |
| Direct | SRS | Figure 1 Claim form (route preview) | The route preview must show why Level 2 applies (total or category). | Update |
| Direct | Wireframe source | Wireframe of the claim form (Figure 1) | Update the route preview and export Figure 1 again. | Update |
| Direct | Elicitation Plan | Finance Manager questions (§4.3) | Ask how many client entertainment claims there are each month. | Update |
| Direct | Product Backlog | US-06 AC 1 | Add "and no line is in a category that always needs Level 2". | Update |
| Direct | Product Backlog | US-06 new AC 4 | "Given my claim has a Client entertainment line and a total of 800,000 VND, when I submit, then the route is Level 1 + Level 2." | Add |
| Direct | Product Backlog | US-15 AC 1 | Include the new setting when a category is created. | Update |
| Direct | Validation Workbook | TC-02 | Add a step: Client entertainment claim of 800,000 VND → route "Level 1 + Level 2". | Update |
| Direct | Validation Workbook | TC-19 | The new Parking category must include the new setting. | Update |
| Regression | Validation Workbook | TC-01, TC-07, TC-10, TC-11, TC-19 | Re-run: they check routing. Their claims have no Client entertainment line below the threshold, so the expected routes do not change. | Re-run |
| No change | SRS | BR-05, BR-09; Figures 4 and 6 (context, activity); §6.2 export mapping | An own claim is still re-routed (BR-05) and the route is still set at submission (BR-09). No new status, step or export column. | Review only |
