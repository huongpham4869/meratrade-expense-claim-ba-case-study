# Elicitation Plan

*MeraTrade Distribution – Expense Claim & Approval System*

**Author:** Pham Truong Que Huong · **Version:** 1.0 · **Date:** November 2026 · **Status:** Draft for portfolio, not approved

[← Case Study](01-case-study.md) · [README](../README.md) · [SRS →](03-srs.md)

---

**Contents**

- [1. Purpose and Scope](#1-purpose-and-scope)
- [2. Approach](#2-approach)
- [3. Participants](#3-participants)
- [4. Interview Questions](#4-interview-questions)
- [5. Points to Confirm](#5-points-to-confirm)
- [6. Baseline Measures](#6-baseline-measures)
- [7. Planned Activities and Outputs](#7-planned-activities-and-outputs)

## 1. Purpose and Scope

The SRS contains working assumptions and proposed rules. This plan shows how they will be checked before the requirements are treated as agreed: what information is needed, who can provide it and how it will be collected.

This is a plan: no interview has been held yet. The participants are listed by role.

In scope: the current claim process, approval rules, expense policy, Finance review and controls, accounting export, payment recording and exceptions. Out of scope: screen design, technical architecture and the running of UAT or technical tests.

## 2. Approach

*Table 1. Elicitation activities*

| Activity | How it is used | Output |
|---|---|---|
| **Interviews** | Four one-to-one sessions of 30 to 45 minutes: Employee, Line Manager, Finance Manager and Finance Officer. Each session starts with a recent claim and follows its steps, handoffs, decisions and exceptions. | Short notes for each session, checked by the participant |
| **Process walkthrough** | Trace one recent claim from submission to reimbursement with a Finance Officer. | The current steps and where time is lost |
| **Document review** | Expense policy, claim form, approval rules, receipt guidance, the accounting import template and a sample import result, where they can be shared. | Fields, rules and the real CSV layout |
| **Targeted follow-up** | Short questions to the CFO, IT or HR, only where a decision or a specialist detail is needed. | Answers to the open questions they own |

**Ground rules**

- Agree the purpose and topics before each session, and ask for consent before taking notes.

- Ask for anonymized examples only. Do not collect real receipts, salaries, bank details or confidential business data.

- Ask the core questions first. Use the follow-up questions only when an answer needs it.

## 3. Participants

*Table 2. Participants and their responsibilities*

| Role | Responsibility in the claim process | Main topics |
|---|---|---|
| **Employee** | Submits claims and waits for reimbursement. | Submission steps, receipts, how status is checked, why claims are returned. |
| **Line Manager** | Approves the team’s claims at Level 1. | Review criteria, return or reject, the approval threshold, claims that wait during absence. |
| **Finance Manager** | Owns the expense policy, approves at Level 2 and oversees Finance. | Limits and deadlines, approval authority, separation of duties, payment sequence, backup during absence. |
| **Finance Officer** | Checks claims, books them in the accounting software, pays employees and prepares reports. | Checks, duplicates, accounting import, exceptions, payment records, workload. |
| **CFO, IT and HR** | Follow-up only. The CFO sponsors the project and decides on controls, IT owns systems and access, and HR owns employee and reporting-line data. | Role combinations, import constraints and sign-in, HR data ownership. |

## 4. Interview Questions

Each session starts with the participant’s most recent real case and then moves to the specific points. The questions focus on the process, approval rules, financial controls, exceptions and reporting needs.

### 4.1 Employee

1\. Please walk me through your most recent expense claim, from paying to being reimbursed.

2\. What information and receipts did you provide, and which requirements were unclear?

3\. How did you check where your claim was, and how were you told about the next step?

4\. What usually causes a claim to be returned?

5\. Do you need to prepare claims or take receipt photos on a phone?

### 4.2 Line Manager

1\. How do you review a claim, and what do you need to see to approve it?

2\. When do you return a claim for correction instead of rejecting it?

3\. What happens to claims waiting for you when you are away?

4\. Who approves your own claims?

5\. Should the approval limit apply to each claim or to one business trip? If Finance returns a claim only because a receipt is unclear, do you need to approve it again?

### 4.3 Finance Manager

1\. Where are spending limits, receipt rules and submission deadlines written down, and who owns them?

2\. How should late or over-limit claims be handled: blocked, or allowed with a justification?

3\. Who approves claims of senior managers, including the General Director? Who covers the second level when you are away, and after how many days?

4\. Is payment made before or after the claim is booked in accounting, and through which channel?

5\. Which steps need an independent person? For example, may a Finance Officer who approved a claim as line manager also verify it, or record payment for their own claim?

6\. Which records must be kept, and for how long? How should claims already in Excel or e-mail be finished when the new system starts?

7\. Which figures do you need each month, so that a later report can be planned?

### 4.4 Finance Officer

1\. What do you check on each claim, and which errors are most common?

2\. How do you notice a receipt claimed twice? Which invoice details are available on receipts?

3\. Which file, fields and formats does the accounting software need? Does it need VAT amounts?

4\. Does the accounting software import a file as a whole or claim by claim? How does it report the result, and can it book only part of a claim?

5\. How are failed imports corrected and tried again? What would you do if a wrong import result had been recorded?

6\. Roughly how many claims, status questions and returned claims are there each month, and how long does one claim take you?

### 4.5 Follow-up Questions for CFO, IT and HR

- CFO: Who has approval authority for senior managers? Which separation-of-duties rules does the company require, and who is the backup approver for the Finance Manager?

- IT: How do sign-in and access control work, and what response time is expected? Who acts as System Administrator, and is there more than one? Is a commercial expense product acceptable?

- **HR:** Who owns employee and reporting-line data, how are changes reported, and how are open claims handled when someone leaves?

## 5. Points to Confirm

Table 3 lists the points that must be confirmed before the requirements are finalized, in order of impact. For each point it shows the current rule in the SRS, who confirms it and what changes if the answer is different. The last column gives the open question in SRS Appendix B.

*Table 3. Points to confirm*

| Current rule or assumption in the SRS | Confirm with | If the answer is different | Open question |
|---|---|---|---|
| The line manager approves first; the Finance Manager adds Level 2 above \[5,000,000 VND\]. Senior managers, including the General Director, have a designated approver. One approval is enough when one person holds both levels. | CFO, Finance Manager, Line Manager | Change the routing; add an independent second approver. | OQ-01 |
| The accounting software imports a CSV file and accepts or rejects a whole claim. Results are recorded per claim as Imported or Not imported and are not changed afterwards. The export uses the department’s cost center code at export time. | Finance Officer, IT | Change the file, how results are recorded or corrected, or which code is exported. | OQ-02 |
| Separation of duties follows risk: no approval, Finance review or payment recording on one’s own claim; an approver does not review the same claim as Finance; export and import results are not restricted. An employee has at most one system role. | CFO, Finance Manager, IT | Change BR-05 and the permission tables. | OQ-19 |
| There is no delegation. For a long absence the employee data is updated and the claimant withdraws and resubmits the claim. | CFO, Finance Manager | Name a backup approver or add delegation. | OQ-23 |
| The System Administrator keeps the HR data up to date. Submitted claims of a leaver continue; Draft and Returned claims do not. | HR, Finance Manager | Change who owns the data and how leavers are handled. | OQ-08 |
| Payment happens after the claim is booked in accounting. | Finance Manager | Change the payment rule. | OQ-03 |
| Receipts, limits and the \[30\]-day deadline match company policy; over-limit and late lines are justified, not blocked. | Finance Manager | Change the check rules or values. | OQ-05 |
| The approval threshold applies to each claim. | Finance Manager, Line Manager | Link related claims and review the scope. | OQ-06 |
| A resubmitted claim restarts at Level 1. | Line Manager, Finance Manager | Send it back to the level that returned it. | OQ-07 |
| Duplicates are found by invoice details, or by claimant, date, category and amount. One match is stored per line. | Finance Officer | Change the matching fields or how many matches are shown. | OQ-04 |
| New settings apply only on submission or resubmission. | Finance Manager | Re-check claims already submitted. | OQ-14 |
| The problems in SRS §2.1.2 are the main ones. The MVP has no report; the monthly summary stays outside the system. | All | Review the objectives and priorities; bring the report forward. | OQ-11 |
| A commercial expense product is acceptable. | CFO, IT | Re-assess the solution options. | OQ-10 |
| Records are kept for the period set by the accounting-record policy, and claims already in the old process at go-live are finished there. | Finance Manager | Set the retention period; plan a different transition. | Go-live checklist |
| A desktop browser is enough for the MVP, and lists open within \[3 seconds\]. | Employee, Line Manager, IT | Add mobile use to the scope; change the target in NFR-07. | MVP scope; NFR-07 |

## 6. Baseline Measures

These measures describe the current process. They are needed before any target can be set (SRS §2.1.3). No value has been collected yet.

*Table 4. Baseline measures*

| Measure | Objective | Definition |
|---|---|---|
| **Status inquiries** | Status visibility | Times per month that employees ask Finance or managers about a claim’s status. |
| **Returned claims** | Consistent policy | Share of submitted claims returned for correction at least once. |
| **Days to approval and payment** | Faster approval | Average calendar days from first submission to final approval, and from first submission to payment. |
| **Duplicates found** | Stronger financial controls | Potential duplicates found before payment and confirmed duplicates found after payment, reported separately. |
| **Finance time per claim** | Less repetitive Finance work | Active Finance time to check and book one claim. |
| **Booking corrections** | Less repetitive Finance work | Entries corrected in the accounting software after booking, per month. |

Collect a measure only where reliable records exist. If a sample or an estimate is used, label it and record its source and period. A duplicate warning is not a confirmed duplicate.

## 7. Planned Activities and Outputs

**Before each session:** confirm the participant, purpose and duration, review the related open questions and request the documents that may be shared.

**After each session:** write short notes and ask the participant to check the facts. This check confirms the notes, not the requirements.

**Expected outputs**

- Session notes checked by each participant.

- An updated list of assumptions and open questions in the SRS, with an owner for each item that is still open.

- Baseline values for the measures in Table 4, where records exist.

- Updated requirements and business rules in the SRS, acceptance criteria in the Product Backlog, and traceability and test cases in the Validation Workbook.
