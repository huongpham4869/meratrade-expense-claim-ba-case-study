# Software Requirements Specification (SRS)

*MeraTrade Distribution – Expense Claim & Approval System*

**Author:** Pham Truong Que Huong · **Version:** 1.0 · **Date:** November 2026 · **Status:** Draft for portfolio, not approved

[← Elicitation Plan](02-elicitation-plan.md) · [README](../README.md) · [Product Backlog →](04-product-backlog-and-delivery-plan.md)

---

**Contents**

- [1. Introduction](#1-introduction)
- [2. Overall Description](#2-overall-description)
- [3. Specific Requirements](#3-specific-requirements)
- [4. Non-Functional Requirements](#4-non-functional-requirements)
- [5. System Models and Diagrams](#5-system-models-and-diagrams)
- [6. External Interface Specifications](#6-external-interface-specifications)
- [7. Data Requirements](#7-data-requirements)
- [8. Testing Requirements](#8-testing-requirements)
- [9. Appendix](#9-appendix)

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) describes what MeraTrade Distribution's Expense Claim & Approval System must do. It defines the claim process, the business rules, the functional and non-functional requirements, the external interfaces and the data the system needs. It can guide a custom build or a fit-gap review of a commercial expense product (Appendix A). The requirements and business rules apply to both options. The wireframes, the data model and the saving rules in NFR-04 describe a custom build; for a configured product they only show the expected behavior.

The intended readers are the project sponsor and Finance, who confirm the rules; the delivery team, who design and build the system; and the testers, who prepare acceptance tests.

### 1.2 Scope

The system manages expense claims from creation and submission through approval, Finance review, accounting export and payment recording. Table 1 shows what the first release (MVP) includes and excludes.

*Table 1. Scope of the MVP*

| In scope (MVP) | Out of scope |
|---|---|
| • Create claims with one or more expense lines and attach receipt files.<br>• Check required data, receipts, spending limits and the submission deadline on submit.<br>• Warn about potential duplicate expenses; Finance decides on each flagged line.<br>• Route each claim to one or two approval levels based on its total.<br>• Approve, return or reject; withdraw, cancel, correct and resubmit.<br>• Finance review, CSV export to the accounting software and recording of the import result.<br>• Record payments made outside the system.<br>• Claim status, history and e-mail notifications.<br>• Maintain categories, policy settings, employees and departments, with a change history.<br>• Access by role, with separation of duties for approval, Finance review and payment recording. | • Making payments or bank transfers.<br>• Tax calculation and accounting compliance checks.<br>• Cash advances, corporate cards and foreign currencies.<br>• Reading receipts with OCR or AI.<br>• Direct API integration and automatic HR synchronization.<br>• Building the company sign-in service (SSO).<br>• Technical architecture and infrastructure.<br>• A mobile app. |

Later (not in the MVP): the Expense Claim Report (FR-14), out-of-office approvers and delegation, reminders and escalation, automatic re-routing of open claims when an approver changes or leaves, an approval threshold per trip, correcting a claim after it has been booked in accounting, and a warning when the same claim is edited in two windows.

### 1.3 Definitions, Acronyms, and Abbreviations

*Table 2. Definitions*

| Term | Meaning |
|---|---|
| **Claim** | A request for reimbursement with one or more expense lines. |
| **Claimant** | The employee who creates and submits a claim. |
| **Expense line** | One expense in a claim: category, expense date, amount, description, optional invoice identifiers and any receipt files. |
| **First-submitted date** | The date a line was first submitted. A return, withdrawal or resubmission does not change it. Used for the late check. It is kept on the line because a line added to a returned claim gets its own date. |
| **Approval route** | “Level 1 only” or “Level 1 + Level 2”. Set on each submission. |
| **Current approval level / current approver** | Fields on the claim that show who must act next: the claimant’s line manager at Level 1, the Finance Manager at Level 2, or the person a level is re-routed to under BR-05. They are not claim statuses. |
| **Blocking issue** | A problem found on submit that stops the claim from being submitted. The full list is in FR-02. |
| **Export batch** | A group of claims exported in one CSV file with a unique batch ID. The file is stored with the batch. |
| **Export status** | A field, separate from claim status, that shows whether the claim has reached the accounting software (§3.1.2). |
| **Import result** | What Finance records after checking the accounting software: Imported or Not imported. |
| **Potential duplicate** | A line that the system matched with another line under BR-10. A match is a warning, not proof. |
| **Confirmed duplicate** | A potential duplicate that a Finance Officer has reviewed and marked as a duplicate. Only a confirmed duplicate stops Finance verification. |
| **Invoice identifiers** | Seller tax code, invoice symbol and invoice number of an invoice. |
| **GL account code** | The accounting code of an expense category. |
| **Cost center code** | The accounting code of a department. |
| **Policy settings** | Category receipt thresholds and limits, the submission deadline and the Level 2 threshold. |
| **System role** | An optional role that adds permissions: Finance Officer, Finance Manager or System Administrator. An employee has at most one. |
| **MoSCoW** | Priority scale: Must, Should, Could, Won’t. |

*Table 3. Acronyms and ID prefixes*

| Abbreviation | Meaning |
|---|---|
| **AC** | Acceptance criterion |
| **BR** | Business rule |
| **CSV** | Comma-separated values: the export file format |
| **FR** | Functional requirement |
| **GL** | General ledger |
| **MVP** | Minimum viable product |
| **NFR** | Non-functional requirement |
| **OQ** | Open question |
| **RTM** | Requirements traceability matrix |
| **SSO** | Single sign-on with the company account |
| **UAT** | User acceptance testing |
| **UC** | Use case |
| **US** | User story |

### 1.4 References

Table 4 lists the public sources used for desk research and the standards and notations that shaped this document. They show common practice in expense tools. Using them is not a claim of conformance.

*Table 4. References*

| No. | Source | Used for |
|---|---|---|
| 1 | [Zoho Expense Help – Configuring Approvals](https://www.zoho.com/au/expense/help/configuring-approvals/) | Approval workflow |
| 2 | [Zoho Expense FAQ – What is policy violation?](https://www.zoho.com/us/expense/kb/expenses/expense-policy-violation/) | Policy checks |
| 3 | [Zoho Expense FAQ – Delegate vs Out-of-office Approver](https://www.zoho.com/us/expense/kb/delegation/difference-delegates-out-of-office-approver/) | Future approval options |
| 4 | [SAP Concur Community – “Easily Determine If I’ve Already Expensed An Item”](https://community.concur.com/t5/Concur-Expense-Forum/Easily-Determine-If-I-ve-Already-Expensed-An-Item/m-p/8083) | Duplicate warnings |
| 5 | [Software Freedom Conservancy – Requirements for the Reimbursement System](https://f.sfconservancy.org/NPO-Accounting/npo-accounting-ikiwiki/src/commit/8018097f93b1e0b9a916dbf171605aef19f49d9d/Reimbursements/Requirements.mdwn) (commit 8018097) | Reimbursement requirements |
| 6 | [Karl E. Wiegers (TechTarget) – How to structure a software requirements document](https://www.techtarget.com/it-infrastructure/answer/How-to-structure-a-software-requirements-document), 19 Sep 2007 | SRS structure |
| 7 | [ISO/IEC/IEEE 29148:2018 – Requirements engineering](https://www.iso.org/standard/72089.html) | Guide for the SRS outline and for writing each requirement as a “shall” statement with an ID and a priority. ISO lists a revised edition in preparation. |
| 8 | [ISO/IEC 25010:2023 – Product quality model](https://www.iso.org/standard/78176.html) | Checklist for choosing the quality concerns in chapter 4. |
| 9 | [OMG Unified Modeling Language (UML) 2.5.1](https://www.omg.org/spec/UML/2.5.1) | Notation for the use case, activity and state diagrams in chapter 5. |

### 1.5 Overview

This SRS defines the functional and non-functional requirements, business rules, system models and data requirements for the MeraTrade Expense Claim & Approval System. Related documents include the Elicitation Plan, Product Backlog & Delivery Plan, and Validation Workbook. This SRS is the primary reference for system requirements and business rules.

## 2. Overall Description

### 2.1 Product Perspective

#### 2.1.1 Business Background

MeraTrade Distribution is a consumer goods distributor in Vietnam with approximately 400 employees across three offices: Da Nang, Ha Noi and Ho Chi Minh City. Employees incur business expenses such as transportation, accommodation, meals, client entertainment and office purchases. The company currently uses an HR system for employee and reporting-line data, accounting software for bookkeeping, and e-mail for communication.

The current expense claim process relies on Excel forms, e-mail approvals and manual Finance processing. Employees submit claims with receipt photos to their managers and provide paper receipts to Finance. Finance reviews the claims, enters approved expenses into the accounting software, records payments made outside the system and prepares monthly expense summaries manually.

#### 2.1.2 Problem Statement

The current process relies on spreadsheets, e-mail and manual work. Employees cannot track their claim status and often need to contact Finance or their manager for updates. Approval e-mails can be overlooked among other messages, making approvals slow and difficult to trace. Receipt requirements, spending limits, submission deadlines and approval rules may not be applied consistently. Duplicate receipts may also go undetected. In addition, Finance must manually re-enter approved claims into the accounting software, increasing processing time and the risk of data entry errors. This describes the initial understanding of the current process. The identified issues will be further validated through stakeholder interviews outlined in the Elicitation Plan.

#### 2.1.3 Business Objectives and Success Measures

The system aims to achieve the following business objectives:

*Table 5. Business objectives and success measures*

| Objective | Success measure |
|---|---|
| Improve status visibility | Monthly number of claim-status inquiries to Finance or managers. |
| Apply expense policies consistently | Percentage of submitted claims returned for correction at least once. |
| Improve processing time | Average calendar days from first submission to final approval and payment. |
| Strengthen financial controls | Potential duplicates identified before payment and confirmed duplicates identified after payment, reported separately. |
| Reduce Finance workload | Average active Finance time spent processing one claim and monthly accounting corrections after booking. |

The baseline values and improvement targets will be established before implementation. Actual results will be measured after the system is introduced.

### 2.2 Product Functions

The system supports six groups of functions, specified in §3.1: claim creation and submission; approval routing and decisions; return, withdrawal and resubmission; Finance review with duplicate decisions; accounting export, import results and payment recording; and claim status, history, notifications and administration.

### 2.3 User Classes and Characteristics

All users are employees and can create, submit and track their own claims. Two things add permissions (§4.2). The first is the user’s relationship to a claim: the line manager, or another assigned approver, decides on it. The second is an optional system role: Finance Officer, Finance Manager or System Administrator. An employee has at most one system role. Being an employee gives no approval or Finance functions by itself. The CFO and HR depend on the system but do not use it.

*Table 6. User classes and stakeholders*

| User class / stakeholder | Responsibilities | Usage |
|---|---|---|
| **Employee (claimant)** | Creates, submits and tracks own claims. | A few times a month. |
| **Line Manager** | Approves at Level 1. Taken from the employee’s line-manager field, not from a system role, so any employee can be a line manager. | A few times a week. |
| **Finance Manager** | Approves at Level 2 (claims above the threshold) and oversees the expense policy. | Weekly. |
| **Finance Officer** | Reviews claims and receipts, decides on potential duplicates, exports claims, records import results and payments. Does not review or record payment for their own claim, and does not review a claim they approved. | Daily; main user. |
| **System Administrator (IT)** | Maintains categories, settings, employees and departments. The role gives no access to other users’ claims and no Finance permissions (§4.2). | When data or policy changes. |
| **CFO** | Sponsors the project and oversees company spending. | Stakeholder; no system use. |
| **HR** | Owns employee, department and reporting-line data in the HR system. | Stakeholder; no system use. |

The claim form must stay simple for occasional users, while the Finance screens must handle daily volume.

### 2.4 Operating Environment

The system is an internal web application accessed through desktop versions of Google Chrome and Microsoft Edge. Mobile access is outside the MVP scope. Users sign in through the company's existing Single Sign-On (SSO) service. Employee and department information is sourced from the HR system and maintained in the expense system by the System Administrator. The system sends notifications through the company's e-mail service, while expense data is transferred to the accounting software through CSV files that Finance manually exports and imports. Further interface details are provided in Chapter 6.

### 2.5 Design and Implementation Constraints

The MVP must use the company's existing SSO service and support CSV-based data exchange with the accounting software. Direct API integration with the accounting software and automatic synchronization with the HR system are excluded from the MVP. The CSV format must comply with the accounting software's import template, which is yet to be provided by Finance and IT. Payments are processed outside the system; the system only records payment information. Access must comply with the role and reporting-line rules defined in §4.2, and all monetary values must be recorded in VND. This SRS defines business and system requirements without prescribing a specific technical architecture or infrastructure.

### 2.6 Assumptions and Dependencies

The requirements are based on the assumptions and external dependencies below. Any change to these conditions may require the affected requirements or business rules to be reviewed.

#### 2.6.1 Assumptions

- The accounting system supports CSV import and processes each claim as a single unit; partial imports are not supported in the MVP.

- At least two Finance Officers are available to support independent handling of claims submitted by Finance personnel.

- Only one active Finance Manager is assigned at a time. Delegation and backup approval are outside the MVP; the absence arrangement remains open (OQ-23).

- Each employee has at most one system role. This is a design recommendation for the case study, not a confirmed company policy.

#### 2.6.2 Dependencies

- Employee, department and line-manager records must be available before UAT and maintained by the System Administrator.

- Finance must provide GL account codes, cost center codes, the accounting import template and a sample import result before the accounting export can be finalized.

- The accounting system and company email service must be available for the relevant MVP functions.

## 3. Specific Requirements

This chapter specifies the claim lifecycle, the functional requirements, two key use cases, three key screens and the business rules. Functional requirements describe what the system does; the business rules hold the policy they apply.

### 3.1 Functional Requirements

Requirements are grouped by business capability. Each has an ID, a name, a description written as “shall” statements that names the business rules it applies, and a MoSCoW priority. Values in \[brackets\] are example settings from §3.4.2; Finance sets the real values. Each requirement FR-nn has a matching user story US-nn in the Product Backlog.

#### 3.1.1 Claim Lifecycle

A claim is always in one of eight statuses (Table 7). The current approval level and current approver are fields on the claim, not statuses. Table 8 lists every allowed status change, with its actor and conditions; any other change is refused. The state diagram in §5.4 shows the same transitions.

*Table 7. Claim statuses*

| Status | Meaning |
|---|---|
| **Draft** | Being prepared by the claimant. |
| **Pending Approval** | Waiting for the current approver (Level 1 or 2). |
| **Returned** | Sent back to the claimant for correction. |
| **Finance Review** | All required approvals are done; waiting for a Finance Officer. |
| **Finance Verified** | Checked by Finance; ready for export (§3.1.2) and payment. |
| **Paid** | Payment recorded. Final. |
| **Rejected** | Closed without reimbursement. Final. |
| **Cancelled** | Closed by the claimant. Final. |

*Table 8. Claim status transitions*

| From | To | Action | Actor | Conditions | Result |
|---|---|---|---|---|---|
| Draft | Pending Approval | Submit | Claimant | No blocking issue remains, including an active approver for each required level; the claimant chose “Submit anyway” on any duplicate warning. | Route set; Level 1 approver assigned; first-submitted date set on new lines; approver e-mailed. |
| Pending Approval | Pending Approval | Approve (Level 1 of 2) | Current approver | The route needs Level 2, held by a different person. | The Level 2 approver becomes the current approver and is e-mailed. |
| Pending Approval | Finance Review | Approve (last level) | Current approver | Last required approval. If one person holds both levels, one approval completes both. | Claim listed for Finance; the history shows the level or levels approved. |
| Pending Approval | Returned | Return | Current approver | Comment entered. | Claimant e-mailed with the comment. |
| Pending Approval | Rejected | Reject | Current approver | Comment entered. | Claim closed; claimant e-mailed with the comment. |
| Pending Approval | Draft | Withdraw | Claimant | – | Earlier approvals stay in the history but no longer count. |
| Returned | Pending Approval | Resubmit | Claimant | Same as Submit. | Checks, duplicate check and route recalculated; earlier duplicate decisions no longer apply; approval restarts at Level 1. |
| Draft or Returned | Cancelled | Cancel | Claimant | – | Claim closed and kept; claims are never deleted. |
| Finance Review | Finance Verified | Verify | Finance Officer (see BR-05) | Every flagged line has a decision and none is “Confirmed duplicate”. | Export status set to Not Exported. |
| Finance Review | Returned | Return | Finance Officer (see BR-05) | Comment entered. | Claimant e-mailed with the comment. |
| Finance Review | Rejected | Reject | Finance Officer (see BR-05) | Comment entered. | Claim closed; claimant e-mailed with the comment. |
| Finance Verified | Returned | Return | Finance Officer (see BR-05) | Export status is Not Exported or Import Failed; comment entered. | Export status reset to Not Exported; claimant e-mailed. |
| Finance Verified | Paid | Record payment | Finance Officer (see BR-05) | Export status is Imported; payment date and reference entered (BR-12). | Claim Paid; export status stays Imported; claimant e-mailed. |

Every transition adds a history entry. An action sent from an outdated screen, or sent twice, is refused without changing the claim.

#### 3.1.2 Export Status

Claim status shows where a claim is in the business process. Export status is a separate field that shows whether the claim has reached the accounting software, because generating an export file and a successful accounting import are different events. It is used for Finance Verified and Paid claims. Recording an import result changes only the export status: the claim stays Finance Verified until it is paid or returned. If a file cannot be generated, an error is shown, no batch is created and no status changes.

*Table 9. Export status values*

| Export status | Meaning |
|---|---|
| **Not Exported** | No export file has been generated for the claim, or the claim was returned and verified again. |
| **Pending Import Result** | An export file with the claim has been generated and Finance has not yet recorded the accounting result. The claim cannot be exported again, returned or paid. |
| **Imported** | Finance recorded that accounting imported the claim. Payment can be recorded. The claim is not exported again. |
| **Import Failed** | Finance recorded that accounting did not import the claim. A reason is required. The claim can be corrected and exported again, or returned. |

*Table 10. Export status changes (actor: a Finance Officer)*

| From | To | Action | Condition |
|---|---|---|---|
| Not Exported or Import Failed | Pending Import Result | Generate export file | The claim is still eligible and has its accounting codes when the batch is saved. |
| Pending Import Result | Imported | Record “Imported” | Accounting imported the claim. |
| Pending Import Result | Import Failed | Record “Not imported” | Accounting did not import the claim. Reason entered. |
| Import Failed | Not Exported | Return the claim | Comment entered; the claim becomes Returned. |

Results are recorded per claim, so one batch can hold imported and not-imported claims. While Finance does not know the result, nothing is recorded and the claim stays Pending Import Result (§6.3).

#### 3.1.3 Claim Creation and Submission

*Table 11. Functional requirements - Claim creation and submission*

| ID | Requirement | Description | Priority |
|---|---|---|---|
| **FR-01** | Create and edit a claim | The system shall allow employees to create a claim with a purpose and one or more expense lines. A Draft claim can be saved without a purpose or expense lines.<br>Employees can attach one or more receipt files to any expense line. Receipts are required only when specified by BR-02 and shall be checked on submission.<br>Employees can edit a claim and add, edit or remove expense lines only when its status is Draft or Returned. | Must |
| **FR-02** | Check the claim on submit | On submission or resubmission, the system shall validate the claim against BR-01 to BR-03 and check for an active approver at each required approval level.<br>Over-limit and late expense lines require justification. Submission shall be blocked if required information, valid expense data, receipts, justifications or approvers are missing, or if an inactive category is used.<br>The system shall display all validation issues and duplicate warnings together next to the relevant fields or expense lines. | Must |
| **FR-03** | Warn about potential duplicates | On submission or resubmission, the system shall check each expense line for potential duplicates and notify the claimant if a match is found, without revealing the matched claim.<br>Once all blocking issues in FR-02 are resolved, the claimant can choose to go back and edit the claim or submit it anyway.<br>The system shall retain the duplicate flag, matched claim and line, and the claimant’s decision for approvers and Finance. | Must |

#### 3.1.4 Approval Routing and Decisions

*Table 12. Functional requirements - Approval routing and decisions*

| ID | Requirement | Description | Priority |
|---|---|---|---|
| **FR-06** | Set the approval route | On submission or resubmission, the system shall set the approval route based on the Level 2 threshold in effect, assign the Level 1 approver and apply BR-05 when an approver is also the claimant. The claim shall then move to Pending Approval.<br>If a required approval level has no active approver, submission shall be blocked and the claimant shall be advised to contact the System Administrator. | Must |
| **FR-07** | Approve, return or reject | The system shall show each approver their pending claims, including expense lines, receipts, flags, justifications and potential duplicate details.<br>Only the current approver can approve, return or reject a claim, and cannot act on their own claim. Returning or rejecting a claim requires a comment.<br>For a two-level approval route, Level 1 approval shall assign the claim to the Level 2 approver and send an e-mail notification. Approval at the final required level shall move the claim to Finance Review. | Must |

#### 3.1.5 Return, Withdrawal and Resubmission

*Table 13. Functional requirements - Return, withdrawal and resubmission*

| ID | Requirement | Description | Priority |
|---|---|---|---|
| **FR-04** | Withdraw or cancel | The system shall allow claimants to withdraw claims in Pending Approval back to Draft, or cancel claims in Draft or Returned status.<br>After withdrawal, previous approvals shall remain in the history but no longer count, and previous approvers shall no longer be able to act on the claim. Claimants can withdraw and resubmit a claim to trigger a new approval route when the current approver cannot act. | Must |
| **FR-05** | Correct and resubmit | The system shall allow claimants to review the return comment, correct and resubmit a Returned claim. On resubmission, the system shall repeat the validation, duplicate check and approval routing processes, restarting approval at Level 1.<br>Previous duplicate decisions shall no longer apply, and each existing expense line shall retain its original submission date. | Must |

#### 3.1.6 Finance Review and Duplicate Decisions

*Table 14. Functional requirements - Finance review and duplicate decisions*

| ID | Requirement | Description | Priority |
|---|---|---|---|
| **FR-08** | Finance review | The system shall allow Finance Officers to review claims in Finance Review, including the claimant, total amount and flagged expense lines. For each potential duplicate, they shall record whether it is a confirmed duplicate or not.<br>A claim can be verified only when all flagged lines have been reviewed and none is a confirmed duplicate. Otherwise, it can only be returned or rejected with a comment. Verification shall set the export status to Not Exported. Finance Verified claims can only be returned while their export status is Not Exported or Import Failed.<br>Finance Officers cannot review their own claims or claims they previously approved; another Finance Officer must handle the review. | Must |

#### 3.1.7 Accounting Export and Import-Result Recording

*Table 15. Functional requirements - Accounting export and import results*

| ID | Requirement | Description | Priority |
|---|---|---|---|
| **FR-09** | Generate an export batch | The system shall allow Finance Officers to select Finance Verified claims eligible for export and generate a CSV batch for the accounting software.<br>When saving the batch, the system shall recheck each selected claim. Ineligible claims or claims missing an accounting code shall be excluded with a reason, without changing their export status. Each included claim shall be set to Pending Import Result, and the batch shall be saved with a unique ID, creator, date and time.<br>If no selected claims remain eligible or the CSV file cannot be generated, the system shall display the reason without creating a batch or changing any claim status. | Must |
| **FR-10** | Record the import result | The system shall allow Finance Officers to view batches containing claims with Pending Import Result status and re-download batch files without creating a new batch or changing any status.<br>After checking the accounting software, Finance Officers shall record an import result for each claim as Imported or Not imported. A reason is required for Not imported. If the result is unknown, no result shall be recorded and the claim shall remain Pending Import Result.<br>Only Finance Officers can access batches and record import results. The system shall retain each result with its batch, claim, reason, user and date/time, and add it to the claim history. Previous batches and import results shall be retained. | Must |

#### 3.1.8 Payment Recording

*Table 16. Functional requirements – payment recording*

| ID | Requirement | Description | Priority |
|---|---|---|---|
| **FR-11** | Record payment | The system shall allow Finance Officers to record the payment date and reference for Finance Verified claims that meet BR-12, excluding their own claims. The claim shall then move to Paid while retaining its Imported status and link to the batch in which it was imported. The claimant shall receive an e-mail notification.<br>The system shall prevent duplicate payment actions. Finance Officers who are not the claimant can correct the payment date or reference of a Paid claim. The history shall retain the old and new values, user and date/time. | Must |

#### 3.1.9 Claim Status, History and Notifications

*Table 17. Functional requirements – claim status, history and notifications*

| ID | Requirement | Description | Priority |
|---|---|---|---|
| **FR-12** | Claim status and history | The system shall show users the claims they are allowed to access, including status, total amount and current approver. Finance Verified and Paid claims shall also display their export status and latest batch ID with its import result.<br>The system shall maintain a history of all status changes, approval and duplicate decisions, exports, import results, payments and payment corrections, including the user, date/time and relevant comments or reasons. Each export and import-result entry shall include the batch ID. | Must |
| **FR-13** | E-mail notifications | The system shall e-mail the assigned approver when a claim is assigned to them at Level 1 or Level 2, and notify the claimant by e-mail when a claim is returned, rejected or paid. Return and rejection notifications shall include the comment, while payment notifications shall include the payment date.<br>E-mails shall be sent after the action is saved. If sending fails, the action shall remain saved and the failure shall be logged for IT. The MVP shall not support automatic retries, reminders or escalations. | Must |

#### 3.1.10 Expense Claim Report and Administration

*Table 18. Functional requirements – expense claim report and administration*

| ID | Requirement | Description | Priority |
|---|---|---|---|
| **FR-14** | Expense Claim Report | The system shall allow Finance Officers and the Finance Manager to view claim amounts by department, category and expense month, and export the report as CSV.<br>Amounts shall be grouped into four claim stages: Awaiting approval or review, Finance Verified, Imported to accounting and Paid. Draft, Returned, Rejected and Cancelled claims shall be excluded. | Won’t (later) |
| **FR-15** | Maintain categories and settings | The system shall allow System Administrators to manage expense categories, including their name, GL account code, receipt threshold, expense limit and active status, as well as the submission deadline and Level 2 approval threshold.<br>Changes shall apply to claims submitted or resubmitted after the update. Deactivated categories shall not be available for new expense lines, while existing claims shall retain them during processing. Each change shall be recorded with the old and new values, user and date/time. | Must |
| **FR-16** | Maintain employees and departments | The system shall allow System Administrators to manage employee details (department, line manager, system role and active status) and department details (name, cost center code and active status). Each employee can have only one system role, and System Administrators shall not have Finance permissions.<br>Employees cannot be their own line manager, and System Administrators cannot change their own role, line manager or active status.<br>Line manager changes shall apply only to new claims. Deactivating an employee shall prevent sign-in, new claims and new approver assignments, without affecting existing claims or their export eligibility. All changes to roles, line managers, active status and cost center codes shall be recorded in the change history. | Must |

#### 3.1.11 Exception Handling (MVP)

The MVP handles the following exceptions through simple rules or manual procedures instead of additional system functions.

*Table 19. Exceptions handled in the MVP*

| Situation | Expected behavior |
|---|---|
| Line manager leaves or is unavailable for a long time | The System Administrator updates the line manager based on HR’s instruction. The claimant withdraws and resubmits the claim to trigger a new approval route. Previous approvals remain in history but no longer count. |
| Finance Manager is unavailable for a long time or leaves | The CFO assigns a replacement, and the System Administrator updates the Finance Manager role. Claimants withdraw and resubmit claims waiting for Level 2 approval. Claims above the threshold cannot be submitted until an active Finance Manager is assigned. The replacement arrangement remains to be confirmed (OQ-23). |
| Claimant leaves the company | Submitted claims continue through approval, export and payment. Draft and Returned claims cannot be resubmitted or paid through the system. Finance handles any remaining reimbursement outside the system (OQ-08). |
| Accounting does not import a claim | Finance records “Not imported” with a reason. The claim becomes Import Failed and can be exported again after the issue is resolved or returned to the claimant. |
| Incorrect import result or partial import | The MVP does not support changing recorded import results or tracking individual expense lines. Finance corrects the accounting records manually. The need for a correction function remains to be confirmed (OQ-02). |

### 3.2 Use Case Specifications

Table 20 lists the system use cases. UC-01 and UC-05 are described in detail to illustrate the main submission and accounting export flows. The remaining use cases are covered by the functional requirements and system diagrams.

*Table 20. Use cases*

| ID | Use case | Primary actor |
|---|---|---|
| **UC-01** | Submit Expense Claim (§3.2.1) | Employee |
| **UC-02** | Withdraw or Cancel Claim | Employee |
| **UC-03** | Review Claim as Approver | Line Manager, Finance Manager |
| **UC-04** | Review Claim as Finance | Finance Officer |
| **UC-05** | Export Claims to Accounting (§3.2.2) | Finance Officer |
| **UC-06** | Record Payment | Finance Officer |
| **UC-07** | View Claim Status and History | All users |
| **UC-08** | Maintain Categories and Policy Settings | System Administrator |
| **UC-09** | Maintain Employees and Departments | System Administrator |

E-mail notifications (FR-13) are sent by the system within these use cases.

#### 3.2.1 UC-01 Submit Expense Claim

*Table 21. UC-01 Submit Expense Claim*

| Element | Content |
|---|---|
| **Goal** | Submit business expenses for approval and reimbursement. |
| **Primary actor** | Employee (claimant). |
| **Preconditions** | The claimant is signed in and active. |
| **Main flow** | 1. The claimant creates a claim, enters its purpose and adds one or more expense lines, attaching receipt files where needed.<br>2. The claimant selects Submit.<br>3. The system runs the submit checks and the duplicate check, and finds no blocking issue and no potential duplicate.<br>4. The system sets the approval route and assigns the Level 1 approver.<br>5. The system sets the claim to Pending Approval, records the submission and e-mails the Level 1 approver. |
| **Alternative flows** | 3a. Blocking issues: nothing is submitted. The claimant fixes them and submits again (FR-02).<br>3b. Potential duplicate: the claimant goes back to edit or selects “Submit anyway” (FR-03).<br>4a. The claimant would be an approver: that level is re-routed (BR-05).<br>Resubmit: the claimant corrects a Returned claim and continues from step 2. Approval restarts at Level 1 (BR-08). |
| **Postconditions** | Success: the claim is Pending Approval with a current approver; the submission and first-submitted dates are recorded.<br>Not submitted: the claim stays Draft or Returned. |

#### 3.2.2 UC-05 Export Claims to Accounting

*Table 22. UC-05 Export Claims to Accounting*

| Element | Content |
|---|---|
| **Goal** | Pass verified claims to the accounting software without re-typing them, and record whether accounting accepted them. |
| **Primary actor** | Finance Officer. |
| **Preconditions** | At least one claim is Finance Verified with export status Not Exported or Import Failed. |
| **Main flow** | 1. The Finance Officer opens the export screen and selects eligible claims.<br>2. The Finance Officer selects Generate.<br>3. The system checks each claim again, saves the batch and its CSV file, and sets the included claims to Pending Import Result.<br>4. The Finance Officer downloads the file and imports it into the accounting software by hand.<br>5. The Finance Officer checks the result in the accounting software and records “Imported” for each imported claim; its export status becomes Imported. |
| **Alternative flows** | 3a. A claim is no longer eligible or lacks an accounting code: it is left out with the reason (FR-09).<br>5a. Not imported: the result is recorded with a reason. The claim becomes Import Failed and can be exported again or returned (Table 34).<br>5b. Result not known yet: nothing is recorded. The claim stays Pending Import Result (§6.3). |
| **Postconditions** | Batch saved: included claims are Pending Import Result and linked to the batch; left-out claims keep their export status.<br>Result recorded: imported claims are Imported and can be paid; claims that were not imported are Import Failed. |

### 3.3 Key Wireframes

The following low-fidelity wireframes illustrate three key screens and their main business interactions. They support the functional requirements but do not define the complete user interface. All names and values are illustrative.

#### 3.3.1 Claim Form (Employee)

The screen illustrates submission validation, receipt requirements and potential duplicate warnings.

1.  Missing required receipts block submission.

2.  Over-limit expenses require justification.

3.  Duplicate warnings allow the claimant to edit or submit anyway after blocking issues are resolved.

4.  The approval route is determined at submission.

*Figure 1. Claim form after the first Submit (Employee)*

[![Claim form after the first Submit (Employee)](../assets/wireframes/claim-form.png)](../assets/wireframes/claim-form.png)

#### 3.3.2 Approval Review (Approver)

The screen illustrates how an assigned approver reviews and decides on a claim.

1.  Only claims assigned to the current approver are available for action.

2.  The screen shows the approval route, expense lines, receipts and duplicate information.

3.  Return and Reject require a comment. Approvers do not make Finance duplicate decisions.

*Figure 2. Approval review (Approver)*

[![Approval review (Approver)](../assets/wireframes/approval-review.png)](../assets/wireframes/approval-review.png)

#### 3.3.3 Finance Review (Finance Officer)

The screen illustrates Finance review and duplicate decisions before claim verification.

1.  Finance Officers cannot review their own claims or claims they approved.

2.  Each flagged line requires a duplicate decision.

3.  Verify is available only when all flagged lines have been reviewed and none is confirmed as a duplicate.

*Figure 3. Finance review (Finance Officer)*

[![Finance review (Finance Officer)](../assets/wireframes/finance-review.png)](../assets/wireframes/finance-review.png)

### 3.4 Business Rules

Business rules hold the policy that the functional requirements apply. Each rule is written once here, and other sections refer to it by ID. The rules are proposed for confirmation by Finance; where an open question could change a rule, the rule names it.

#### 3.4.1 Rules

*Table 23. Business rules*

| ID | Name | Rule |
|---|---|---|
| **BR-01** | Claim content | A claim requires a purpose and at least one expense line for submission. A Draft can be saved without either. Each line must have an active category, a non-future expense date, a positive whole amount in VND and a description of up to \[200\] characters. Invoice identifiers are optional. Line numbers must be unique and cannot be reused within a claim. The claim total is the sum of its lines. Deactivated categories remain valid on submitted claims, but must be replaced before a Returned claim can be resubmitted. |
| **BR-02** | Receipts | Each category has a receipt threshold. An expense line above this threshold must have at least one receipt; otherwise, submission is blocked. Receipts can be attached to any line. |
| **BR-03** | Over-limit and late lines | A line above its category limit is flagged “Over limit”. A line submitted more than \[30\] days after its expense date is flagged “Late”. Both are warnings requiring justification, not submission blockers. The first-submitted date remains unchanged after withdrawal, return or resubmission. New lines receive their own first-submitted date, and changing an expense date recalculates the Late flag. |
| **BR-04** | Approval route | Level 1 is the claimant’s line manager, regardless of system role. Level 2 is the Finance Manager when the claim total exceeds \[5,000,000 VND\]. The threshold applies per claim, not across related claims (OQ-06). The route is recalculated on each submission. Employees cannot be their own line manager. An employee without a line manager cannot submit a claim; the General Director’s line-manager field holds a designated approver (OQ-01). |
| **BR-05** | Separation of duties | No one can approve, return or reject their own claim. If an approver is also the claimant, that approval level is assigned to the claimant’s line manager. If both approval levels are assigned to the same person, one approval completes both (OQ-01). Approvers must be active employees. Finance Officers cannot review, decide duplicates, verify, return or reject their own claims or claims they approved; another Finance Officer must handle them. Any Finance Officer can export claims and record import results, including their own claims. Finance Officers cannot record or correct payment for their own claims. Stricter controls for export and import remain to be confirmed (OQ-19). |
| **BR-06** | Comments | Returning or rejecting a claim requires a comment. The claimant can view it in the claim history and notification e-mail. |
| **BR-07** | Edit, withdraw and cancel | Only the claimant can edit a claim, and only when it is Draft or Returned. Withdrawing a Pending Approval claim moves it back to Draft; previous approvals remain in history but no longer count. Draft and Returned claims can be cancelled. Claims cannot be deleted. |
| **BR-08** | Resubmission | Resubmission restarts approval at Level 1, regardless of who returned the claim or what was changed. Validation, duplicate checks and approval routing are recalculated. Previous duplicate decisions no longer apply but remain in history. |
| **BR-09** | Policy timing | The settings in effect at submission or resubmission apply to the claim, including category status, receipt threshold, expense limit, submission deadline and Level 2 threshold. Later setting changes do not affect submitted claims unless they are resubmitted. |
| **BR-10** | Potential duplicates | On submission or resubmission, each line is checked against other lines in the same claim and claims in any status except Rejected or Cancelled. A match is flagged as a potential duplicate, not proof of duplication. Two checks apply: (A) matching seller tax code, invoice symbol and invoice number when all three are provided; (B) matching claimant, expense date, category and amount. Check A applies across all claimants, while Check B applies to the same claimant. The claimant is only notified that a match exists. Approvers can see the matched line summary, including claim ID, claimant, expense date, category, amount and status. Finance Officers decide whether each flagged line is a confirmed duplicate. Only a confirmed duplicate blocks verification. Decisions are cleared on resubmission but remain in history. One match is stored per line. The checks detect exact matches only; receipts still need to be reviewed. Matching fields require Finance confirmation (OQ-04). |
| **BR-11** | Export eligibility | Only Finance Verified claims with export status Not Exported or Import Failed can be exported. Eligibility and accounting codes are checked again when the batch is saved. Claims with Pending Import Result or Imported status cannot be exported again. Claims can still be exported after the claimant leaves the company. |
| **BR-12** | Payment | Payment can be recorded only for claims with export status Imported. The payment date and reference are required. The system records payment information but does not transfer money. Incorrect payment details can be corrected, with old and new values retained in the history. |

#### 3.4.2 Illustrative Policy Settings

The values below are examples used by the wireframes and the test data. They are not company policy or real accounting codes.

*Table 24. Illustrative expense categories*

| Category | GL account code | Receipt needed above (VND) | Limit per line (VND) |
|---|---|---|---|
| Taxi and local transport | 6418 | 200,000 | No limit |
| Hotel | 6418 | 0 (always) | 1,500,000 |
| Meals while travelling | 6418 | 200,000 | 500,000 |
| Client entertainment | 6428 | 0 (always) | 3,000,000 |
| Office supplies | 6428 | 200,000 | 1,000,000 |
| Training fees | (not set) | 0 (always) | No limit |

*Table 25. Illustrative global settings*

| Setting | Illustrative value |
|---|---|
| Submission deadline | 30 days after the expense date |
| Level 2 threshold | Claim total above 5,000,000 VND |

## 4. Non-Functional Requirements

This chapter defines the quality requirements. ISO/IEC 25010:2023 was used as a checklist to choose the relevant quality concerns; this is not a claim of conformance. Each requirement has a priority and any open point. How each one will be checked is planned in Table 37. None has been tested.

### 4.1 Performance Efficiency Requirements

*Table 26. Performance requirements*

| ID | Quality concern | Requirement | Priority |
|---|---|---|---|
| **NFR-07** | Performance (response time) | The My Claims, approval, Finance and export lists and the claim details shall open within \[3 seconds\] under normal office use. | Should |

### 4.2 Security Requirements

*Table 27. Security requirements*

| ID | Quality concern | Requirement | Priority |
|---|---|---|---|
| **NFR-01** | Security (access control) | The system shall enforce the permissions in Table 28 and Table 29 for viewing claims and performing actions. Other actions shall be refused, including requests sent outside the screens. Each user shall see only the menus and actions that their permissions allow. | Must |
| **NFR-02** | Security (sign-in) | Users shall sign in with their company account through single sign-on (SSO). | Must |

Permissions are cumulative. All users have claimant permissions for their own claims. Assigned approvers receive additional permissions for claims assigned to them, regardless of their system role. A system role adds the permissions defined in Table 29. The system shall enforce these permissions for both screen actions and direct application requests.

Separation of duties and restrictions on self-approval, Finance review and payment are defined in BR-05 and the relevant functional requirements. The System Administrator has no access to claims or Finance functions.

### 4.3 Data Integrity and Retention Requirements

*Table 30. Data integrity and retention requirements*

| ID | Quality concern | Requirement | Priority |
|---|---|---|---|
| **NFR-03** | Integrity (history) | No role, including the System Administrator, shall be able to edit or delete claim history entries or change history entries. | Must |
| **NFR-04** | Data consistency | Before saving a status-changing action, the system shall check the claim’s current status and refuse an outdated or repeated action without changes, for example a decision on a claim that was withdrawn after the approver opened it. Status changes, history entries and batch records shall be saved together or not at all. If two Finance Officers export the same claim at the same moment, the claim shall be saved in one batch only.<br>Simultaneous edits of the same Draft or Returned claim are not version-checked in the MVP (future scope). | Must |
| **NFR-08** | Retention | Claims, receipt files and history shall be kept for the period required by MeraTrade’s accounting-record policy. The period, and whether paper receipts are still kept, are confirmed before go-live (go-live checklist). | Must |

The change history covers the data that drives approval routing and accounting: an employee’s system role, line manager and active flag; categories with their limits and receipt thresholds; GL and cost center codes; the submission deadline and the Level 2 threshold. Each entry shows who made the change, when, and the old and new value, so that a changed reporting line or threshold can be explained later (FR-15, FR-16).

### 4.4 Input Constraints, User Interaction and Browser Support

*Table 31. Input, interaction and browser requirements*

| ID | Quality concern | Requirement | Priority |
|---|---|---|---|
| **NFR-05** | Input (attachments) | Receipt files shall be PDF, JPG or PNG, up to \[10 MB\] each. | Must |
| **NFR-06** | Interaction and compatibility | Validation messages shall appear next to the field or line and say how to fix the issue. Current desktop versions of Chrome and Edge shall be supported; there is no mobile layout in the MVP. | Should |

## 5. System Models and Diagrams

This chapter gives four views of the system: its boundary, its actors and use cases, the end-to-end flow and the claim lifecycle. The data model is in §7.1. The use case, activity and state diagrams use UML notation (Table 4). All diagrams are delivered as editable draw.io files; the figures are exported from those files.

### 5.1 System Context and Boundary

Figure 4 shows what is inside the MVP and what it exchanges with users and other systems. Solid lines are exchanges made by the system. Dashed lines are steps a person performs, such as importing the CSV file or recording a payment made elsewhere. The accounting software, the HR system and the payment channel are not connected to the system.

[![System context](../assets/diagrams/system-context.png)](../assets/diagrams/system-context.png)

*Figure 4. System context*

### 5.2 Use Case Diagram

Figure 5 shows the nine use cases in Table 20. Every user is an employee, so the other actors inherit the Employee use cases and can submit, withdraw and track their own claims (UC-01, UC-02 and UC-07). Line Manager is not a system role; it comes from the reporting line. Finance Officer, Finance Manager and System Administrator are system roles. Detailed permissions are in Table 28 and Table 29. The accounting software is not an actor because Finance imports the file by hand.

[![Use case diagram](../assets/diagrams/use-case-diagram.png)](../assets/diagrams/use-case-diagram.png)

*Figure 5. Use case diagram*

### 5.3 Activity Diagram

Figure 6 shows the main flow from claim to payment, with one partition (swimlane) for each role and one for the system. The submit checks find every blocking issue first; the duplicate confirmation comes only when none is left. After each approval the system decides whether it was the last level: if not, it assigns the Level 2 approver and e-mails them (step 6); if so, the claim goes to Finance Review (Table 8). The connector R leads back to step 1 for correction, and the status names in italics show the claim or export status after a step. Withdrawal and cancellation are shown in the state diagram (§5.4).

[![Activity diagram: from claim to payment](../assets/diagrams/activity-diagram.png)](../assets/diagrams/activity-diagram.png)

*Figure 6. Activity diagram: from claim to payment*

### 5.4 State Diagram

Figure 7 shows the eight claim statuses and the transitions in Table 8. Conditions are written in square brackets. Rejected, Cancelled and Paid are final.

[![Claim status state diagram](../assets/diagrams/claim-state-diagram.png)](../assets/diagrams/claim-state-diagram.png)

*Figure 7. Claim status state diagram*

## 6. External Interface Specifications

The MVP passes expense data to the accounting software as CSV files. A Finance Officer downloads each file and imports it by hand; there is no API integration. The system also uses the company sign-in and e-mail services, and HR data are entered by hand. The file layout, the GL and cost center mapping and any VAT columns in this chapter are working assumptions until Finance provides the accounting import template (OQ-02).

### 6.1 Accounting CSV Export

*Table 32. Accounting export file*

| Item | Description |
|---|---|
| **Direction** | Expense system → CSV file → accounting software, imported by a Finance Officer. |
| **Trigger** | A Finance Officer generates an export batch. |
| **Content** | One row per expense line of each included claim; the columns are in §6.2. |
| **File format** | UTF-8, comma-separated, one header row. |
| **File name** | The batch ID, for example EXP-20261014-01.csv. |
| **Storage** | The file is stored with the batch and can be downloaded again (FR-10). |
| **Identification** | Each row carries the batch ID, the claim ID and the line number. |

### 6.2 Accounting Field Mapping and Validation

The export file shall provide the information required by Finance and the accounting system. The proposed business-level mapping is shown below. Exact column names, formats and mandatory fields remain subject to confirmation against the accounting import template.

*Table 33. Accounting field mapping (assumed)*

| Information | Source | Notes |
|---|---|---|
| Batch and claim references | System-generated batch ID and claim ID | Used to identify and trace exported records. |
| Employee information | Claimant's employee record | Cannot be missing. |
| Expense details | Claim lines | Includes expense date, amount, description and invoice identifiers where available. |
| Accounting codes | Expense category and department | GL account and cost center codes must be available before export. |
| Approval information | Claim approval history | Provides the final approval reference where required. |
| Finance verification | Finance review history | Identifies the Finance Officer who verified the claim, if required by accounting. |

Claims with missing required accounting codes shall be excluded from the export batch with a reason (FR-09). Other field validation rules and the final CSV structure shall be confirmed with Finance and IT before implementation.

### 6.3 Import Result Recording and Error Handling

Finance imports the file and checks the result in the accounting software. A Finance Officer records it for each claim. Nothing is recorded automatically, and the claim stays Finance Verified in every case.

*Table 34. Import outcomes and Finance actions*

| What Finance finds in the accounting software | What Finance records | Export status | What is allowed next |
|---|---|---|---|
| Accounting imported the claim. | Imported | Imported | Record payment. No new export or return. |
| Accounting did not import the claim: it was rejected, or the file was never imported. | Not imported, with the reason | Import Failed | Fix the cause if needed and export again in a new batch, or return the claim. No payment. |
| The result is not known yet. | Nothing | Pending Import Result | No new export, return or payment. The batch stays in the list of batches that need a result. |

**Why a claim is exported again only after Import Failed.** A second export of a claim that accounting already holds could book the same expense twice. The design assumes that the accounting software accepts or rejects a claim as a whole (§2.6.1). If Finance finds that only part of a claim was booked, it corrects the entry in the accounting software first and then records the result. How the software really behaves is to be confirmed with Finance and IT (OQ-02).

**Batch traceability.** Each claim keeps a link to every batch it was in, with the recorded result and reason (Export Batch Claim, §7.2). The claim details show the latest batch ID and result, so a Paid claim shows the batch in which it was recorded as Imported. Earlier batches appear in the claim history.

### 6.4 Other External Interfaces (Business Level)

*Table 35. Other external interfaces*

| External system | Information exchanged | Trigger | In the MVP |
|---|---|---|---|
| **HR system** | Employee IDs, names, e-mail addresses, departments and line managers | The System Administrator enters changes. | Entered by hand; no automatic sync. How HR reports changes is open. |
| **Company e-mail service** | Claim ID and link; return or rejection comment; payment date | A claim is assigned, returned, rejected or paid. | Outgoing only. Sent after the action is saved; failures are logged; no retry. |
| **Company sign-in service (SSO)** | User identity at sign-in | Each sign-in | Roles and active status stay in the expense system. Checked by IT outside UAT. |
| **Payment channel** | Payment date and reference, typed in by Finance | Finance records a payment. | No connection; payment is made outside the system. The channel is open. |

## 7. Data Requirements

This chapter defines the logical data that the business rules and interfaces need. It does not prescribe a physical database design.

### 7.1 Logical ERD

Figure 8 shows the main entities, keys and relationships in crow’s-foot notation. A Draft claim may have no expense lines yet. Policy Setting is a single system-wide record with no relationship to other entities. An employee’s system role is optional. First-submitted date belongs to the expense line, because a line added to a returned claim gets its own date (BR-03). Change Log Entry holds the change history of settings and employee data.

[![Logical entity-relationship diagram](../assets/diagrams/logical-erd.png)](../assets/diagrams/logical-erd.png)

*Figure 8. Logical entity-relationship diagram*

### 7.2 Key Entities

Table 36 lists each entity of Figure 8 with its main data. Field formats and allowed values are defined once.

*Table 36. Key entities*

| Entity | Key | Main data |
|---|---|---|
| **Department** | Department ID | Name, cost center code, active flag. |
| **Employee** | Employee ID | Name, e-mail, department, line manager, system role (optional), active flag. |
| **Expense Category** | Category ID | Name, GL account code, receipt threshold, limit per line, active flag. |
| **Expense Claim** | Claim ID | Claimant, department at submission, purpose, total, claim status, approval route, current level and approver, export status, payment date and reference. |
| **Expense Line** | Claim ID + line number | Category, expense date, amount, description, invoice identifiers, first-submitted date, flags, justification, matched line, duplicate decision. |
| **Attachment** | Attachment ID | Expense line, file name, type, size, stored file. |
| **Claim History Entry** | Entry ID | Claim, action, from and to status, approval level, user, date and time, comment or reason. |
| **Export Batch** | Batch ID | Created by, created at, file name, stored CSV file. |
| **Export Batch Claim** | Batch ID + Claim ID | Import result, reason, recorded by and at. |
| **Policy Setting** | Setting ID (one record only) | Submission deadline, Level 2 threshold. |
| **Change Log Entry** | Entry ID | Changed record and field, old value, new value, changed by, date and time. |

If OQ-02 decides that the export must use the cost center code at submission, Expense Claim needs a new field, “cost center code at submission”, and the CostCenter row in Table 33 must read it.

### 7.3 Data Validation and Business Constraints

- Claim IDs and batch IDs are unique. Line numbers are unique within a claim and are not reused.

- The claim total always equals the sum of its line amounts.

- A claim is in at most one batch whose result has not been recorded.

- Claim history entries and change history entries are only added; they are never changed or deleted.

- Every reference to a category, employee, department or batch must point to an existing record.

- An employee cannot be their own line manager.

## 8. Testing Requirements

### 8.1 Verification Approach

The requirements will be checked by UAT and by technical tests. The Validation Workbook holds the UAT overview, the traceability matrix, the test cases and the test data. UAT works through the screens only; technical tests are run by IT/QA and reported separately. No test has been run; this chapter describes the plan.

*Table 37. Planned checks*

| Check | Who | What it covers |
|---|---|---|
| **UAT** | Claimants, approvers and Finance, with test data | The MVP flows in FR-01 to FR-16, without FR-14; what users see of permissions and history protection; messages; attachment rules. |
| **Technical tests** | IT/QA, in a test environment | Requests sent outside the screens, including batch and import-result requests by users who are not Finance Officers; SSO; protection of the stored history; simultaneous requests and all-or-nothing saving, including concurrent export; forced failures of file generation and e-mail sending; browser support; response time. |
| **Waiting for confirmation** | – | The real CSV template and how the accounting software reports results (OQ-02); the response-time target, confirmed with IT before performance testing; the retention period, confirmed before go-live. |

### 8.2 Test Limitations

- **Accounting interface:** export tests use the assumed mapping in Table 33, not the real import template. They must be repeated when OQ-02 is answered.

- **Example values:** the bracketed settings are examples. Tests that use them must be reviewed when OQ-05 and OQ-06 are answered.

- **Response time:** IT confirms the \[3 seconds\] target in NFR-07, and where and how it is measured, before performance testing starts.

## 9. Appendix

### Appendix A: Decision Log

This log keeps the decisions that involve a real trade-off. Each one is a proposal with its business reason; the last column names who confirms it and the related open question. Smaller choices are recorded in the business rules.

*Table 38. Decision log*

| Topic | Decision | Business reason | Alternatives considered | To confirm with |
|---|---|---|---|---|
| **Solution approach** | Fit-gap one or two existing expense products first. Build a custom web app only if a Must requirement cannot be met. | A product gives a faster start with a proven workflow. The requirements stay the same for both options. | Improve Excel and e-mail: most pain points stay. Custom build first: highest cost and longest delivery. | CFO, IT (OQ-10) |
| **Claim status and export status** | Two separate fields. Payment only when the export status is Imported. | Generating a file does not mean that accounting holds the claim. Two fields stop Finance from paying a claim that was never booked. | One status list that includes “Exported”. | Finance Manager (OQ-03) |
| **Accounting interface** | A CSV file that Finance imports by hand. The result is recorded per claim as Imported or Not imported. | The import template and any API are not known. One file can hold claims that fail, so the result is kept per claim. Two values are enough because every failure leads to the same next step. | API integration; one result for the whole batch; separate failure types; results per expense line. | Finance Officers, IT (OQ-02) |
| **Potential duplicates** | Warn the claimant, never block. A Finance Officer confirms or clears each flagged line. | Matching details do not prove a duplicate. A warning catches mistakes early and leaves the decision with Finance. | Block the claim; flag silently for Finance only. | Finance Officers (OQ-04) |
| **Resubmission** | Every resubmitted claim restarts at Level 1. | A returned claim can be changed in every field, so earlier approvals no longer cover it. One rule is simple to explain and test. | Send the claim back to the level that returned it; choose the route by what was changed. | Line managers, Finance Manager (OQ-07) |
| **Separation of duties** | Restrict by risk: no approval, Finance review or payment recording on one’s own claim, and an approver does not review the same claim as Finance. Export and import results are not restricted. | An independent check matters where a decision is made or money is paid. Export and import results only record facts, and a restriction there would stop one officer from finishing a batch. | Restrict every Finance action on own claims; no restriction beyond approval. | CFO, Finance Manager (OQ-19) |
| **Roles and permissions** | Employee permissions for everyone, approver permissions by assignment and at most one system role. The System Administrator has no Finance permissions and cannot change their own record. | A line manager can be any employee, and the person who maintains approver data should not also handle money. | Permissions by system role only; several system roles for one person. | CFO, IT (OQ-19) |
| **Same person at both levels** | One approval completes both levels. | Level 2 exists so that a second person sees large claims. When the route gives both levels to one person, a second approval adds no check. | Send Level 2 to that person’s line manager; name a deputy. | CFO (OQ-01) |
| **Approver cannot act** | No delegation in the MVP. The employee data is updated and the claimant withdraws and resubmits the claim, so Withdraw is a Must. | It moves a waiting claim with functions the MVP already has. | Out-of-office delegation; automatic re-routing; reassignment by the System Administrator. | CFO, Finance Manager (OQ-23) |
| **Expense Claim Report** | Not in the MVP. | The claim-to-payment flow works without it, and Finance has not yet confirmed which figures it needs. | A basic report in the first release. | Finance Manager (OQ-11) |

### Appendix B: Open Questions

No stakeholder has answered these questions yet. The Elicitation Plan shows how they will be asked. Until then the SRS applies the rules in §3.4 and the decisions in Appendix A. The last column proposes when an answer is needed: Baseline means before this SRS is approved as the requirements baseline; Build means before the named function or data is designed and built.

Question IDs are not consecutive because related questions were merged.

*Table 39. Open questions*

| ID | Question | Ask | Status | Needed before |
|---|---|---|---|---|
| **OQ-01** | Who approves claims submitted by senior managers, especially the General Director who has no line manager? Can one person approve both levels when assigned to both? | CFO, Finance Manager | Open | Baseline |
| **OQ-02** | What CSV format, fields and accounting codes does the accounting software require? How are imports processed and reported, including partial imports and corrections to incorrect results? Which cost center code should be used if it changes after submission? | Finance Officers, Finance Manager, IT | Open | Baseline |
| **OQ-03** | When and how does Finance process payments: through the accounting software or internet banking, and before or after booking? | Finance Manager | Open | Build (FR-11) |
| **OQ-04** | Which invoice fields identify duplicates, and what fields should be used for fallback matching? Should Draft and Returned claims be included? How should multiple matches and potential false positives be handled? | Finance Officers | Open | Build (BR-10, data model) |
| **OQ-05** | Are expense limits, receipt thresholds and submission deadlines defined in company policy? Should over-limit or late claims be blocked, and how should late submissions be calculated? | Finance Manager | Open | Build (BR-02, BR-03) |
| **OQ-06** | Is the Level 2 approval threshold applied per claim or across related claims, such as expenses from one business trip? | Finance Manager, line managers | Open | Build (BR-04) |
| **OQ-07** | When a returned claim is resubmitted, should approval restart at Level 1, or go back to the level that returned it? | Line managers, Finance Manager | Open | Build (BR-08) |
| **OQ-08** | Who maintains employee and line-manager information, how does HR report changes, and how should claims be handled when an employee leaves? | HR, Finance Manager | Open | Baseline |
| **OQ-10** | Is a commercial expense management product acceptable in terms of cost, data hosting and IT approval? | CFO, IT | Open | Build-or-buy decision |
| **OQ-11** | Are the problems and success measures in §2.1.2 accurate? What targets and monthly reporting figures does Finance require for the future Expense Claim Report? | Employees, Finance Officers, Finance Manager | Open | Setting targets; not blocking |
| **OQ-14** | Should changes to categories, limits, receipt thresholds and approval settings affect existing claims or only claims submitted or resubmitted afterwards? Can a Returned claim retain a deactivated category? | Finance Manager | Open | Build (BR-09, FR-15) |
| **OQ-19** | Are the separation-of-duties rules in BR-05 appropriate? Should Finance Officers be restricted from exporting or recording import results for their own claims? Can employees hold multiple system roles, and can System Administrators act as approvers? | CFO, Finance Manager, IT | Open | Baseline |
| **OQ-23** | Who covers Level 2 when the Finance Manager is absent, and after how many days? Is updating the role and resubmitting waiting claims acceptable, or is a backup approver needed? | CFO, Finance Manager | Open | Baseline |
