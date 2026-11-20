# MeraTrade — Expense Claim & Approval System

A Business Analysis case study on replacing an Excel and e-mail expense claim process with one system that takes a claim from submission to a recorded payment, with clear status and financial controls.

**Role:** Business Analyst · **Type:** Independent portfolio project · **Timeline:** Oct – Nov 2026 · **Domain:** Internal finance system

> [!NOTE]
> The interviews are planned, not held. The system has not been built and no test has been run. Values in brackets, such as the [5,000,000 VND] approval threshold, are examples until Finance confirms them.

## At a glance

| | |
|---|---|
| **Problem** | About 400 employees claim travel and client expenses through Excel, e-mail and paper receipts. Nobody can see where a claim is, policy rules are applied by eye, the same receipt can be claimed twice, and Finance re-types every claim into the accounting software. |
| **Approach** | Current-process and gap analysis, comparison of 3 solution options, To-Be process and status design, SRS, user stories with acceptance criteria, RTM and UAT test cases, elicitation plan |
| **Proposed solution** | One system for submission with checks, approval by amount (1 or 2 levels), duplicate warnings, Finance review, CSV export to accounting, import results and payment recording. Fit-gap existing expense products first; build only if a Must requirement cannot be met. |
| **Key decisions** | Claim status and export status kept separate · duplicates warned, never blocked · CSV file while the import template is unknown · separation of duties by risk |
| **Deliverables** | Case study, elicitation plan, SRS, product backlog with 16 user stories and 68 acceptance criteria, RTM with 22 test cases |

**Start here:** the [Case Study](docs/01-case-study.md) (about 10 minutes), then the [SRS](docs/03-srs.md) and the [RTM & Test Cases](docs/05-rtm-and-test-cases.md) to see how each requirement traces to stories and tests.

## Deliverables

| # | Document | What it shows |
|---|---|---|
| 01 | [Case Study](docs/01-case-study.md) | Problem, gaps, solution options, To-Be process, key decisions and limits |
| 02 | [Elicitation Plan](docs/02-elicitation-plan.md) | Interview plan and questions per role, points to confirm, baseline measures |
| 03 | [SRS](docs/03-srs.md) | Functional and non-functional requirements, use cases, wireframes, business rules, diagrams, accounting CSV interface, data model, decision log, open questions |
| 04 | [Product Backlog & Delivery Plan](docs/04-product-backlog-and-delivery-plan.md) | 16 user stories with Given / When / Then acceptance criteria, MoSCoW priorities, delivery stages and MVP sequence |
| 05 | [RTM & Test Cases](docs/05-rtm-and-test-cases.md) | UAT overview, traceability matrix, 22 test cases, test data and a sample change request |
| – | [`assets/`](assets) | Wireframes, diagrams and their editable draw.io sources |

The original Word and Excel files are in [`source-files/`](source-files).

## 1. Context and problem

MeraTrade Distribution sells consumer goods to dealers and supermarkets in Vietnam. About 400 employees work in Da Nang (head office), Ha Noi and Ho Chi Minh City. Sales staff travel often and pay for taxis, hotels, meals and client entertainment, then claim the money back.

Today a claim is prepared in Excel, approved by e-mail and checked against paper receipts. Finance types each line into the accounting software and pays outside any system. Employees cannot see where their claim is, and Finance cannot easily see which claims are booked and which are paid.

**Business objectives** ([Case Study §2](docs/01-case-study.md#2-business-problem-and-objectives)):

1. **Status visibility:** employees can see where their claim is.
2. **Consistent policy:** receipt, limit and deadline rules are checked the same way for everyone.
3. **Faster approval:** approvals do not wait unseen in e-mail.
4. **Stronger financial controls:** a claim is not paid twice, approved by the wrong person or paid before it is booked.
5. **Less repetitive Finance work:** no re-typing of approved claims.

| In the MVP | Out of scope |
|---|---|
| Claim submission with checks, 1 or 2 approval levels by amount, withdraw / correct / resubmit, duplicate warnings, Finance review, CSV export and import results, payment recording, status, history and e-mail notifications, administration with a change history | Bank transfers, tax calculation, cash advances, corporate cards, foreign currencies, OCR, API integration, a mobile app. The Expense Claim Report is planned for later. |

## 2. My role and approach

This is an independent portfolio project, not client work. I did all of the analysis and documentation:

1. **Understand the current process.** Linked each step of the current process to its pain point, cause, business impact and the MVP capability that answers it.
2. **Compare options.** Compared improving Excel, configuring an existing expense product and building a custom app, and recommended a fit-gap first.
3. **Design the To-Be process.** Defined the claim flow, the claim statuses and a separate export status.
4. **Specify.** Wrote the SRS: requirements, business rules, use cases, wireframes, diagrams, the accounting CSV interface and the data model.
5. **Break it down for delivery.** Wrote 16 user stories with acceptance criteria and a proposed delivery sequence.
6. **Plan validation.** Built the RTM, designed 22 test cases with test data, and planned the interviews that would confirm my assumptions.

## 3. Current process and gaps

| Current step and pain point | Cause | MVP capability |
|---|---|---|
| The employee prepares the claim in Excel; receipt, limit and deadline rules are not checked | Checks happen later, by eye, and differ by person | Checks on submit against one set of settings |
| The claim is e-mailed to the manager; e-mails get lost and nobody sees who approved | No shared place to route and track claims | Routing, decisions, history, status and e-mail notifications |
| Paper receipts go to Finance; the same receipt can be claimed twice | Nothing compares a receipt with earlier claims | Duplicate warning; Finance decides on each flagged line |
| Finance types each line into the accounting software | No structured data to pass to accounting | CSV export by batch; import result recorded per claim |
| Finance pays outside the system; a claim may be paid before it is booked, or twice | Claim, booking and payment data sit in separate files | Export status and payment recording on each claim; payment only after a successful import |

*Full table with business impact: [Case Study §3](docs/01-case-study.md#3-current-process-pain-points-and-gaps).*

## 4. Proposed solution and key decisions

[![Main flow from claim to payment](assets/diagrams/main-flow.png)](assets/diagrams/main-flow.png)

*Main flow from claim to payment. Italic labels show the claim status or export status after a step ([Case Study §5](docs/01-case-study.md#5-proposed-process)). The detailed activity diagram is in [SRS §5.3](docs/03-srs.md#53-activity-diagram).*

**Recommended approach.** Fit-gap one or two existing expense products against the Must requirements. Build a custom web app only if a Must requirement cannot be met, or if cost, data hosting or IT rules out the products. Improving Excel and e-mail is not enough, because status tracking, duplicate control and re-typing stay as they are ([Case Study §4](docs/01-case-study.md#4-solution-options-and-recommendation)).

| Decision | Why | Alternative rejected |
|---|---|---|
| Keep claim status and export status as two fields; pay only when the export status is Imported | Generating a file does not mean accounting has booked the claim | One status list that includes "Exported" |
| Warn about potential duplicates; the claimant may "Submit anyway" and Finance decides on each flagged line | Matching details do not prove a duplicate: two taxi rides at the same fare on one day are normal | Blocking the claim; flagging silently for Finance only |
| CSV file imported by Finance, with one result per claim | The accounting import template and any API are not known | API integration; one result for the whole batch |
| Restrict actions by risk: nobody approves their own claim; a Finance Officer does not review or pay their own claim, or review a claim they approved | A second person matters where a decision is made or money is paid | Restricting every Finance action on own claims |
| Every resubmitted claim restarts at Level 1 | A returned claim can be changed in every field, so earlier approvals no longer cover it | Returning the claim to the level that sent it back |

*All decisions with the person who confirms each one: [SRS Appendix A](docs/03-srs.md#appendix-a-decision-log).*

[![Wireframe: Finance review with duplicate decisions](assets/wireframes/finance-review.png)](assets/wireframes/finance-review.png)

*Finance review: each flagged line needs a duplicate decision before Verify is available, and the officer's own claim is reviewed by another Finance Officer. Low-fidelity wireframe with example data ([SRS §3.3](docs/03-srs.md#33-key-wireframes)).*

## 5. Requirements and traceability

| Item | Count |
|---|---|
| Functional requirements | 16 (15 Must, 1 planned for later) |
| Non-functional requirements | 8 (6 Must, 2 Should) |
| Business rules | 12 |
| Use cases | 9 (2 specified in detail) |
| User stories | 16, matching FR-01 to FR-16 one to one (15 in the MVP) |
| Acceptance criteria | 68 (Given / When / Then) |
| Test cases | 22 (21 UAT, 1 technical test), not run |
| Open questions | 13 |

Example trace from the [RTM](docs/05-rtm-and-test-cases.md#2-requirements-traceability-matrix):

| Pain point | Objective | Requirement | Business rule | User story | Test cases |
|---|---|---|---|---|---|
| The same receipt can be claimed twice | Stronger financial controls | FR-03 Warn about potential duplicates | BR-10 | US-03 | TC-08, TC-09 |

Every acceptance criterion of an MVP story has a test case. UAT works through the screens; requests sent outside the screens, simultaneous actions and forced failures are technical tests for IT/QA. Only the forced failures have a test case so far (TC-21), so the others are listed as planned rather than counted as covered ([SRS §8](docs/03-srs.md#8-testing-requirements)).

The RTM page also includes a sample change request (CR-01) with its impact on every document. It is not approved and not applied.

## 6. How success would be measured

The objectives come with measures, but no baseline and no target exist yet, so no improvement is claimed.

1. **Measure the current state first.** The [Elicitation Plan](docs/02-elicitation-plan.md#6-baseline-measures) defines six baseline measures, such as status inquiries per month, the share of claims returned at least once, days from submission to approval and payment, and Finance time per claim.
2. **Set targets with Finance** once the baseline is known.
3. **Measure again after go-live** and compare with the baseline.

Test cases only check that the system does what the requirements say; they do not prove that a measure will improve.

## 7. Assumptions and limitations

- The current process and its problems come from common practice and have not been confirmed by MeraTrade. The [Elicitation Plan](docs/02-elicitation-plan.md) shows how they would be checked.
- The accounting software is assumed to import a CSV file and accept or reject a whole claim. The column mapping has not been compared with a real import template (OQ-02).
- Finance is assumed to pay outside the system, after the claim is booked (OQ-03).
- The MVP has no delegation: when an approver is away for long or has left, the employee data is updated and the claimant withdraws and resubmits the claim.
- Who approves the General Director's claims and who covers Level 2 while the Finance Manager is away are still open (OQ-01, OQ-23). All 13 open questions are in [SRS Appendix B](docs/03-srs.md#appendix-b-open-questions).

## Repository structure

```
.
├── README.md
├── docs/                  Documents in Markdown (01–05), readable on GitHub
├── assets/
│   ├── diagrams/          Main flow, system context, use cases, activity, claim states, ERD
│   │   └── source/        Editable draw.io files
│   └── wireframes/        Claim form, approval review, Finance review
└── source-files/          Original Word and Excel files
```

## Tools and techniques

- **Tools:** Word, Excel, draw.io, Figma
- **Techniques:** current-process and gap analysis, solution options comparison, To-Be process and state modeling, SRS writing (shall statements with IDs and MoSCoW), business rules, use case specifications, wireframes, logical data model, interface specification, user stories with Given / When / Then acceptance criteria, requirements traceability, UAT test design with test data, change impact analysis, elicitation planning
