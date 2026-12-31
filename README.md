# MeraTrade - Expense Claim & Approval System

**English** · [Tiếng Việt](README.vi.md)

**Role:** IT Business Analyst · **Type:** Independent portfolio case study · **Domain:** Internal system, corporate finance

## 1. Project Overview

MeraTrade is an IT Business Analyst case study on how a distribution company reimburses business travel expenses. The project analyzes the current process, which runs on Excel, email, and paper receipts, and proposes a web system that manages a claim (a request for reimbursement) from submission by the employee to the payment recorded by Finance.

The focus is on checking the policy at submission, sending each claim to the right approver, and making sure that each expense is paid only once.

**Project flow:** Business Problem → Analysis → Requirements → Solution Design → Testing → Measurement ([see the output of each step](#output-by-step))

## 2. Business Context

MeraTrade Distribution supplies consumer goods to dealers and supermarkets and has about 400 employees in Da Nang, Ha Noi, and Ho Chi Minh City. Sales staff on business trips often pay for taxis, hotels, meals, and client entertainment themselves, then submit a claim to be reimbursed.

The company has an HR system and accounting software, but no shared place to process claims.

## 3. Business Problem

Employees prepare claims in Excel, ask for approval by email, and hand in paper receipts. Finance checks each claim by eye after it is approved, then retypes every line into the accounting software. As a result, reimbursement is slow, employees do not know where their claim is, and one expense can be paid twice.

**Core problem:** Claims are not stored as data in one shared place, so their status cannot be tracked and they cannot be compared with earlier claims. See the [problem statement](docs/en/01-case-study.md#21-problem-statement) and the [As-Is process](docs/en/01-case-study.md#31-as-is) in the Case Study.

## 4. Project Objectives

- **Apply the policy consistently:** Every claim is checked against the same rules on submission.
- **Approve faster:** Claims go to the right approver automatically, based on the line manager and the total.
- **Strengthen financial control:** Potential duplicates are found before payment, and only booked claims are paid.
- **Reduce data entry for Finance:** A file is exported to accounting instead of retyping each line.
- **Make the status visible:** Employees can see where their claim is and who is handling it.

## 5. Proposed Solution

The solution is at the proposal stage and has not been built. It has four components:

| Component | Description |
|---|---|
| **Claim submission and checks** | Employees enter expense lines and attach receipts. The system checks receipts, limits, and the deadline on submission and warns about potential duplicates. |
| **Approval based on the total** | The line manager approves first. Claims above the threshold also need the Finance Manager. Nobody can approve their own claim. |
| **Finance review and export to accounting** | The Finance Officer decides on potential duplicates, verifies the claim, exports a CSV file, and records the import result of each claim. |
| **Payment recording** | Payment can be recorded only for claims accepted by accounting, and only once per claim. |

![To-Be process](assets/en/to-be-process.png)

*To-Be process ([Case Study section 3.2](docs/en/01-case-study.md#32-to-be-and-key-changes)). Click the image to view it in full size.*

**Key decisions**

| Decision | Rationale |
|---|---|
| Warn about potential duplicates, do not block them | Two taxi rides at the same price on one day can both be valid, so a person has to decide |
| Keep claim status and export status separate | An exported file does not mean that accounting accepted it; with one status, an unbooked claim could easily be paid |
| Use a CSV file, not an API | It is not known whether the accounting software has an API; a CSV file is enough to stop the retyping |
| A resubmitted claim always starts again at Level 1 | Any field of a returned claim can change, so the earlier approval is no longer valid |
| Run a fit-gap on existing products first; build only if a Must requirement cannot be met | An existing product may cover the common flow with less effort |

## 6. Project Status

The project covers business analysis and solution specification. System development has not started.

| Item | Status |
|---|---|
| Business analysis and requirements specification | Documented; 9 points to be confirmed by stakeholders |
| Product backlog | 11 user stories in Jira, planned in 3 sprints; not yet developed |
| UAT | 17 test cases designed, not yet executed |
| System development | Not started |

## 7. Tools

| Activity | Deliverable | Tool |
|---|---|---|
| Process analysis | As-Is, To-Be | draw.io |
| Requirements specification | Case Study, SRS, RTM | Word |
| System modeling | Use case, claim lifecycle, ERD | draw.io |
| UI design | 5 low-fidelity wireframes | Figma |
| Backlog management | Epics, user stories, sprints | Jira |
| Testing | UAT test cases, test data | Excel |

## 8. Project Documentation

| Document | What It Covers |
|---|---|
| [**01 – Case Study**](docs/en/01-case-study.md) | Context, problem statement, stakeholders, personas, As-Is and To-Be processes, solution options, risks, KPIs, and lessons learned |
| [**02 – Software Requirements Specification (SRS)**](docs/en/02-srs.md) | Business requirements, use cases, business rules, functional and non-functional requirements, claim lifecycle, ERD, data dictionary, wireframes, RTM, and points to confirm |
| [**03 – User Stories and Acceptance Criteria**](docs/en/03-user-stories.md) | Product backlog, sprint plan, 11 user stories with Given/When/Then acceptance criteria, and Jira screenshots |
| [**04 – UAT Test Cases**](docs/en/04-uat-test-cases.md) ([Excel version](docs/en/04-uat-test-cases.xlsx)) | UAT plan, 17 test cases with preconditions, steps, and expected results, and test data |

### Output by Step

| Step | Key Output | Where to Find It |
|---|---|---|
| **Business Problem** | 5 problems with their impact and goals, As-Is process | [Case Study 2.1](docs/en/01-case-study.md#21-problem-statement), [3.1](docs/en/01-case-study.md#31-as-is) |
| **Analysis** | 8 stakeholder groups, 3 personas, comparison of 3 solution options | [Case Study 2.2](docs/en/01-case-study.md#22-stakeholders), [2.3](docs/en/01-case-study.md#23-personas-and-pain-points), [4.1](docs/en/01-case-study.md#41-options) |
| **Requirements** | 5 business requirements, 8 business rules, 13 functional requirements, 6 non-functional requirements, 11 user stories with 39 acceptance criteria | [SRS 2.1](docs/en/02-srs.md#21-background-goals-and-business-requirements), [3](docs/en/02-srs.md#3-business-rules), [4](docs/en/02-srs.md#4-functional-requirements), [7](docs/en/02-srs.md#7-non-functional-requirements) · [03](docs/en/03-user-stories.md) |
| **Solution Design** | To-Be process, use cases, claim lifecycle, ERD, 5 wireframes, CSV file structure | [SRS 2.2](docs/en/02-srs.md#22-to-be-process), [2.3](docs/en/02-srs.md#23-use-cases), [4.2](docs/en/02-srs.md#42-claim-lifecycle), [5](docs/en/02-srs.md#5-data-and-external-systems), [6](docs/en/02-srs.md#6-user-interface-requirements) |
| **Testing** | RTM, UAT plan, and 17 test cases | [SRS Appendix A](docs/en/02-srs.md#appendix-a-requirements-traceability-matrix-rtm) · [04](docs/en/04-uat-test-cases.md) |
| **Measurement** | 5 KPIs with formulas and data sources | [Case Study 5.3](docs/en/01-case-study.md#53-kpis-and-measurement) |

## 9. Scope and Limitations

**Scope:** The project covers the process from claim submission to the payment recorded by Finance, including policy checks, approval, Finance review, export to accounting, status tracking, and email notifications. Bank transfers, tax calculation, cash advances, corporate cards, foreign currencies, OCR, and a mobile app are out of scope ([SRS 1.2](docs/en/02-srs.md#12-scope)).

**Limitations**

- **Stakeholders not interviewed:** The requirements come from desk research on two expense management products, so the description of the current process is an initial understanding.
- **System not built and UAT not executed:** The 17 test cases are at the design stage, so there are no actual test results.
- **No delegation of approval:** When an approver is absent, the System Administrator has to update the approver, and the employee then resubmits the claim.
- **No KPI baseline or targets:** The current process has to be measured before go-live.

**To be confirmed before implementation** ([SRS Appendix B](docs/en/02-srs.md#appendix-b-points-to-confirm))

- Limits, receipt thresholds, the submission deadline, and the threshold for Finance Manager approval.
- The import template of the accounting software and how it reports the import result.
- Who approves the General Director's claims, and who replaces the Finance Manager when absent.
- Which details show that two invoices are the same.
