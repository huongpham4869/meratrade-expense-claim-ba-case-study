# BA Case Study

*MeraTrade Distribution – Expense Claim & Approval System*

**Author:** Pham Truong Que Huong · **Version:** 1.0 · **Date:** November 2026 · **Status:** Draft for portfolio, not approved

[README](../README.md) · [Elicitation Plan →](02-elicitation-plan.md)

---

**Contents**

- [1. Project overview](#1-project-overview)
- [2. Business problem and objectives](#2-business-problem-and-objectives)
- [3. Current process, pain points and gaps](#3-current-process-pain-points-and-gaps)
- [4. Solution options and recommendation](#4-solution-options-and-recommendation)
- [5. Proposed process](#5-proposed-process)
- [6. Key decisions](#6-key-decisions)
- [7. Requirements and validation](#7-requirements-and-validation)
- [8. Expected outcomes and how to evaluate them](#8-expected-outcomes-and-how-to-evaluate-them)
- [9. Scope, assumptions and limitations](#9-scope-assumptions-and-limitations)

## 1. Project overview

MeraTrade Distribution sells consumer goods to dealers and supermarkets in Vietnam. About 400 employees work in Da Nang (head office), Ha Noi and Ho Chi Minh City. Sales staff travel often. They pay for taxis, hotels, meals and client entertainment, and then claim the money back.

The project proposes an internal system for expense claims. A claim is submitted, approved, checked by Finance, exported to the accounting software as a CSV file and then recorded as paid.

### 1.1 Users

*Table 1. Users of the system*

| Role | What they do |
|---|---|
| **Employee** | Submits claims and tracks them. |
| **Line Manager** | Approves at Level 1. Comes from the reporting line, not from a system role. |
| **Finance Manager** | Approves at Level 2 when a claim is above the threshold. |
| **Finance Officer** | Reviews claims, exports them, records import results and payments. Does not review or pay their own claim. |
| **System Administrator** | Maintains categories, settings and employee data. Has no Finance permissions. |

### 1.2 My role as BA

- Analyzed the problem and defined the objectives and the MVP scope.

- Compared three solution options and recommended an approach.

- Wrote the SRS: requirements, business rules, wireframes, diagrams and data.

- Wrote the backlog: 16 user stories with acceptance criteria, 15 of them in the MVP.

- Designed the traceability matrix and the test cases.

- Planned the elicitation needed to confirm the open points.

- Tools: Word, Excel, draw.io and Figma.

## 2. Business problem and objectives

**Problem.** The current process runs on Excel, e-mail and manual entry by Finance. Employees cannot see where a claim is. Approvals by e-mail are slow and hard to trace. Policy rules are applied unevenly. The same receipt can be claimed twice without anyone noticing. Finance re-types every claim into the accounting software.

*Table 2. Objectives, problems and proposed measures*

| \# | Objective | Problem it answers | How it would be measured |
|---|---|---|---|
| 1 | Status visibility | Employees must ask Finance or their manager where a claim is. | Status inquiries per month |
| 2 | Consistent policy | Rules are checked by eye, so many claims are returned. | Share of claims returned at least once |
| 3 | Faster approval | Approval requests wait in e-mail, and nobody sees where a claim is stuck. | Days from submission to final approval and to payment |
| 4 | Stronger financial controls | A claim may be paid twice, approved by the wrong person or recorded wrongly. | Duplicates found before and after payment |
| 5 | Less repetitive Finance work | Finance re-types approved claims and chases approvals. | Finance time per claim; booking corrections per month |

## 3. Current process, pain points and gaps

Each row links a step of the current process to its pain point, cause, business impact and the MVP capability that answers it. The interviews in the Elicitation Plan will confirm this picture.

*Table 3. Current process, pain points and MVP capabilities*

| Current step and pain point | Cause | Business impact | MVP capability |
|---|---|---|---|
| **1. The employee prepares the claim in Excel.** Receipt, limit and deadline rules are not checked. | Checks happen later, by eye, and differ by person. | Claims are returned and reimbursement is delayed. | Checks on submit against one set of settings |
| **2. The employee e-mails the claim to the manager.** E-mails get lost. Nobody can see who approved or where the claim is. | No shared place to route and track claims. | Employees chase people. Approvals are hard to trace. | Routing, decisions, history, status and e-mail notifications in one system |
| **3. The employee hands paper receipts to Finance.** The same receipt can be claimed twice. | Nothing compares a receipt with earlier claims. | The same expense may be paid twice. | Duplicate warning; Finance decides on each flagged line |
| **4. Finance checks the claim and types each line into the accounting software.** Re-typing is slow and invites errors. | No structured data to pass to accounting. | Finance time goes into data entry. Booking errors are possible. | CSV export by batch; Finance records the import result for each claim |
| 5\. Finance pays outside the system. Employees cannot see when they are paid, and Finance cannot easily see which claims are booked and which are paid. | Claim, booking and payment data sit in separate files. | More status questions. A claim may be paid before it is booked, or paid twice. | Export status and payment recording on each claim; payment only after a successful import |

## 4. Solution options and recommendation

I did not assume that a new system must be built. Three options were compared on how well they answer the pain points, the effort to start and the main risk. No cost figures are available, so the comparison is qualitative.

*Table 4. Solution options compared*

| Option | Does it answer the pain points? | Effort to start | Main risk |
|---|---|---|---|
| **A. Improve Excel and e-mail**<br>Standard template, shared folder | Partly. Rules become clearer, but there is still no status tracking and no duplicate check, and Finance still re-types. | Lowest. Can start at once. | Most pain points stay. |
| **B. Configure an existing expense product** | Likely for the common flow. It must be checked against the Must requirements, the CSV layout and the status rules. | Medium. Fast start. | The company must follow the product’s way of working. Cost, data hosting and IT approval are open. |
| **C. Build a custom web app** | Yes, because it is built to the requirements. | Highest. Longest. | Cost and delivery time. |

**Recommendation.** Start with a fit-gap of one or two existing expense products against the Must requirements (option B). Build a custom web app (option C) only if a Must requirement cannot be met, or if cost, data hosting or IT rules out the products. Option A is not enough, because status tracking, duplicate control and re-typing stay as they are. The SRS is written so that it can guide either a fit-gap or a build.

## 5. Proposed process

[![Main flow from claim to payment](../assets/diagrams/main-flow.png)](../assets/diagrams/main-flow.png)

*Figure 1. Main flow from claim to payment. Italic labels show the claim status or export status after a step. The detailed flow with all checks and exceptions is SRS Figure 6.*

- An approver or Finance can return a claim with a comment. The employee corrects it and resubmits it, and approval restarts at Level 1, because a returned claim can be changed in every field.

- Level 2 is added when the claim total is above the threshold, \[5,000,000 VND\] in the examples. Finance sets the real value.

- The system is not connected to the accounting software. Finance imports the CSV file by hand and then records the result for each claim: Imported or Not imported.

- While the import result is unknown, the claim stays Pending Import Result. It cannot be exported again, returned or paid.

*Table 5. Claim statuses and who acts next*

| Status | Meaning | Who acts next |
|---|---|---|
| **Draft** | Being prepared by the employee. | Employee: complete and submit. |
| **Pending Approval** | Waiting for approval at Level 1 or Level 2. | Current approver: approve, return or reject. |
| **Returned** | Sent back with a comment. | Employee: correct and resubmit, or cancel. |
| **Finance Review** | All required approvals are done. | Finance Officer: check receipts and potential duplicates, then verify, return or reject. |
| **Finance Verified** | Checked by Finance. The export status shows the accounting step. | Finance Officer: export, record the import result, then record the payment. |
| **Paid** | Payment recorded. | Nobody. Final. |
| **Rejected** | Closed without reimbursement. | Nobody. Final. |
| **Cancelled** | Closed by the employee. | Nobody. Final. |

### 5.1 Export status is a separate field

Claim status shows where the claim is in the business process. Export status shows whether the claim has reached the accounting software. Generating a file and a successful import are different events, so they have different values.

*Table 6. Export status values*

| Export status | Meaning |
|---|---|
| **Not Exported** | No export file has been generated for the claim. |
| **Pending Import Result** | The file has been generated. Finance has not yet recorded the accounting result. |
| **Imported** | Accounting imported the claim. Payment can be recorded. |
| **Import Failed** | Accounting did not import the claim. It can be corrected and exported again, or returned. |

## 6. Key decisions

### 6.1 Keep claim status and export status separate

**Problem.** Booking and payment happen outside the system. If “file generated” were treated as “booked”, Finance could pay a claim that accounting never received.

**Choice.** Two fields. A claim can be paid only when its export status is Imported. While the result is unknown it stays Pending Import Result and cannot be exported again, returned or paid.

**Trade-off.** One more status to explain and test. To be confirmed with Finance and IT: how the accounting software reports results, and whether it processes a file as a whole or claim by claim.

### 6.2 Warn about duplicates and let Finance decide

**Problem.** Matching details do not prove a duplicate. Two taxi rides at the same fare on one day are normal.

**Choice.** The system matches on the invoice identifiers (seller tax code, invoice symbol and number). When they are missing, it falls back to claimant, date, category and amount. A match is a potential duplicate: the claimant sees a warning and may go back or choose “Submit anyway”. It becomes a confirmed duplicate only when a Finance Officer marks it so, and only then is the claim stopped.

**Trade-off.** One extra step for the claimant, and some false warnings. Only exact matches are found, so a duplicate with a changed date or amount still depends on the receipt review. To be confirmed with Finance: which details identify the same invoice.

### 6.3 Use a CSV file while the import template is unknown

**Problem.** The accounting import template is not known, and neither is whether an API exists.

**Choice.** Each batch produces one CSV file with one row per expense line. Finance imports it by hand and records one result per claim: Imported, or Not imported with a reason. A claim that waits for a result cannot be put in another batch, which prevents a second export.

**Trade-off.** Finance keeps one manual step. To be confirmed with Finance and IT: the template, the GL and cost center mapping, and whether VAT columns are needed.

### 6.4 Financial controls and approval exceptions

**Problem.** A control only helps where a second person checks a decision or a payment. Applied to every step, it would slow Finance down without lowering any risk.

**Choice.** Restrict by risk. Nobody approves their own claim. A Finance Officer does not review or record payment for their own claim, and does not review a claim they approved as line manager. Export and import-result recording only record facts, so they are not restricted. The System Administrator has no Finance permissions and cannot change their own role, and changes to roles, reporting lines and settings are kept in a change history.

**Trade-off.** At least two Finance Officers are needed. To be confirmed with the CFO and the Finance Manager: whether these rules match the company’s control policy.

**Approval exceptions.** Level 1 is the line manager and Level 2 is the Finance Manager. If the approver would be the claimant, the level goes to the claimant’s line manager, and when one person holds both levels, one approval is enough. The MVP has no delegation: when an approver has left or is away for long, the employee data is updated and the claimant withdraws and resubmits the claim. To be confirmed with the CFO: who approves the General Director’s claims, and who covers Level 2 while the Finance Manager is away.

## 7. Requirements and validation

The package has four documents besides this case study:

- 02 Elicitation Plan: the planned interviews, the points to confirm and the baseline measures.

- 03 SRS: 16 functional requirements, 12 business rules and 8 non-functional requirements, with wireframes, diagrams, the accounting export, the data model, a decision log and the open questions.

- 04 Product Backlog & Delivery Plan: 16 user stories with 68 acceptance criteria, priorities and a proposed delivery sequence. Fifteen stories are in the MVP; the Expense Claim Report is planned for later.

- 05 Validation Workbook: a UAT overview, a traceability matrix and 22 test cases, of which 21 are UAT cases and 1 is a technical test. Every acceptance criterion of an MVP story has a test case. The test cases are designed; none has been run.

The table shows how six high-risk situations are checked. The full traceability matrix is in the Validation Workbook.

*Table 7. How six high-risk situations are checked*

| Situation | Expected result | Test case |
|---|---|---|
| A claim exactly at the threshold, then one above it | At \[5,000,000 VND\] the claim needs Level 1 only. Above it, Level 1 and Level 2. | TC-02 |
| No line manager, or the line manager is inactive | Submission is blocked and the employee is told to contact the System Administrator. | TC-10 |
| A returned claim is corrected and resubmitted | Approval restarts at Level 1. No line becomes late only because it waited for approval. | TC-06, TC-07 |
| An invoice that was already paid in another employee’s claim | The claimant sees only a warning. The approver sees a summary of the matched line. If Finance marks it “Confirmed duplicate”, the claim cannot be verified. | TC-08 |
| The import result is not known yet | The claim stays Pending Import Result: no new export, no return and no payment. | TC-13 |
| A Finance Officer approved a claim as line manager, or the claim is their own | The Finance Officer cannot review it or record its payment; another Finance Officer does. The System Administrator cannot open claims or batches. | TC-20, TC-17 |

UAT works through the screens. Requests sent outside the screens, simultaneous actions and forced failures are technical tests for IT/QA. Only the forced failures have a test case so far; the others are planned.

## 8. Expected outcomes and how to evaluate them

The measures in section 2 show what would be measured, not what has been achieved. Test cases only check that the system does what the requirements say; they do not prove that a measure will improve.

1.  **Measure the current state first.** The Elicitation Plan defines each baseline measure and where the data could come from.

2.  **Set targets with Finance** once the baseline is known.

3.  **Measure again after the system is in use** and compare with the baseline.

## 9. Scope, assumptions and limitations

### 9.1 Scope and assumptions

This case study describes proposed work. The interviews are planned, the test cases are designed but not run, and policy values such as the approval threshold are examples until Finance confirms them.

*Table 8. MVP scope, later items and main assumptions*

| Category | Items |
|---|---|
| **In the MVP** | • Submit claims, with checks on submit<br>• One or two approval levels by threshold; withdraw, correct and resubmit<br>• Duplicate warnings and Finance decisions<br>• Finance review, CSV export and import results<br>• Payment recording<br>• Status tracking, history and e-mail notifications<br>• Administration with a change history; access by role |
| **Out of scope** | • Bank transfers and tax calculation<br>• Cash advances, corporate cards, foreign currencies<br>• OCR, API integration, a mobile app |
| **Later** | • The Expense Claim Report<br>• Out-of-office approvers, delegation, reminders and escalation<br>• An approval threshold per trip<br>• Correcting a claim after it is booked |
| **Main assumptions** | • The accounting software imports a CSV file and accepts or rejects a whole claim.<br>• Finance pays outside the system, after the claim is booked.<br>• The System Administrator enters employee and line-manager data from HR data.<br>• A desktop browser is enough for the first release. |

### 9.2 What stays manual or open in the MVP

The interviews in the Elicitation Plan have not been held yet, so each point below still needs a stakeholder answer. All open questions are in SRS Appendix B.

*Table 9. What stays manual or open in the MVP*

| Topic | In the MVP | To confirm |
|---|---|---|
| **Accounting import** | Finance imports the CSV file by hand and records the result for each claim. A wrongly recorded result is corrected in the accounting software by hand. | The import template, VAT details and how results are reported, with Finance Officers and IT |
| **Payment** | Finance pays outside the system and records the date and reference for each claim. A wrong date or reference can be corrected, with a history. | Whether payment comes before or after booking, with the Finance Manager |
| **Approver absence** | There is no delegation. During a short absence the claim waits. For a long absence or a leaver, the employee data is updated and the claimant withdraws and resubmits the claim. | Who covers Level 2 for the Finance Manager, with the CFO and the Finance Manager |
| **Senior managers’ claims** | Every claimant needs a line manager in the data. For the General Director this is a designated approver. | Who that approver is, with the CFO |
| **Approval threshold** | The threshold is checked for each claim. A trip split into several claims could avoid Level 2. | Per claim or per trip, with the Finance Manager |
| **Employee data and leavers** | The System Administrator enters employees and line managers from HR data. Draft and Returned claims of a leaver are not paid through the system. | Who owns the data and how leavers are handled, with HR |
| **Reporting** | The MVP has no report. The monthly expense summary is still prepared outside the system. | Which figures Finance needs each month, with the Finance Manager |

CR-01 in the Validation Workbook is a sample change request. It is not approved and not applied.
