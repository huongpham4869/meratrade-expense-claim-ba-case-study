# Product Backlog & Delivery Plan

*MeraTrade Distribution – Expense Claim & Approval System*

**Author:** Pham Truong Que Huong · **Version:** 1.0 · **Date:** November 2026 · **Status:** Draft for portfolio, not approved

[← SRS](03-srs.md) · [README](../README.md) · [RTM & Test Cases →](05-rtm-and-test-cases.md)

---

**Contents**

- [1. Introduction](#1-introduction)
- [2. Product Backlog](#2-product-backlog)
- [3. User Stories and Acceptance Criteria](#3-user-stories-and-acceptance-criteria)
- [4. Delivery Plan](#4-delivery-plan)

## 1. Introduction

This document holds the product backlog: the user stories with their acceptance criteria, and a proposed delivery plan. Requirement IDs (FR) refer to the SRS; stories US-01 to US-16 match FR-01 to FR-16 one to one. The Validation Workbook traces each story to its test cases. Priorities use MoSCoW to show what the MVP needs; the proposed build order is in chapter 4. Acceptance criteria that depend on an open question in the SRS may change when it is answered.

## 2. Product Backlog

*Table 1. Product backlog*

| ID | User story | Epic | Priority | SRS |
|---|---|---|---|---|
| **US-01** | Create a claim with lines and receipts | Submit claims | Must | FR-01 |
| **US-02** | Check my claim on submit | Submit claims | Must | FR-02 |
| **US-03** | Duplicate warning | Submit claims | Must | FR-03 |
| **US-04** | Withdraw or cancel | Submit claims | Must | FR-04 |
| **US-05** | Correct and resubmit | Submit claims | Must | FR-05 |
| **US-06** | Automatic approval routing | Approve claims | Must | FR-06 |
| **US-07** | Approve, return or reject | Approve claims | Must | FR-07 |
| **US-08** | Finance review | Finance review | Must | FR-08 |
| **US-09** | Generate export file | Export and payment | Must | FR-09 |
| **US-10** | Record import result | Export and payment | Must | FR-10 |
| **US-11** | Record payment | Export and payment | Must | FR-11 |
| **US-12** | Claim status and history | Tracking | Must | FR-12 |
| **US-13** | E-mail notifications | Tracking | Must | FR-13 |
| **US-14** | Expense Claim Report | Administration and reporting | Won’t (later) | FR-14 |
| **US-15** | Categories and settings | Administration and reporting | Must | FR-15 |
| **US-16** | Employees and departments | Administration and reporting | Must | FR-16 |

**Why most stories are Must.** The MVP is the smallest flow that takes a claim from submission to a recorded payment, with the controls that make it safe to use. Leaving out a Must story breaks that flow.

**US-04 Withdraw or cancel is a Must.** The MVP has no delegation, so withdrawing and resubmitting is how a claim is moved when its approver has left or is away for long (SRS Table 19). It also lets a claimant fix a mistake without waiting for a return.

**US-14 Expense Claim Report is not in the MVP.** The claim-to-payment flow works without it, and Finance has not yet confirmed which figures it needs each month (SRS OQ-11). The story stays in the backlog for a later release.

**US-13 E-mail notifications is a Must.** Without e-mails, approvers and claimants would have to check the system to learn that a claim needs action, and approvals would be slow. Only the basic e-mails are in the MVP; reminders and escalation are not.

## 3. User Stories and Acceptance Criteria

### 3.1 US-01: Create a claim with lines and receipts

As an employee, I want to create a claim with several expense lines and receipts, so that I can request reimbursement in one place.

*Table 2. US-01 acceptance criteria*

| AC | Given / When / Then |
|---|---|
| 1 | Given I am signed in, when I create a claim with two lines and save it, then it is saved as Draft and the total is the sum of the lines. |
| 2 | Given a Draft claim, when I attach a PDF, JPG or PNG file of up to \[10 MB\] to a line, then the file is shown on that line; when I attach a file of another type or a larger file, then it is refused with a message. |
| 3 | Given my claim is Draft or Returned, when I open it, then I can edit the claim, add, edit or remove lines and attach files. Given it is in any other status, when I open it, then I cannot change its lines or attachments. |

### 3.2 US-02: Check my claim on submit

As an employee, I want the system to check my claim when I submit it, so that I can fix problems before my manager sees it.

*Table 3. US-02 acceptance criteria*

| AC | Given / When / Then |
|---|---|
| 1 | Given a line above its category’s receipt threshold has no file, when I submit, then submission is blocked and the line shows “Receipt required”. A line at or below the threshold needs no receipt. |
| 2 | Given my claim has no purpose or no line, or a line has a missing or invalid value, when I submit, then submission is blocked and every issue is shown at the same time, next to the field or line. A value is missing when the line has no category, date, amount or description. A value is invalid when the amount is zero, negative or not a whole number, the date is in the future or the description is longer than \[200\] characters. |
| 3 | Given a line is above its category limit, or its expense date is more than \[30\] days before its first-submitted date, when I submit, then the line is flagged “Over limit” or “Late” as a warning, and I must enter a justification before the claim is submitted. |
| 4 | Given a line uses a category that has been deactivated, when I submit, then submission is blocked until I choose an active category. |

### 3.3 US-03: Duplicate warning

As an employee, I want to be warned when an expense looks like one already claimed, so that I do not claim it twice by mistake.

*Table 4. US-03 acceptance criteria*

| AC | Given / When / Then |
|---|---|
| 1 | Given a line has the same seller tax code, invoice symbol and invoice number as another line that is not in a Rejected or Cancelled claim, when I submit, then I see a “Potential duplicate” warning that does not show the other claim. If one of the three invoice details is missing, this check is skipped for that line. |
| 2 | Given I already have a line with the same expense date, category and amount in a claim that is not Rejected or Cancelled, when I submit, then the new line is flagged “Potential duplicate”, whether or not it has invoice details. |
| 3 | Given the only issue left is a duplicate warning, when I choose “Go back and edit”, then nothing is submitted; when I choose “Submit anyway”, then the claim is Pending Approval, the flag stays on the line and the history records my choice. |

### 3.4 US-04: Withdraw or cancel

As an employee, I want to withdraw or cancel a claim, so that I can stop a claim I no longer need.

*Table 5. US-04 acceptance criteria*

| AC | Given / When / Then |
|---|---|
| 1 | Given my claim is Pending Approval, when I withdraw it, then it becomes Draft, earlier approvals no longer count, and an approver who opened it before can no longer approve, return or reject it. |
| 2 | Given my claim is Draft or Returned, when I cancel it, then it becomes Cancelled and cannot be edited or submitted. |
| 3 | Given my claim is in Finance Review or a later status, when I open it, then Withdraw and Cancel are not available. |
| 4 | Given my line manager was changed while my claim waits for the previous one, when I withdraw the claim and submit it again, then it goes to my new line manager at Level 1. |

### 3.5 US-05: Correct and resubmit

As an employee, I want to correct and resubmit a returned claim, so that I do not have to start again.

*Table 6. US-05 acceptance criteria*

| AC | Given / When / Then |
|---|---|
| 1 | Given my claim is Returned, when I open it, then I see the return comment and can correct the claim. |
| 2 | Given my claim was returned by an approver or by Finance, when I resubmit it and the checks pass, then the route is recalculated from the new total and approval restarts at Level 1 with my line manager. |
| 3 | Given a line was first submitted within \[30\] days of its expense date, when I resubmit after that, then it is not flagged “Late”; a new line uses the resubmission date, and a changed expense date is checked against the line’s original first-submitted date. |
| 4 | Given Finance recorded duplicate decisions and then returned my claim, when I resubmit, then the duplicate check runs again, the earlier decisions no longer apply and the history still shows them. |

### 3.6 US-06: Automatic approval routing

As an employee, I want my claim to go to the right approver automatically, so that I do not have to chase people by e-mail.

*Table 7. US-06 acceptance criteria*

| AC | Given / When / Then |
|---|---|
| 1 | Given my claim total is at or below \[5,000,000 VND\], when I submit, then the route is “Level 1 only”. Given the total is above that value, when I submit, then the route is “Level 1 + Level 2”. In both cases my line manager is the first approver. |
| 2 | Given I have no line manager, or my line manager is inactive, when I submit, then submission is blocked and I am told to contact the System Administrator. |
| 3 | Given one person would hold both levels, because my line manager is the Finance Manager, or because I am the Finance Manager and Level 2 is re-routed to my line manager, when that person approves once, then both levels are complete and the claim moves to Finance Review. |

### 3.7 US-07: Approve, return or reject

As a line manager or Finance Manager, I want to see the claims waiting for me and decide on them, so that decisions are quick and recorded.

*Table 8. US-07 acceptance criteria*

| AC | Given / When / Then |
|---|---|
| 1 | Given a claim is waiting for me, when I open it from my approval list, then I see its lines, receipts, flags and justifications. For a potential duplicate I see a summary of the matched line: claim ID, claimant, expense date, category, amount and claim status. The summary gives no access to the other claim. |
| 2 | Given the route needs Level 2 after my Level 1 approval, when I approve, then the claim stays Pending Approval, and the Level 2 approver becomes the current approver and is e-mailed. Given mine is the last required level, when I approve, then the claim moves to Finance Review. |
| 3 | Given a claim is waiting for me, when I return or reject it without a comment, then the action is not accepted; with a comment, the status becomes Returned or Rejected and the claimant is e-mailed the comment. |
| 4 | Given a claim is not assigned to me, when I try to approve it, then the action is refused. |

### 3.8 US-08: Finance review

As a Finance Officer, I want to check claims, decide on potential duplicates and verify, return or reject them, so that only valid expenses are paid.

*Table 9. US-08 acceptance criteria*

| AC | Given / When / Then |
|---|---|
| 1 | Given claims are in Finance Review, when I open the Finance list, then I see each claim with its claimant, total and flags. |
| 2 | Given a line is flagged as a potential duplicate, when I try to verify before every flagged line has a decision, then verification is blocked. When every flagged line is “Not a duplicate” and I verify, then the claim is Finance Verified with export status Not Exported. |
| 3 | Given I record “Confirmed duplicate” on a line, when I choose the next action, then Verify is not available and I can only return or reject the claim with a comment. |
| 4 | Given a Finance Verified claim is Pending Import Result or Imported, when I open it, then Return is not available. Given it is Not Exported or Import Failed, when I return it with a comment, then it becomes Returned and its export status is reset to Not Exported. |
| 5 | Given a claim is my own, when I open it, then I cannot record duplicate decisions on it or verify, return or reject it; another Finance Officer can. |
| 6 | Given I approved a claim as its approver, when it reaches Finance Review, then I cannot record duplicate decisions on it or verify, return or reject it; another Finance Officer can. |

### 3.9 US-09: Generate export file

As a Finance Officer, I want to export verified claims to a file, so that I do not have to re-type them in the accounting software.

*Table 10. US-09 acceptance criteria*

| AC | Given / When / Then |
|---|---|
| 1 | Given Finance Verified claims exist, when I open the export screen, then only claims with export status Not Exported or Import Failed are listed. A claim whose claimant has been deactivated is listed and exported like any other. |
| 2 | Given I select three eligible claims, when I generate the file, then one CSV file has one row per expense line (SRS §6.2) and the three claims are Pending Import Result with the batch ID. |
| 3 | Given one selected claim has a category with no GL account code and another a department with no cost center code, when I generate the file, then both are left out with their reasons and stay Not Exported, and the other claims are in the file. |
| 4 | Given another Finance Officer exported one of my selected claims after I opened the screen, when I generate my file, then that claim is left out as “No longer eligible”; if no selected claim is still eligible, no batch is created. |
| 5 | Given the file cannot be generated, when I select Generate, then an error is shown, no batch is created and no export status changes. This criterion is checked by a technical test. |

### 3.10 US-10: Record import result

As a Finance Officer, I want to record the import result of each exported claim, so that I know which claims are booked and which need fixing.

*Table 11. US-10 acceptance criteria*

| AC | Given / When / Then |
|---|---|
| 1 | Given a claim is in a batch and its import result is not known yet, when I open the batch list, then the batch is shown as needing a result; when I leave the result empty, then the claim stays Pending Import Result and cannot be exported again, returned or paid. |
| 2 | Given a claim is Pending Import Result, when I record “Imported”, then its export status becomes Imported and the claim is no longer offered for export. |
| 3 | Given a claim is Pending Import Result, when I record “Not imported”, then a reason is required, the export status becomes Import Failed and the claim can be exported again in a new batch. |
| 4 | Given my download failed, when I download the batch file again, then I get the same file and batch ID, with no new batch and no status change. |
| 5 | Given I recorded a result, when the claim history is opened, then it shows the batch ID, the result, the reason if any, my name and the date and time. |
| 6 | Given a user who is not a Finance Officer, including the System Administrator, when they open the batch list or a batch link, then access is refused and they cannot record any import result. |

### 3.11 US-11: Record payment

As a Finance Officer, I want to record payment only for claims that accounting has imported, so that the claim status matches what was really paid.

*Table 12. US-11 acceptance criteria*

| AC | Given / When / Then |
|---|---|
| 1 | Given a Finance Verified claim with export status Imported, when I enter the payment date and reference and confirm, then the claim becomes Paid and the claimant is e-mailed; when the date or the reference is empty, then the payment is not saved. |
| 2 | Given the export status is Not Exported, Pending Import Result or Import Failed, when I open the claim, then Record payment is not available. |
| 3 | Given the claim is my own, when I open it, then Record payment is not available to me; another Finance Officer can record it. |
| 4 | Given the claim is already Paid, when I record payment again from a page opened earlier, then the action is refused and no second payment is recorded. |
| 5 | Given a Paid claim has a wrong payment date or reference, when a Finance Officer who is not the claimant corrects it, then the claim stays Paid, the new values are shown, and the history keeps the old and new values, the user and the date and time. |

### 3.12 US-12: Claim status and history

As an employee, I want to see my claim's status, approver and history, so that I do not have to ask Finance.

*Table 13. US-12 acceptance criteria*

| AC | Given / When / Then |
|---|---|
| 1 | Given I have claims in different statuses, when I open My Claims, then I see each claim’s status, total and current approver and, for Finance Verified and Paid claims, the export status and the latest batch ID. |
| 2 | Given a claim was returned and resubmitted, when I open its history, then I see each action with user, date, time and comment. |
| 3 | Given a claim has history entries, when any user views them, then no entry can be edited or deleted. |
| 4 | Given I am not the claimant, an approver of the claim, a Finance Officer or the Finance Manager, when I open the claim by its link, then access is refused; this includes the System Administrator. |
| 5 | Given my permissions, when I sign in, then I see only the menus I can use: My Claims for everyone, Approvals when claims are assigned to me, Finance for Finance Officers and Administration for System Administrators. |

### 3.13 US-13: E-mail notifications

As a claimant or approver, I want an e-mail when a claim needs my action or changes, so that nothing waits unnoticed.

*Table 14. US-13 acceptance criteria*

| AC | Given / When / Then |
|---|---|
| 1 | Given I am the approver of a claim, when the claim is assigned to me at Level 1 or Level 2, then I receive an e-mail with the claim ID and a link. |
| 2 | Given I submitted a claim, when it is returned, rejected or paid, then I receive an e-mail with the comment or the payment date. |
| 3 | Given the e-mail service fails, when an approver approves a claim, then the approval stays saved, the claim waits for the next approver and the failure is logged for IT. This criterion is checked by a technical test. |

### 3.14 US-14: Expense Claim Report

As a Finance Manager or Finance Officer, I want a report of expense claim amounts by status, so that I can see what is claimed, verified, imported and paid without building Excel files by hand.

Not in the MVP. The criteria below are kept for a later release and have no test case yet.

*Table 15. US-14 acceptance criteria*

| AC | Given / When / Then |
|---|---|
| 1 | Given claims exist in several departments, when I open the Expense Claim Report for an expense month, then I see claim line amounts by department and category. Each line is counted in the month of its expense date and in one of four columns by the state of its claim: Awaiting approval or review, Finance verified, Imported to accounting, or Paid. Draft, Returned, Rejected and Cancelled claims are not counted. |
| 2 | Given a report is on screen, when I select Download, then I get a CSV file with the same figures. |
| 3 | Given I am a Finance Officer or the Finance Manager, when I open the report, then I can view and download it. Given a user has another system role, when they open the report, then access is refused. |

### 3.15 US-15: Categories and settings

As a System Administrator, I want to maintain categories, limits, the deadline and the approval threshold, so that policy changes need no development work.

*Table 16. US-15 acceptance criteria*

| AC | Given / When / Then |
|---|---|
| 1 | Given I am the System Administrator, when I create a category with a GL account code, receipt threshold and limit, then employees can choose it on new lines. |
| 2 | Given some claims are already submitted, when I change the Level 2 threshold, then claims submitted or resubmitted afterwards use the new value, and claims already submitted keep their route. |
| 3 | Given a category is in use, when I deactivate it, then it cannot be chosen on new lines, and lines of claims already submitted keep it. |
| 4 | Given I change a category limit or a policy setting, when I save, then the change history shows the field, the old and new value, my name and the date and time, and no entry can be edited or deleted. |

### 3.16 US-16: Employees and departments

As a System Administrator, I want to maintain employees, departments and line managers, so that claims go to the right approver.

*Table 17. US-16 acceptance criteria*

| AC | Given / When / Then |
|---|---|
| 1 | Given I set employee B’s line manager to employee A, when B submits a claim, then A is the Level 1 approver; claims B submitted before the change keep their approver. |
| 2 | Given an employee has submitted claims, when I deactivate the employee, then they cannot sign in or be assigned as an approver, and their submitted claims do not change. |
| 3 | Given I edit an employee, when I set the system role, then the employee has at most one system role, and the System Administrator role adds no access to claims, batches or Finance actions. |
| 4 | Given I edit an employee, when I set the employee as their own line manager, then the change is refused with a message and the line manager stays as it was. |
| 5 | Given I am a System Administrator, when I try to change my own system role, line manager or active flag, then the change is refused; another System Administrator can make it. |
| 6 | Given I change an employee’s system role, line manager or active flag, or a department’s cost center code, when I save, then the change history records the old and new value, my name and the date and time. |

## 4. Delivery Plan

*Table 18. Proposed delivery stages*

| Stage | Main BA work | Output |
|---|---|---|
| **1. Confirm requirements** | Run the interviews in the Elicitation Plan. Get the real accounting import template. Confirm the decisions in SRS Appendix A and the open questions marked “Baseline” in SRS Appendix B. Fit-gap one or two expense products against the Must requirements. | Updated SRS; build-or-buy decision |
| **2. Design** | Product: configuration and the import file. Custom build: screens and data design with the team. | Agreed configuration or design; refined backlog |
| **3. Build** | Clarify stories for the team. Check the CSV file with Finance using test data. | Working increments, Must stories first |
| **4. Test and UAT** | Run UAT with claimants, approvers and Finance. Agree the technical tests with IT/QA (SRS chapter 8). Track defects and change requests. | UAT sign-off |
| **5. Release and support** | Go-live checklist. Support during the first weeks. Collect feedback for the later stories and future scope. | System in use; list of follow-up changes |

Table 19 proposes the order in which the stories could be built, or configured and tested if a commercial product is chosen. The order follows the dependencies between stories, not only their priority.

*Table 19. Proposed MVP delivery sequence*

| Increment | User stories | Why this order |
|---|---|---|
| **1. Submit and approve** | US-15, US-16, US-01, US-02, US-06, US-07, US-12 | Categories, settings, employees and line managers must exist before a claim can be checked and routed. After this increment a claim can be submitted, approved and tracked. |
| **2. Check and correct** | US-03, US-04, US-05, US-08, US-13 | Duplicate warnings and Finance review work on submitted claims. Withdrawal and resubmission need the routing and return actions from increment 1. |
| **3. Export and pay** | US-09, US-10, US-11 | Export needs Finance Verified claims (US-08), import results need a batch (US-09) and payment needs an Imported claim (US-10). The real accounting import template is needed before this increment starts (SRS OQ-02). |
| **Later** | US-14 | The Expense Claim Report is added after the MVP, once Finance has confirmed which figures it needs. |

**Go-live checklist.** Stage 5 includes these confirmations. They are not open requirement questions, but go-live waits for them:

**Retention.** How long claims, receipts and history are kept, and whether paper receipts or original e-invoice files must still be kept (SRS NFR-08).

**Cut-over.** How claims still in the Excel and e-mail process are finished, and from which date new claims must use the system.

**Absence cover.** Who covers Level 2 while the Finance Manager is away, and who instructs the System Administrator to update approver data (SRS Table 19, OQ-23).
