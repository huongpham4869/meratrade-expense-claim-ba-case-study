# MeraTrade - 03 User Stories and Acceptance Criteria

What users need to do, and the conditions each function must meet to be accepted.

|  |  |
| --- | --- |
| **Business Analyst** | Pham Huong |
| **Version** | 1.0, 30/09/2026 |
| **Product** | Expense Claim & Approval System, an internal web system of MeraTrade Distribution |
| **Content** | 4 epics, 11 user stories, 39 acceptance criteria, a plan for 3 sprints |
| **Tool** | Jira |
| **Status** | The user stories are written but not yet developed. Values in [square brackets] are proposals to be confirmed. |
| **Related documents** | [01 Case Study](01-case-study.md) · [02 SRS](02-srs.md): functional requirements, business rules, wireframes, RTM · [04 UAT](04-uat-test-cases.md): test cases |

## 1. Introduction

### 1.1 Purpose

This document describes the system functions from the users' point of view. The development team uses it to build the functions, QA uses the acceptance criteria to write test cases, and users use it to confirm the requirements.

### 1.2 Conventions

- **User story:** written as “As a [role], I want [action], so that [benefit]”.
- **Acceptance criteria (AC):** written as Given (precondition), When (action), Then (expected result).
- **Priority:** MoSCoW. Must is mandatory. Should is important, but the flow still works without it.
- **Story points:** the BA's initial estimate based on complexity. The development team will estimate again.

## 2. Product Backlog

The backlog has 11 user stories in 4 epics, 50 story points in total.

| ID | User story | Epic | FR | Priority | Story points | Sprint |
| --- | --- | --- | --- | --- | --- | --- |
| [US-01](#us-01-submit-a-claim) | Submit a claim | Submit and track claims | FR-01, FR-02 | Must | 5 | 1 |
| [US-02](#us-02-get-a-warning-about-a-potential-duplicate) | Get a warning about a potential duplicate | Submit and track claims | FR-03 | Must | 5 | 2 |
| [US-03](#us-03-route-the-claim-to-the-right-approver) | Route the claim to the right approver | Approve claims | FR-04 | Must | 5 | 1 |
| [US-04](#us-04-approve-return-or-reject) | Approve, return, or reject | Approve claims | FR-05 | Must | 5 | 1 |
| [US-05](#us-05-withdraw-edit-and-resubmit) | Withdraw, edit, and resubmit | Submit and track claims | FR-06 | Must | 3 | 2 |
| [US-06](#us-06-track-a-claim) | Track a claim | Submit and track claims | FR-11 | Must | 3 | 1 |
| [US-07](#us-07-review-a-claim-in-finance) | Review a claim in Finance | Finance and accounting | FR-07 | Must | 5 | 2 |
| [US-08](#us-08-export-claims-to-accounting) | Export claims to accounting | Finance and accounting | FR-08, FR-09 | Must | 8 | 3 |
| [US-09](#us-09-control-payments) | Control payments | Finance and accounting | FR-10 | Must | 3 | 3 |
| [US-10](#us-10-receive-email-notifications) | Receive email notifications | Approve claims | FR-12 | Should | 3 | 2 |
| [US-11](#us-11-manage-policy-and-approvers) | Manage policy and approvers | Policy administration | FR-13 | Must | 5 | 1 |

## 3. Sprint Plan

The three sprints follow the dependencies: functions that others depend on come first. The plan assumes that the system is built. If the company chooses to configure an existing product, the priority order stays the same and the work becomes configuration.

| Sprint | Goal | User stories | Story points | Why in this sprint |
| --- | --- | --- | --- | --- |
| 1 | Submit and approve claims | US-01, US-03, US-04, US-06, US-11 | 23 | Settings and line managers have to exist before claims can be submitted and approved. |
| 2 | Review and correct claims | US-02, US-05, US-07, US-10 | 16 | Duplicate warnings, resubmission, Finance review, and emails all need submitted claims. |
| 3 | Accounting and payment | US-08, US-09 | 11 | Needs claims verified by Finance and the real import template of the accounting software. |

## 4. User Story Details

### US-01 Submit a claim

**Description:** As an employee, I want to submit a claim and see errors immediately, so that it is not returned for missing information.

**Acceptance criteria:**

1. Given a claim with complete information and receipts. When I submit it. Then it moves to Pending Approval and the total equals the sum of its lines.
2. Given a line above the receipt threshold without a receipt. When I submit the claim. Then it is not submitted and the line shows “Receipt required”.
3. Given a claim without a purpose, or with a line that has missing or invalid data. When I submit it. Then it is not submitted and all errors are shown at the same time, next to the lines they concern.
4. Given a line over the limit, or with an expense date more than [30] days ago. When I submit the claim. Then the line is flagged Over limit or Late, and the claim is submitted only after I enter a justification.

### US-02 Get a warning about a potential duplicate

**Description:** As an employee, I want a warning when an expense looks like one that was already claimed, so that I do not claim it twice by mistake.

**Acceptance criteria:**

1. Given a line with the same seller tax code, invoice symbol, and invoice number as a line in another claim; or with the same claimant, expense date, category, and amount as another line. When I submit the claim. Then I see the “Potential duplicate” warning, but not other people's claims.
2. Given the warning is shown. When I select “Go back and edit”. Then the claim is not submitted and I can edit it.
3. Given the warning is shown. When I select “Submit anyway”. Then the claim is submitted and the line keeps its flag for the approvers and Finance.

### US-03 Route the claim to the right approver

**Description:** As an employee, I want my claim to go to the right approver automatically, so that I do not have to send reminders by email.

**Acceptance criteria:**

1. Given the total is not above [5,000,000 VND]. When I submit the claim. Then only my line manager has to approve it (Level 1).
2. Given the total is above [5,000,000 VND]. When I submit the claim. Then my line manager approves first, followed by the Finance Manager (Level 2).
3. Given I have no active line manager. When I submit the claim. Then it is not submitted and I am told to contact the System Administrator.
4. Given I am the Finance Manager and my claim is above the threshold. When I submit it. Then both levels are assigned to my line manager, who approves only once.

### US-04 Approve, return, or reject

**Description:** As an approver, I want to see all the information and decide directly on the claim, so that it does not get stuck in email.

**Acceptance criteria:**

1. Given a claim is waiting for my approval. When I open it. Then I see the expense lines, receipts, flags, justifications, and the details of any matching line.
2. Given the claim still needs Level 2. When I approve it at Level 1. Then it stays in Pending Approval and is assigned to the Finance Manager.
3. Given I am the final approver. When I approve the claim. Then it moves to Finance Review.
4. Given a claim is waiting for my approval. When I return or reject it without a comment. Then the action is not accepted.

### US-05 Withdraw, edit, and resubmit

**Description:** As an employee, I want to edit and resubmit a claim, so that I do not have to start again.

**Acceptance criteria:**

1. Given my claim was returned. When I open it. Then I see the comment and can edit the claim.
2. Given I have edited a returned claim. When I resubmit it. Then it is checked again and approved again from Level 1.
3. Given my claim is in Pending Approval. When I withdraw it. Then it goes back to Draft and the approver can no longer act on it.
4. Given my claim is in Draft or Returned. When I cancel it. Then it moves to Cancelled and cannot be submitted again.

### US-06 Track a claim

**Description:** As an employee, I want to see where my claim is and who is handling it, so that I do not have to ask Finance.

**Acceptance criteria:**

1. Given I have claims in different statuses. When I open My Claims. Then each claim shows its status, total, and the person handling it.
2. Given a claim has gone through several steps. When I open its history. Then I see each action, who did it, when, and the comment.
3. Given a claim I am not allowed to see. When I open it through a link. Then the system denies access.

### US-07 Review a claim in Finance

**Description:** As a Finance Officer, I want to review a claim and decide on potential duplicates, so that only valid expenses are paid.

**Acceptance criteria:**

1. Given a claim has a potential duplicate without a decision. When I open it. Then the Verify button is locked.
2. Given every potential duplicate has the decision “Not a duplicate”. When I select Verify. Then the claim moves to Finance Verified and its export status is Not Exported.
3. Given a line has the decision “Confirmed duplicate”. When I handle the claim. Then Verify is locked and I can only return or reject the claim, with a comment.
4. Given the claim is mine, or I approved it. When I open it. Then I have no action buttons, and another Finance Officer reviews it.

### US-08 Export claims to accounting

**Description:** As a Finance Officer, I want to export a file and record the import result, so that I do not retype data and know which claims are booked.

**Acceptance criteria:**

1. Given I have selected eligible claims. When I create the file. Then the CSV file has one row per expense line and the export status is Pending Import Result.
2. Given a selected claim has no GL account code. When I create the file. Then that claim is excluded with a reason and the other claims are still exported.
3. Given a claim is in Pending Import Result. When I record “Imported”. Then its export status is Imported and it cannot be exported again.
4. Given a claim is in Pending Import Result. When I record “Not imported” with a reason. Then its export status is Import Failed, and it can be exported again or returned.

### US-09 Control payments

**Description:** As a Finance Officer, I want to record payments only for booked claims, so that nothing is paid by mistake or twice.

**Acceptance criteria:**

1. Given the export status is not Imported. When I open the claim. Then the Record payment button is locked, with a reason.
2. Given the export status is Imported. When I enter the date and reference and confirm. Then the claim moves to Paid.
3. Given the claim is already Paid. When I record the payment again from a page opened earlier. Then the action is refused and there is no second payment.
4. Given the claim is mine. When I open it. Then I have no Record payment button, and another Finance Officer records the payment.

### US-10 Receive email notifications

**Description:** As an approver or an employee, I want an email when a claim needs action or has a result, so that I do not miss it.

**Acceptance criteria:**

1. Given I am an approver of a claim. When it reaches me at Level 1 or Level 2. Then I receive an email with the claim ID and a link.
2. Given I submitted a claim. When it is returned, rejected, or paid. Then I receive an email with the comment or the payment date.

### US-11 Manage policy and approvers

**Description:** As a System Administrator, I want to change limits, thresholds, and line managers, so that the current policy is applied.

**Acceptance criteria:**

1. Given claims were submitted under the old threshold. When I change the Level 2 threshold. Then claims submitted later use the new threshold, and submitted claims keep their approval levels.
2. Given an employee has been assigned a new line manager. When the employee submits or resubmits a claim. Then it goes to the new line manager.
3. Given I have just changed a setting. When I open the change history. Then I see the old value, the new value, who changed it, and when.

## 5. Management in Jira

The backlog is managed in a Scrum project in Jira, with the epics, user stories, story points, and 3 sprints described in sections 2 and 3, plus a Sprint 0 for the BA analysis work. The Jira project is in Vietnamese.

### 5.1 Product Backlog

Sprint 0 contains the 6 BA analysis tasks and is in progress. Sprints 1, 2, and 3 contain the 11 user stories and have not started.

![Product backlog in Jira with Sprint 0 and 3 development sprints, epics, statuses, and story points](../../assets/common/jira-backlog.png)

*Figure 1. Product backlog in Jira, divided into sprints.*

### 5.2 Sprint 0 Board

The analysis, SRS, wireframes, and test cases are done. The user stories are developed only after the two remaining tasks are done.

![Sprint 0 board in Jira with the columns To Do, In Progress, and Done](../../assets/common/jira-board-sprint-0.png)

*Figure 2. Sprint 0 board in Jira.*

### 5.3 User Story Details

Each user story in Jira has a description, acceptance criteria, an epic, a sprint, story points, and a functional requirement label.

![User story US-01 in Jira with its acceptance criteria](../../assets/common/jira-user-story.png)

*Figure 3. US-01 Submit a claim, in Jira.*
