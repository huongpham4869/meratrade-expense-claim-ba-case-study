# MeraTrade - 01 Case Study

This case study moves the reimbursement of business travel expenses from Excel, email, and paper receipts to one system: submission, approval, Finance review, booking in the accounting software, and payment.

|  |  |
| --- | --- |
| **Problem** | Sales staff pay travel expenses themselves, then claim the money back through Excel, email, and paper receipts. Reimbursement is slow, it is hard to see where a claim is, and one expense can be paid twice. |
| **Work done** | Analyzed the current process and its users, designed the new process, wrote the requirements, drew wireframes, and designed the test cases and KPI measurement. |
| **Results** | 8 business rules, 13 functional requirements, 11 user stories with 39 acceptance criteria, 5 wireframes, and 18 test cases. Each functional requirement can be traced from a business goal to its test cases. |
| **Business Analyst** | Pham Huong |
| **Period** | August 2026 to October 2026 |
| **Company** | MeraTrade Distribution, a consumer goods distributor with about 400 employees |
| **Product** | Internal web system, used on a computer |
| **Method** | Agile: the requirements are written as user stories and planned in 3 sprints |
| **Tools** | Word, Excel, draw.io, Figma, Jira |
| **Status** | Requirements, wireframes, and test cases are complete. Stakeholders have not been interviewed and UAT has not been run. |
| **Related documents** | [02 SRS](02-srs.md) · [03 User Stories and Acceptance Criteria](03-user-stories.md) · [04 UAT Test Cases](04-uat-test-cases.md) |

## 1. Project Overview

### 1.1 Background and Product

MeraTrade distributes consumer goods to dealers and supermarkets and has offices in Da Nang, Ha Noi, and Ho Chi Minh City. Sales staff on business trips often pay for taxis, hotels, meals, and client entertainment themselves, then submit a claim (a request for reimbursement) to get the money back. The company has an HR system and accounting software, but no shared place to process claims.

The project proposes a web system that manages a claim from submission to the recorded payment, with three main changes:

- **The status of a claim is always clear:** Each claim has one status and one person handling it. Employees check it themselves instead of asking Finance.
- **Claims go to the right approver automatically:** The line manager approves first. Claims above the threshold also need the Finance Manager.
- **Each expense is paid only once:** Finance must decide on every potential duplicate. Only claims booked in the accounting software can be paid.

### 1.2 BA Work by Step

| Step | Work done | Tool | See |
| --- | --- | --- | --- |
| **Elicitation** | Desk research, list of questions for stakeholders | Word | [Section 1.3](#13-source-of-requirements); [SRS Appendix B](02-srs.md#appendix-b-points-to-confirm) |
| **Analysis** | Problem statement, stakeholders, 3 personas | Word | [Section 2](#2-problem-and-users) |
| **Process** | As-Is, To-Be, use cases, claim lifecycle, ERD | draw.io | [Section 3](#3-process); SRS sections [2](02-srs.md#2-system-overview), [4](02-srs.md#4-functional-requirements), [5](02-srs.md#5-data-and-external-systems) |
| **Requirements** | 8 business rules, 13 FRs, 6 NFRs, 11 user stories | Word, Jira | SRS sections [3](02-srs.md#3-business-rules), [4](02-srs.md#4-functional-requirements), [7](02-srs.md#7-non-functional-requirements); [document 03](03-user-stories.md) |
| **Design** | 5 wireframes | Figma | [Section 5.2](#52-two-key-screens); [SRS section 6](02-srs.md#6-user-interface-requirements) |
| **Validation** | RTM, 18 UAT test cases | Word, Excel | [SRS Appendix A](02-srs.md#appendix-a-requirements-traceability-matrix-rtm); [document 04](04-uat-test-cases.md) |

### 1.3 Source of Requirements

The requirements come from desk research: the public help pages and forums of Zoho Expense and SAP Concur, two expense management products. No stakeholder has been interviewed, so the description of the current process is an initial understanding. Uncertain points are listed as questions in [SRS Appendix B](02-srs.md#appendix-b-points-to-confirm), each with the current assumption and the person who decides.

## 2. Problem and Users

### 2.1 Problem Statement

**Core problem:** claims are not stored as data in one shared place. As a result, their status cannot be tracked, the policy is checked by eye, and Finance retypes every expense into the accounting software.

| # | Problem | Impact | Goal |
| --- | --- | --- | --- |
| 1 | Nothing is checked when a claim is prepared. Receipts, limits, and the deadline are checked by eye later. | Claims are returned and reimbursement is slow. | Apply the policy consistently |
| 2 | Approval requests sit in email. | Approval is slow, and it is hard to see who has approved. | Approve faster |
| 3 | A new invoice cannot be compared with earlier claims, and nobody can see whether a claim has been booked. | One expense can be paid twice, or paid before it is booked. | Strengthen financial control |
| 4 | Finance retypes each line into the accounting software. | It takes time and causes booking errors. | Reduce data entry for Finance |
| 5 | Employees do not know where their claim is. | Finance and managers have to answer many status questions. | Make the status visible |

### 2.2 Stakeholders

| Stakeholder | Group | Role |
| --- | --- | --- |
| **Employee** | Main user | Submits claims and tracks their progress. |
| **Line Manager** | Main user | Approves the team's claims at Level 1. |
| **Finance Officer** | Main user | Reviews claims, exports them to accounting, and records payments. |
| **Finance Manager** | Main user | Approves claims above the threshold at Level 2. Owns the expense policy. |
| **System Administrator** | Supporting user | Manages expense categories, limits, thresholds, and approver data. |
| **CFO** | Sponsor | Approves the scope, the control rules, and go-live. |
| **HR** | Data provider | Owns employee data and reporting lines. |
| **IT and QA** | Implementation | Provide SSO, email, and the test environment. Run the technical test. |

### 2.3 Personas and Pain Points

| Persona | Work and needs | Pain points |
| --- | --- | --- |
| **Nguyễn Văn An**<br>Sales Executive<br>Claimant | Travels often and submits claims several times a month.<br>**Needs:** quick reimbursement without having to ask. | • Does not know where a claim is or when the money will arrive.<br>• Is not told about a missing receipt on submission; the claim is returned later.<br>• Has to remind the manager by email. |
| **Trần Thị Bình**<br>Sales Team Leader<br>Level 1 approver | Reviews the team's claims several times a week.<br>**Needs:** enough information to decide quickly. | • Approval requests get lost among other emails.<br>• Nothing shows which expenses are over the limit or late.<br>• Past approvals are hard to find. |
| **Võ Thị Hoa**<br>Accountant<br>Finance Officer | Reviews, books, and pays claims every day.<br>**Needs:** less data entry and control over each expense. | • Retypes each line into the accounting software.<br>• Can hardly notice an invoice that is claimed twice.<br>• Can hardly tell which claims are booked and which are paid. |

## 3. Process

### 3.1 As-Is

![As-Is process: every approval, check, and handover is manual](../../assets/en/as-is-process.png)

*Figure 1. As-Is process: every approval, check, and handover is manual.*

Finance checks a claim only after the line manager has approved it, so errors are found late and the claim starts again from the beginning.

### 3.2 To-Be and Key Changes

The table compares each As-Is problem with the change in the To-Be process. The numbers match [section 2.1](#21-problem-statement).

| # | As-Is | To-Be |
| --- | --- | --- |
| 1 | Receipts, limits, and the deadline are checked by eye after the claim is approved. | The system checks the policy on submission. A claim with errors cannot be submitted. |
| 2 | Approval requests get lost among other emails. | The claim goes to the line manager automatically. Claims above the threshold also go to the Finance Manager. |
| 3 | Before the transfer, there is nothing to compare with earlier claims and the accounting books. | Every potential duplicate needs a decision. Payment can be recorded only for claims accepted by accounting. |
| 4 | Finance retypes each line into the accounting software. | Finance exports one CSV file for many claims. |
| 5 | Employees cannot see where their claim is. | Employees see the status, the history, and the person handling the claim. |

![To-Be process: from submission to the recorded payment](../../assets/en/to-be-process.png)

*Figure 2. To-Be process: from submission to the recorded payment.*

## 4. Solution

### 4.1 Options

Three options were compared qualitatively, because no cost data is available yet.

| Option | Does it solve the problem? | Effort | Main risk |
| --- | --- | --- | --- |
| **A. Improve Excel and email** | Partly. The status still cannot be tracked and data is still retyped. | Low | Most of the problem remains. |
| **B. Configure an existing product** | It can cover the common flow. A fit-gap against the Must requirements is needed. | Medium | The company has to follow the way the product works. The cost is unclear. |
| **C. Build a web app** | Fully, because it is built to the requirements. | High | It takes more money and time. |

**Recommendation:** run a fit-gap on one or two existing products first (B). Build (C) only if a Must requirement cannot be met. The SRS can be used for both.

### 4.2 Scope

- **In scope:** claim submission, checks, and approval; Finance review; CSV export and payment recording; status, history, and email; policy and approver management.
- **Out of scope:** bank transfers, tax calculation, cash advances, corporate cards, foreign currencies, OCR, and a mobile app.
- **Later phase:** expense reports, delegation of approval, reminders, and API integration with accounting and HR.

### 4.3 Payment Control

An approved claim has not necessarily been accepted by accounting, because the import can fail. The system therefore tracks a separate export status, and the Record payment button is available only when the export status is Imported.

| Export status | Meaning | Record payment |
| --- | --- | --- |
| **Not Exported** | Not in any export file yet | Locked |
| **Pending Import Result** | Exported, waiting for the result from accounting | Locked |
| **Import Failed** | Refused by accounting: export again or return the claim | Locked |
| **Imported** | Accepted by accounting | Available |

### 4.4 Decisions and Trade-offs

| Proposed decision | Reason | Trade-off |
| --- | --- | --- |
| **Warn about potential duplicates, do not block them** | Two taxi rides at the same price on one day can both be valid, so a person has to decide. | Employees have one more step to confirm. Finance still has to look at the receipts. |
| **Keep claim status and export status separate** | An exported file does not mean that accounting accepted it. With one status, an unbooked claim could easily be paid. | One more status to explain and test. |
| **Use a CSV file, not an API** | It is not known whether the accounting software has an API. A CSV file is enough to stop the retyping. | Finance still imports the file and records the result by hand. |
| **A resubmitted claim always starts again at Level 1** | Any field of a returned claim can change, so the earlier approval is no longer valid. | The line manager may have to approve a small change again. |

### 4.5 Risks

| Risk | Response |
| --- | --- |
| An approver is absent or has left the company and the claim gets stuck, because delegation of approval is not in scope. | The System Administrator updates the line manager or the person who holds the Finance Manager role. The employee withdraws and resubmits the claim. |
| The duplicate warning can be wrong, or can miss an expense whose date or amount was changed. | The system warns but does not block. Finance looks at the receipts before deciding. |
| One trip is split into several claims to avoid Level 2. | Confirm with the Finance Manager whether the threshold applies per claim or per trip. |
| The real import template differs from the planned file. | Get the import template before building the export function. |

## 5. Analysis Results

### 5.1 Document Set

| Document | Question it answers | Main content |
| --- | --- | --- |
| **01 Case Study** | Why is the change needed, and which option fits? | Problem, process, solution, KPIs (this document) |
| [**02 SRS**](02-srs.md) | What must the system do? | 8 business rules, 13 functional requirements, 6 non-functional requirements, ERD, 5 wireframes, RTM |
| [**03 User Stories and Acceptance Criteria**](03-user-stories.md) | What do users need, and when is it accepted? | 4 epics, 11 user stories with 39 acceptance criteria, a plan for 3 sprints, Jira screenshots |
| [**04 UAT Test Cases**](04-uat-test-cases.md) | How do we know the system works correctly? | 18 test cases, test data, UAT plan |
| [**Diagram source**](../../assets/en/diagrams.drawio) | Where can the diagrams be edited? | 5 draw.io diagrams |

### 5.2 Two Key Screens

![Claim form after the first Submit, and the duplicate warning](../../assets/common/wireframe-2-claim-form.png)

*Figure 3. Claim form after the first Submit, and the duplicate warning.*

- **Solves problem 1:** the system shows each error next to the line it concerns. A claim with errors is not submitted.
- **Solves problem 3:** a potential duplicate is shown before submission. The employee can edit the claim or submit it anyway.

![Export & payment: each row is a different case; Record payment is available only for Imported claims](../../assets/common/wireframe-5-export-payment.png)

*Figure 4. Export & payment: each row is a different case; Record payment is available only for Imported claims.*

- **Solves problem 4:** Finance selects several claims and creates one CSV file instead of retyping them.
- **Solves problem 3:** payment cannot be recorded for a claim that accounting has not accepted.

### 5.3 KPIs and Measurement

The system is not in use yet, so there are no figures and no targets. The numbers match the problems in [section 2.1](#21-problem-statement).

| # | KPI and formula | Expected change | Source before go-live | Source after go-live |
| --- | --- | --- | --- | --- |
| 1 | **Share of returned claims**<br>Claims returned at least once ÷ claims submitted | Lower, because errors are shown on submission | Return emails from managers and Finance | Claim history |
| 2 | **Approval time**<br>Average days from the first submission to the final approval | Shorter, because claims go to the right approver automatically | Dates of the claim email and the approval email | Claim history |
| 3 | **Number of duplicates**<br>Expenses confirmed as duplicates, counted separately before and after payment | Found before payment, not after | Review of a sample of paid claims | Finance duplicate decisions and a sample review |
| 4 | **Finance time per claim**<br>Total review and booking time ÷ number of claims | Shorter, because nothing is retyped | Time recorded by Finance on a sample of claims | Same measurement on a sample of the same size |
| 5 | **Number of status questions**<br>Questions from employees to Finance or managers per month | Lower, because employees can check the status themselves | Emails and messages to Finance and managers | Same counting method |

**How to measure:** before go-live, measure the current process to get a baseline and set targets with the Finance Manager. After go-live, measure again with the same formulas and compare. Passing UAT shows only that the system meets the requirements; the KPIs show whether the process has improved.

## 6. Lessons Learned

- **Compare the diagrams with the business rules earlier.** The first To-Be version had no path for returning a claim after a failed import, although the business rules allowed it. The gap became visible only when the diagram was placed next to BR-07 and the state diagram.
- **Ask for the import template before designing the export.** FR-08 and FR-09 are based on an assumed CSV structure. If the real template differs, the ERD and the test cases have to change too.
- **Keep the first data model simple.** An earlier ERD had a table that stored each claim in each export. It was removed, because Claim History is enough to look up earlier exports.

**Next steps:** interview the Finance Manager and the Finance Officers to settle the questions in [SRS Appendix B](02-srs.md#appendix-b-points-to-confirm), measure the baseline for the 5 KPIs, then walk through the requirements with users before development.
