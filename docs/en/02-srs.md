# MeraTrade - 02 Software Requirements Specification (SRS)

What the system must do, and which rules it follows.

|  |  |
| --- | --- |
| **Business Analyst** | Pham Huong |
| **Version** | 1.0, 30/09/2026 |
| **Product** | Internal web system of MeraTrade Distribution, used on a computer |
| **Readers** | Development team, QA, Finance Manager |
| **Content** | 8 business rules, 13 functional requirements, 6 non-functional requirements |
| **Status** | Waiting for the points in [Appendix B](#appendix-b-points-to-confirm) to be confirmed. Values in [square brackets] are proposals. |

## 1. Introduction

### 1.1 Purpose

This document describes the requirements for the claim management system (a claim is a request for reimbursement of business expenses), from submission by the employee to the recorded payment. The development team uses it to build the system, QA uses it to write tests, and the Finance Manager uses it to confirm the rules.

### 1.2 Scope

| In scope | Out of scope |
| --- | --- |
| • Create, submit, withdraw, edit, and resubmit claims with receipts<br>• Policy checks and duplicate warnings on submission<br>• One or two approval levels, based on the total<br>• Finance review, CSV export, import results, and payment recording<br>• Status, history, and email notifications<br>• Management of the expense policy, approval threshold, and line managers | • Bank transfers, tax calculation<br>• Cash advances, corporate cards, foreign currencies<br>• Reading receipts with OCR, mobile app<br>• Later phase: expense reports<br>• Later phase: delegation of approval and reminders<br>• Later phase: API integration with accounting and HR |

### 1.3 Terms and Abbreviations

#### Abbreviations

| Abbreviation | Explanation |
| --- | --- |
| **API** | Application Programming Interface - a way for two systems to exchange data automatically. |
| **CSV** | Comma-Separated Values - a table-like data file, used to pass claims to the accounting software. |
| **ERD** | Entity Relationship Diagram - a diagram of the relationships between data tables. |
| **OCR** | Optical Character Recognition - automatic reading of text from a photo of a receipt. |
| **RTM** | Requirements Traceability Matrix - a table that traces business requirements to test cases. |
| **SSO** | Single Sign-On - signing in with the company account, without a separate account. |
| **UAT** | User Acceptance Testing - users test the system to confirm that it meets the requirements. |

#### Terms

| Term | Meaning in this document |
| --- | --- |
| **Expense line** | One expense in a claim, with a category, expense date, amount, description, and receipt. |
| **Level 1, Level 2** | The two approval levels: line manager and Finance Manager. |
| **Over limit, Late** | Flags for a line that is over the limit or submitted late. It can still be submitted with a justification. |
| **Potential duplicate** | Flag for a line that looks like an expense already claimed. The Finance Officer must decide before verifying the claim. |
| **Verify** | The Finance Officer confirms that the claim is valid and ready to export to accounting. |
| **Export status** | Shows whether the accounting software has accepted the claim. |
| **Record payment** | Record a transfer that was made outside the system. |

### 1.4 Document Conventions

- **Identifiers:** BRQ-xx (business requirement), BR-xx (business rule), FR-xx (functional requirement), NFR-xx (non-functional requirement), US-xx (user story), TC-xx (test case).
- **Priority:** MoSCoW. Must is mandatory. Should is important, but the flow still works without it.
- **Proposed values:** values in [square brackets] are proposals to be confirmed.
- **Money and dates:** amounts are in VND. Dates are written as day/month/year, for example 15/10/2026.

## 2. System Overview

### 2.1 Background, Goals, and Business Requirements

MeraTrade sales staff pay business travel expenses themselves, then submit a claim to be reimbursed. Claims are now processed through Excel, email, and paper receipts, so it is hard to see where a claim is, Finance has to retype each expense, and one expense can be paid twice. This system is the shared place to process claims, from submission by the employee to the payment recorded by Finance. It uses employee data from HR and the company's existing SSO and email, and it exports reviewed claims to the accounting software ([section 5.4](#54-external-systems)).

The goals of the system are to apply the expense policy consistently, approve faster, prevent duplicate payments, reduce data entry for Finance, and let employees track their claims. The business requirements below make these goals specific.

| ID | Business requirement |
| --- | --- |
| **BRQ-01** | Every claim is checked against the same set of rules on submission. |
| **BRQ-02** | Each claim goes to the right approver automatically, based on reporting lines and the amount threshold. |
| **BRQ-03** | Duplicate expenses are found before payment. Only booked claims are paid. |
| **BRQ-04** | Approved claims are passed to accounting without retyping. |
| **BRQ-05** | Employees can see where their claim is and who is handling it. |

### 2.2 To-Be Process

![To-Be process: from submission to the recorded payment](../../assets/en/to-be-process.png)

*Figure 1. To-Be process: from submission to the recorded payment.*

The current process and the before-and-after comparison are in [Case Study section 3](01-case-study.md#3-process).

### 2.3 Use Cases

![Use case diagram](../../assets/en/use-case.png)

*Figure 2. Use case diagram. Assigning approvers (FR-04) and sending emails (FR-12) are done by the system itself, so they are not shown as use cases.*

#### Use Case Specification: Create and Submit a Claim

This use case covers three user stories, US-01, US-02, and US-03, so it is specified here to show the whole flow. For the other use cases, see the acceptance criteria in [document 03 User Stories and Acceptance Criteria](03-user-stories.md).

|  |  |
| --- | --- |
| **Actor** | Employee |
| **Goal** | Submit a complete claim and send it to the right approver. |
| **Precondition** | The employee has signed in with the company account. |
| **Main flow** | 1. The employee enters the purpose and the expense lines and attaches receipts. The claim can be saved as a draft.<br>2. The system shows the total and the approval levels.<br>3. The employee selects Submit.<br>4. The system checks the information, receipts, limits, deadline, and the employee's line manager.<br>5. The system checks for potential duplicates.<br>6. The system determines the approval levels: the line manager approves Level 1; a claim with a total above [5,000,000 VND] also needs the Finance Manager at Level 2.<br>7. The system moves the claim to Pending Approval, saves the history, and emails the Level 1 approver. |
| **Alternative flows** | 4a. A line is over the limit, or the expense date is more than [30] days ago: the system flags it Over limit or Late and asks for a justification. The employee enters it and returns to step 3.<br>5a. There is a potential duplicate and the employee selects “Go back and edit”: the claim is not submitted; return to step 1.<br>5b. There is a potential duplicate and the employee selects “Submit anyway”: the line is flagged Potential duplicate; continue with step 6.<br>6a. The approver of a level is also the claimant: that level goes to their line manager. A person who holds both levels approves only once. |
| **Exceptions** | 4b. Data is missing or invalid, or a line above the receipt threshold has no receipt: the claim is not submitted. The system shows all errors at the same time, next to the lines they concern. Return to step 1.<br>4c. The employee has no active line manager: the claim is not submitted. The system tells the employee to contact the System Administrator. |
| **Postcondition** | Success: the claim is in Pending Approval and waits for Level 1.<br>Failure: the claim stays in Draft and has not reached an approver. |

### 2.4 Actors and Permissions

| Actor | Can | Cannot |
| --- | --- | --- |
| **Employee** | Create, submit, withdraw, edit, cancel, and view their own claims | Edit a submitted claim |
| **Line Manager** | Approve, return, and reject the team's claims at Level 1 | Approve their own claim |
| **Finance Manager** | Approve, return, and reject claims above the threshold at Level 2 | Approve their own claim |
| **Finance Officer** | Review claims, export files, record import results and payments | Review their own claim or record its payment; review a claim they approved |
| **System Administrator** | Manage expense categories, limits, the deadline, thresholds, employees, and line managers | View other people's claims or act as Finance |
| **System** | Check claims, assign approvers, change statuses, send emails, save the history | – |

Every user is an employee, so everyone can submit claims and view their own. Approvers can also view the claims assigned to them. Finance Officers can also view fully approved claims.

### 2.5 Assumptions, Constraints, and Dependencies

#### Assumptions

- The accounting software can import a CSV file and accepts or refuses a claim as a whole.
- Finance makes the transfer outside the system, after the claim is booked.
- There are at least two Finance Officers, so that one can handle the other's claims.

#### Constraints

- The system runs as a desktop web application; there is no mobile app.
- Data goes to accounting as a CSV file, not through an API.
- Users sign in with the company SSO and do not create separate accounts.

#### Dependencies

- Finance and IT provide the accounting import template before FR-08 and FR-09 are built.
- HR provides employee and line manager data before UAT.
- The company already has an SSO and an email service that the system can use.

## 3. Business Rules

| ID | Rule | Details |
| --- | --- | --- |
| **BR-01** | Conditions for submission | A claim must have a purpose and at least one expense line. Each line must have a category, an expense date (not in the future), an amount greater than 0, and a description. A line above the receipt threshold of its category must have a receipt. |
| **BR-02** | Over limit, late submission | A line that is over the limit of its category, or that is first submitted more than [30] days after the expense date, can still be submitted but needs a justification. |
| **BR-03** | Approval levels | Level 1 is the claimant's line manager. A claim with a total above [5,000,000 VND] also needs Level 2, the Finance Manager. A person who holds both levels approves only once. A claim cannot be submitted without an active line manager. |
| **BR-04** | Nobody handles their own claim | Nobody can approve, review, or record the payment of their own claim. If an approver is also the claimant, that level goes to their line manager. A Finance Officer also cannot review a claim they approved. |
| **BR-05** | Return and resubmission | Returning or rejecting a claim requires a comment. A resubmitted claim is checked again from the start and approved again from Level 1. |
| **BR-06** | Potential duplicates | A line is flagged Potential duplicate when it has the same seller tax code, invoice symbol, and invoice number as a line in another claim; or the same claimant, expense date, category, and amount as another line, including a line in the same claim. Other claims in Draft, Rejected, or Cancelled are ignored. The Finance Officer decides; a line with the decision Confirmed duplicate prevents the claim from being verified. |
| **BR-07** | Export to accounting | Only Finance Verified claims with complete GL account codes can be exported. A claim that is waiting for the import result or is already Imported cannot be exported again or returned. |
| **BR-08** | Payment | Payment can be recorded only for Imported claims, with a date and a reference. The system records the payment; it does not transfer money. |

Values in [square brackets] are waiting for confirmation by the Finance Manager. The receipt threshold and limit of each category are settings (FR-13); the proposed values are in [document 04 UAT, section Test Data](04-uat-test-cases.md#5-test-data).

## 4. Functional Requirements

### 4.1 List of Functional Requirements

| ID | Actor | Requirement | Priority |
| --- | --- | --- | --- |
| **FR-01** | Employee | The system shall allow employees to create a claim with a purpose and one or more expense lines, attach receipts to each line, and save it as a draft. | Must |
| **FR-02** | System | When a claim is submitted, the system shall check it against the current policy and show all errors at the same time, next to the lines they concern. | Must |
| **FR-03** | System | When a claim is submitted, the system shall warn about potential duplicate lines without showing other people's claims. The employee can go back and edit, or submit anyway. | Must |
| **FR-04** | System | The system shall determine the approval levels from the line manager and the total, then assign the claim to each approver in order. | Must |
| **FR-05** | Line Manager, Finance Manager | The system shall allow the current approver to view the claim details and approve, return, or reject the claim. | Must |
| **FR-06** | Employee | The system shall allow employees to withdraw a claim that is waiting for approval, edit and resubmit a returned claim, or cancel a claim in Draft or Returned. | Must |
| **FR-07** | Finance Officer | The system shall allow Finance Officers to decide on each potential duplicate, then verify, return, or reject the claim. | Must |
| **FR-08** | Finance Officer | The system shall allow Finance Officers to select eligible claims and export them to one CSV file for the accounting software. Claims without a GL account code are excluded, with a reason. | Must |
| **FR-09** | Finance Officer | The system shall allow Finance Officers to record the import result of each claim: Imported, or Not imported with a reason. A claim that is not exported yet or whose import failed can be returned. | Must |
| **FR-10** | Finance Officer | The system shall allow a payment to be recorded only when the export status is Imported, and shall not allow it to be recorded twice. | Must |
| **FR-11** | Authorized viewers | The system shall show the status, the person handling the claim, and the action history of each claim. | Must |
| **FR-12** | System | The system shall email approvers when it is their turn, and employees when their claim is returned, rejected, or paid. | Should |
| **FR-13** | System Administrator | The system shall allow the System Administrator to manage expense categories, limits, receipt thresholds, the submission deadline, the approval threshold, and employee data, including roles and line managers. Each change is saved in a history. | Must |

FR-12 is a Should, because the flow still works without email. Without any one of the Must requirements, claims get stuck or a control step is lost.

### 4.2 Claim Lifecycle

![Claim statuses and the actions that change them. Conditions are in square brackets](../../assets/en/claim-status.png)

*Figure 3. Claim statuses and the actions that change them. Conditions are in square brackets.*

| Claim status | Meaning | Next step |
| --- | --- | --- |
| **Draft** | The employee is preparing the claim | The employee submits or cancels it |
| **Pending Approval** | Waiting for Level 1 or Level 2 | Approve, return, or reject; the employee can withdraw it |
| **Returned** | Returned with a comment | The employee edits and resubmits it, or cancels it |
| **Finance Review** | All approval levels are complete | The Finance Officer verifies, returns, or rejects it |
| **Finance Verified** | Finance has finished the review | Export the file, record the import result, record the payment |
| **Paid** | Payment has been recorded | End |
| **Rejected** | Rejected, not reimbursed | End |
| **Cancelled** | Cancelled by the employee | End |

### 4.3 Export Status and Payment Control

When a claim is in Finance Verified, the system also tracks its export status: whether the accounting software has accepted the claim. The Record payment button is available only when the export status is Imported.

| Export status | Meaning | Record payment | What the Finance Officer does next |
| --- | --- | --- | --- |
| **Not Exported** | Not in any export file yet | Locked | Export the file, or return the claim |
| **Pending Import Result** | Exported, waiting for the result from accounting | Locked | Record the import result |
| **Import Failed** | Refused by accounting, with a recorded reason | Locked | Export again, or return the claim |
| **Imported** | Accepted by accounting | Available | Enter the date and reference |

## 5. Data and External Systems

### 5.1 ERD

![Logical ERD](../../assets/common/erd.png)

*Figure 4. Logical ERD. Line manager ID points back to the Employee table. Policy Setting stores the Level 2 threshold and the submission deadline. To keep the diagram simple, the table that stores the history of setting changes (FR-13) is not shown.*

### 5.2 Data Dictionary

The four tables below describe the fields that the system creates or calculates, the Finance decisions, and the settings managed by the System Administrator. For the fields entered on forms, see [section 6](#6-user-interface-requirements).

#### Expense Claim

| Field | Type | Required | Source | Values and meaning |
| --- | --- | --- | --- | --- |
| **Claim ID** | Text | Yes | System | Unique claim ID. Example: EC-2026-00031. |
| **Total amount** | Number | Yes | System | Sum of the lines (VND), used to decide on Level 2 (BR-03). |
| **Claim status** | List | Yes | System | 8 values in [section 4.2](#42-claim-lifecycle). The default is Draft. |
| **Approval levels** | Number | After submission | System | 1 or 2 (BR-03). |
| **Current approver** | Employee | In Pending Approval | System | The person who currently has the claim. |
| **Export status** | List | From Finance Verified | System | 4 values in [section 4.3](#43-export-status-and-payment-control). The default is Not Exported. |

#### Expense Line

| Field | Type | Required | Source | Values and meaning |
| --- | --- | --- | --- | --- |
| **First-submitted date** | Date | After submission | System | Date of the first submission, unchanged on resubmission. Used for the Late flag (BR-02). |
| **Flags** | List, multiple choice | No | System | Over limit, Late, Potential duplicate. |
| **Duplicate decision** | List | When flagged Potential duplicate | Finance Officer | Not a duplicate or Confirmed duplicate (BR-06). |

#### Expense Category

| Field | Type | Required | Source | Values and meaning |
| --- | --- | --- | --- | --- |
| **GL account code** | Text | No | System Administrator | Accounting code. If it is empty, the claim cannot be exported (BR-07). |
| **Receipt threshold** | Number | Yes | System Administrator | A receipt is required above this amount (VND, BR-01). 0 means always required. |
| **Limit per line** | Number | No | System Administrator | Limit for each line (VND, BR-02). Empty means no limit. |

#### Policy Setting

| Field | Type | Required | Source | Values and meaning |
| --- | --- | --- | --- | --- |
| **Value** | Number | Yes | System Administrator | Level 2 threshold (VND, BR-03) or submission deadline (days, BR-02). |
| **Effective from** | Date | Yes | System Administrator | Start date. Claims submitted earlier keep their approval levels (US-11). |

### 5.3 CSV File for Accounting

Each expense line is one row in the CSV file. This structure is a proposal and will be adjusted to the real import template.

| CSV column | Source | Example |
| --- | --- | --- |
| **BatchID** | Export batch ID | EXP-20261016-01 |
| **DocRef, DocLine** | Claim ID, line number | EC-2026-00031, 1 |
| **EmployeeCode** | Employee code of the claimant | E-1001 |
| **TxnDate** | Expense date | 15/10/2026 |
| **AccountCode** | GL account code of the category | 6418 |
| **CostCenter** | Cost center code of the department | CC-SDN |
| **Amount, Description** | Amount and description of the line | 150000, Taxi to customer |

### 5.4 External Systems

The system exchanges data with four external sources. API integration with accounting and HR belongs to a later phase ([section 1.2](#12-scope)).

| External system | Data exchanged | Method | Related to |
| --- | --- | --- | --- |
| **Accounting software** | Sends verified claims. Receives the import result of each claim. | The Finance Officer imports the CSV file into the accounting software, then records the result in the system. | FR-08, FR-09; [section 5.3](#53-csv-file-for-accounting) |
| **Email service** | Sends notifications to approvers and employees. | The system sends emails through the company email service. | FR-12 |
| **Company SSO** | Receives information about the signed-in user. | Users sign in with the company account. | NFR-01 |
| **HR data** | Receives employee and line manager data. | HR provides the data before UAT. The System Administrator then updates it in the system. | FR-13; [section 2.5](#25-assumptions-constraints-and-dependencies) |

## 6. User Interface Requirements

Five wireframes cover the main screens. The administration screen for FR-13 has not been drawn. A black button is the main action. A button with a dashed border is locked and shows the reason. Users without permission do not see the button.

| # | Screen | Users | Purpose | FR |
| --- | --- | --- | --- | --- |
| **1** | My Claims | Employee | View the status and history of claims | FR-06, FR-11 |
| **2** | Claim form | Employee | Create, edit, submit; see errors and warnings | FR-01–04, FR-06 |
| **3** | Approvals | Line Manager, Finance Manager | View and decide on waiting claims | FR-04, FR-05 |
| **4** | Finance review | Finance Officer | Decide on potential duplicates, verify | FR-07 |
| **5** | Export & payment | Finance Officer | Export files, record import results and payments | FR-08, FR-09, FR-10 |

### 6.1 My Claims

![My Claims: list of claims and the history of the selected claim](../../assets/common/wireframe-1-my-claims.png)

*Figure 5. My Claims: list of claims and the history of the selected claim.*

- Each claim shows its status and the person handling it (With).
- The history shows who did each action, when, and the comment. A resubmitted claim starts at Level 1.
- The Withdraw button appears only while the claim is waiting for approval.

### 6.2 Claim Form

![Claim form after the first Submit, and the duplicate warning](../../assets/common/wireframe-2-claim-form.png)

*Figure 6. Claim form after the first Submit, and the duplicate warning.*

- Errors are shown at the top of the form and on the line they concern. A claim with errors is not submitted.
- The pop-up appears only when there are no errors. The employee chooses to edit or to submit anyway.
- The Cancel claim button appears only when the claim is in Draft or Returned.

| Field | Type | Required | Conditions and behavior |
| --- | --- | --- | --- |
| **Purpose** | Text | Yes | One purpose per claim, shared by all lines. |
| **Category** | Dropdown | Yes | Determines the receipt threshold, limit, and GL account code of the line. |
| **Date** | Date | Yes | Not in the future. More than [30] days old at the first submission: the line is flagged Late. |
| **Amount** | Number | Yes | Greater than 0. Over the category limit: the line is flagged Over limit. |
| **Description** | Text | Yes | Goes into the Description column of the CSV file. |
| **Invoice** | Text (3 boxes) | No | Seller tax code, invoice symbol, and invoice number. Used to find potential duplicates (BR-06). |
| **Receipt** | File | Above the receipt threshold | PDF, JPG, or PNG, up to [10 MB]. If missing, the form shows “Receipt required”. |
| **Justification** | Text | When flagged Over limit or Late | Visible to the approvers and Finance. |
| **Total, Approval** | Calculated | – | Sum of the lines, and the approval levels: Level 1, plus Level 2 when the total is above [5,000,000 VND]. Shown before submission. |

### 6.3 Approvals

![Approvals: a Level 1 approver views a claim above the threshold](../../assets/common/wireframe-3-approvals.png)

*Figure 7. Approvals: a Level 1 approver views a claim above the threshold.*

- The screen shows the approval levels and who has the claim.
- The details of a matching line are shown for reference. Finance makes the decision.
- Return and Reject require a comment.

### 6.4 Finance Review

![Finance review: Verify is locked until the potential duplicate has a decision](../../assets/common/wireframe-4-finance-review.png)

*Figure 8. Finance review: Verify is locked until the potential duplicate has a decision.*

- Each potential duplicate needs a decision. Not a duplicate unlocks Verify; Confirmed duplicate leaves only Return and Reject.

### 6.5 Export & Payment

![Export & payment: each row is a different case; Record payment is available only for Imported claims](../../assets/common/wireframe-5-export-payment.png)

*Figure 9. Export & payment: each row is a different case; Record payment is available only for Imported claims.*

- Finance selects several claims to create one CSV file. A claim without a GL account code is excluded from the file and shows the reason.
- After a failed import, the claim is exported again or returned.

| Field | Type | Required | Conditions and behavior |
| --- | --- | --- | --- |
| **Import result** | Single choice | In Pending Import Result | Imported unlocks the payment section. Not imported moves the claim to Import Failed. |
| **Reason** | Text | When Not imported is selected | Why the accounting software refused the claim, for example “Cost center not found”. |
| **Date** | Date | When recording a payment | Transfer date. Available only when the export status is Imported. |
| **Reference** | Text | When recording a payment | Reference of the transfer, for example FT2610160001. |

## 7. Non-Functional Requirements

| ID | Group | Requirement |
| --- | --- | --- |
| **NFR-01** | Security | Users sign in with the company account (SSO). They can view and act only on claims they are authorized for, even when they open a link or send a request outside the user interface. |
| **NFR-02** | History | Nobody can edit or delete the claim history or the history of setting changes. |
| **NFR-03** | Data consistency | Actions from an outdated screen, or sent twice, shall be refused and shall not change the claim. |
| **NFR-04** | Performance | The claim list and claim details open within [3 seconds] on the office network. |
| **NFR-05** | Files and browsers | Receipts are PDF, JPG, or PNG, up to [10 MB] per file. The system runs on Chrome and Edge. |
| **NFR-06** | Retention | Claims, receipts, and history are kept according to the retention rules for accounting documents. |

## Appendix A. Requirements Traceability Matrix (RTM)

Each functional requirement is linked to its business requirement (BRQ), business rules (BR), user story, screen, and test cases. The business requirements are in [section 2.1](#21-background-goals-and-business-requirements), the user stories in [document 03](03-user-stories.md), and the test cases in [document 04](04-uat-test-cases.md).

| Business requirement | FR | Requirement | Business rule | User story | Screen | Test case |
| --- | --- | --- | --- | --- | --- | --- |
| BRQ-01 | FR-01 | Create a claim | BR-01 | US-01 | Claim form | TC-01, TC-04 |
| BRQ-01 | FR-02 | Check the claim on submission | BR-01, BR-02 | US-01 | Claim form | TC-01, TC-04, TC-05 |
| BRQ-03 | FR-03 | Warn about potential duplicates | BR-06 | US-02 | Claim form | TC-06, TC-07 |
| BRQ-02 | FR-04 | Assign approvers | BR-03, BR-04 | US-03 | Claim form, Approvals | TC-01, TC-02, TC-03, TC-10, TC-14, TC-17 |
| BRQ-02 | FR-05 | Approve, return, reject | BR-04, BR-05 | US-04 | Approvals | TC-01, TC-02, TC-03, TC-05, TC-06, TC-08, TC-14 |
| BRQ-01 | FR-06 | Withdraw, edit, resubmit, cancel | BR-05 | US-05 | My Claims, Claim form | TC-08, TC-09 |
| BRQ-03 | FR-07 | Finance review | BR-04, BR-05, BR-06 | US-07 | Finance review | TC-01, TC-06, TC-07, TC-15 |
| BRQ-04 | FR-08 | Export the CSV file | BR-07 | US-08 | Export & payment | TC-01, TC-11, TC-12 |
| BRQ-03, BRQ-04 | FR-09 | Record the import result | BR-07 | US-08 | Export & payment | TC-01, TC-12 |
| BRQ-03 | FR-10 | Record the payment | BR-04, BR-08 | US-09 | Export & payment | TC-01, TC-12, TC-13, TC-15 |
| BRQ-05 | FR-11 | Status and history | – | US-06 | My Claims | TC-16 |
| BRQ-02, BRQ-05 | FR-12 | Email notifications | BR-05 | US-10 | – | TC-01, TC-03, TC-06, TC-08 |
| BRQ-01, BRQ-02 | FR-13 | Manage policy and approvers | BR-01, BR-02, BR-03 | US-11 | Administration (not drawn) | TC-10, TC-17 |

## Appendix B. Points to Confirm

| Question | Current assumption | Decided by |
| --- | --- | --- |
| Who approves the claims of the General Director and senior managers? | An approver assigned in advance | CFO |
| Who approves Level 2 when the Finance Manager is absent? | A person appointed by the CFO when needed | CFO |
| What are the limits, the receipt thresholds, the deadline, and the Level 2 threshold? | The proposed values in [document 04, section Test Data](04-uat-test-cases.md#5-test-data) | Finance Manager |
| Does the Level 2 threshold apply per claim or per business trip? | Per claim | Finance Manager |
| Which details show that two invoices are the same? | Tax code, invoice symbol, and invoice number | Finance Officer |
| Which import template does the accounting software need, and how does it report the result? | The CSV file in [section 5.3](#53-csv-file-for-accounting) | Finance Officer, IT |
| Is payment made before or after booking? | After booking | Finance Manager |
| Does a resubmitted claim always have to be approved again from Level 1? | Yes, in every case | Finance Manager |
| Is the interface in Vietnamese, English, or both? | English, as in the wireframes in [section 6](#6-user-interface-requirements) | CFO |
