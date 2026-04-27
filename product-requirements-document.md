# Product Requirements Document (PRD)

**Title:** Travel Expense Approval Workflow  
**Date:** 2026-04-26  
**Owner:** Finance / Procurement Operations  
**Solution Category:** n8n Workflow

---

## Product Purpose & Value Proposition

**Elevator Pitch:**  
Employees submit travel expenses, but every claim — large and small — goes through the same manual manager approval loop, creating unnecessary delays and administrative overhead. This n8n workflow auto-approves expenses below 50 EUR and routes only higher-value claims to managers via SAP Task Center, reducing approval cycle time and freeing up management bandwidth.

**Business Need:**  
Low-value travel expenses below 50 EUR do not justify the time and cost of a manual approval step. Routing all expense submissions through the same approval chain wastes manager time, delays reimbursements for employees, and creates bottlenecks in the finance process. An automated threshold-based routing rule eliminates this friction.

**Product Objectives (Prioritized):**
1. Automatically approve 100% of eligible travel expenses below 50 EUR without manual intervention.
2. Route expenses at or above 50 EUR to the responsible manager as a task in SAP Task Center.
3. Notify the expense submitter of the outcome (auto-approved or pending manager review) in real time.

---

## User Profiles & Personas

### Primary Persona: Alex — Travelling Employee

Alex is a 34-year-old sales consultant who travels frequently for client meetings. He submits travel expense reports after every trip — typically 3–8 claims per month, often for small amounts (train tickets, lunches, parking). He finds it frustrating when minor expenses worth less than a coffee sit in an approval queue for days. He expects prompt reimbursement and wants to spend zero time chasing approvals for small claims.

### Secondary Persona: Maria — Finance Manager / Approver

Maria is a 45-year-old finance manager who oversees expense approvals for a team of 30. She receives a high volume of approval tasks daily across multiple systems and struggles to distinguish which ones require genuine scrutiny. She needs a focused task view in SAP Task Center that surfaces only the expenses that warrant her attention — those above the policy threshold.

### Other User Types

- **Finance Controller**: Monitors overall approval workflow health and exception handling.
- **IT Administrator**: Manages n8n credentials, SAP Task Center API connectivity, and workflow maintenance.

---

## Goals and Non-Goals

### Goals (In Scope)

- Trigger the approval workflow when a new expense report is submitted (via Concur webhook or polling).
- Evaluate the total expense amount against the 50 EUR threshold.
- Auto-approve expenses below 50 EUR via the Concur Expense API.
- Create a manager approval task in SAP Task Center for expenses at or above 50 EUR.
- Notify the submitter of the approval outcome via email or notification.
- Handle workflow errors and log failures for monitoring.

### Non-Goals (Out of Scope)

- Building a custom expense submission UI — expense entry remains in SAP Concur.
- Multi-currency conversion logic beyond EUR (currency normalisation is out of scope for initial release).
- Per-category or per-cost-centre approval rules beyond the single 50 EUR threshold.
- Integration with SAP S/4HANA for accounting posting — the workflow only handles the approval decision.
- SAP Build Process Automation as the orchestration layer (n8n is the chosen engine).

---

## Requirements

### Must-Have Requirements

**REQ-01**: Expense Ingestion

- **Problem to Solve**: The workflow must know when a new expense report has been submitted and obtain the expense details (amount, submitter, expense ID).
- **User Story**: As a finance system, I need to receive new expense submissions from SAP Concur so that the approval logic can be triggered automatically.
- **Acceptance Criteria**:
  - Given a new expense report is submitted in Concur, when the n8n trigger fires (webhook or scheduled poll), then the expense amount, submitter ID, expense report ID, and currency are available in the workflow context.
- **Maps to Objective**: Objective 1 — auto-approve eligible expenses without manual intervention.
- **Priority Rank**: 1

---

**REQ-02**: Threshold Evaluation

- **Problem to Solve**: The workflow needs to branch based on whether the expense is below or at/above 50 EUR.
- **User Story**: As the workflow engine, I need to compare each expense total to 50 EUR so that the correct approval path is taken.
- **Acceptance Criteria**:
  - Given an expense with a total amount, when the IF node evaluates the amount, then expenses < 50 EUR route to the auto-approve branch and expenses ≥ 50 EUR route to the manager task branch.
- **Maps to Objective**: Objectives 1 and 2.
- **Priority Rank**: 2

---

**REQ-03**: Auto-Approval for Low-Value Expenses

- **Problem to Solve**: Expenses below 50 EUR should be approved immediately without any human action.
- **User Story**: As Alex (employee), I need my small expenses approved instantly so that my reimbursement is not delayed.
- **Acceptance Criteria**:
  - Given an expense with a total < 50 EUR, when the auto-approve node runs, then the Concur Expense API is called to set the approval status to "Approved" and the submitter receives a confirmation notification.
- **Maps to Objective**: Objective 1.
- **Priority Rank**: 3

---

**REQ-04**: Manager Task Creation in SAP Task Center

- **Problem to Solve**: Expenses at or above 50 EUR must reach the manager as a structured approval task in SAP Task Center.
- **User Story**: As Maria (finance manager), I need to receive a Task Center task for every expense above the threshold so that I can review and approve or reject it in a single place.
- **Acceptance Criteria**:
  - Given an expense with a total ≥ 50 EUR, when the manager task node runs, then a task is created in SAP Task Center containing the expense report ID, submitter name, amount, and a link to the expense report in Concur.
- **Maps to Objective**: Objective 2.
- **Priority Rank**: 4

---

**REQ-05**: Submitter Notification

- **Problem to Solve**: The submitter must know whether their expense was auto-approved or is pending manager review.
- **User Story**: As Alex, I need to receive a notification after submission so that I know the status of my expense without having to check Concur manually.
- **Acceptance Criteria**:
  - Given any completed approval routing (auto-approved or task created), when the notification node runs, then the submitter receives a message indicating the outcome and the expected next step.
- **Maps to Objective**: Objective 3.
- **Priority Rank**: 5

---

**REQ-06**: Error Handling

- **Problem to Solve**: If the Concur API or SAP Task Center API call fails, the failure must be captured and logged rather than silently dropped.
- **User Story**: As the IT administrator, I need workflow errors to be caught and logged so that I can identify and fix integration failures.
- **Acceptance Criteria**:
  - Given an API call failure, when the error trigger node fires, then the error details (node name, error message, expense ID) are logged and an alert is sent to the configured operations channel.
- **Maps to Objective**: All objectives (baseline reliability).
- **Priority Rank**: 6

---

## Solution Architecture

**Architecture Overview:**  
A single n8n workflow hosted on the n8n instance processes expense approval events. It integrates with SAP Concur (as the expense source) and SAP Task Center (as the approval task target) via REST API calls using HTTP Request nodes.

**Key Components:**

- **Trigger Node** – Webhook receiver or scheduled HTTP poll against the Concur Expense Report API for pending submissions.
- **IF Node (Threshold Check)** – Conditional branch: amount < 50 EUR → auto-approve; amount ≥ 50 EUR → manager task.
- **HTTP Request Node (Auto-Approve)** – Calls Concur Expense API PATCH endpoint to set approval status to Approved.
- **HTTP Request Node (Task Center)** – Calls SAP Task Center REST API to create a manager approval task.
- **Notification Node** – Sends an email or HTTP notification to the submitter with the approval outcome.
- **Error Trigger Node** – Catches all node-level errors, logs them, and raises an alert.

**Integration Points:**

- **SAP Concur Expense API**: Source of expense report data; also target for auto-approval status update. REST/OAuth2.
- **SAP Task Center REST API (BTP)**: Target for creating manager approval tasks. REST/OAuth2 via BTP destination.

**Deployment Environments:**

- **Development**: n8n dev instance with Concur sandbox and Task Center test tenant.
- **Production**: n8n production instance with live Concur and SAP Task Center BTP tenant.

---

### Automation & Agent Behaviour

**Automation Level:** Rule-based

**Actions the system performs without human approval:**

- Approve expense reports with a total < 50 EUR via Concur API.
- Send submitter notification upon auto-approval.
- Create SAP Task Center task for expenses ≥ 50 EUR.

**Actions that require human review or approval:**

- Manager must approve or reject expenses ≥ 50 EUR via SAP Task Center.

**Model or engine used:** n8n rule-based IF node (no AI/ML involved).

**Tools or connectors invoked:**

- Concur Expense Report API (read + write — approval status update)
- SAP Task Center REST API (write — task creation)
- Email / HTTP notification (write — notification only)

**Guardrails & fail-safes:**

- The workflow never modifies expense amounts — it only sets the approval status.
- If the Task Center API call fails, the expense is NOT auto-approved; an error is raised and the expense remains in pending state.
- If the Concur auto-approve API call fails, the error is logged and an alert is raised; the expense is not silently dropped.

---

## Milestones

### M1: Expense Received

- **Description**: A new expense report has been successfully ingested by the workflow trigger.
- **Achieved when**: Trigger fires and expense report data (ID, amount, submitter) is available in the workflow context.
- **Log on achievement**: `M1.achieved: expense report {expenseId} received from Concur, amount={amount} EUR, submitter={submitterId}`
- **Log on miss**: `M1.missed: trigger fired but expense data could not be parsed or was missing required fields`

### M2: Threshold Evaluated

- **Description**: The expense amount has been compared against the 50 EUR threshold and a routing decision has been made.
- **Achieved when**: IF node evaluation completes and routes to either the auto-approve or manager task branch.
- **Log on achievement**: `M2.achieved: threshold evaluation complete for expenseId={expenseId}, decision={auto-approve|route-to-manager}`
- **Log on miss**: `M2.missed: threshold evaluation failed for expenseId={expenseId}`

### M3: Auto-Approved

- **Description**: A low-value expense has been automatically approved via the Concur API.
- **Achieved when**: Concur API returns a success response for the approval status update.
- **Log on achievement**: `M3.achieved: expense {expenseId} auto-approved (amount < 50 EUR)`
- **Log on miss**: `M3.missed: Concur auto-approve API call failed for expenseId={expenseId}, error={error}`

### M4: Manager Task Created

- **Description**: A manager approval task has been created in SAP Task Center for a high-value expense.
- **Achieved when**: SAP Task Center API returns a success response with a task ID.
- **Log on achievement**: `M4.achieved: Task Center task {taskId} created for expenseId={expenseId}, amount={amount} EUR`
- **Log on miss**: `M4.missed: Task Center task creation failed for expenseId={expenseId}, error={error}`

### M5: Manager Decision Recorded

- **Description**: The manager has made an approval decision in SAP Task Center and the outcome has been recorded.
- **Achieved when**: SAP Task Center sends a callback or the workflow polls the task status and receives Approved/Rejected.
- **Log on achievement**: `M5.achieved: manager decision recorded for expenseId={expenseId}, decision={approved|rejected}`
- **Log on miss**: `M5.missed: no manager decision received within the expected timeframe for expenseId={expenseId}`

---

## Risks, Assumptions, and Dependencies

### Risks

- SAP Task Center REST API for task creation may require specific BTP entitlements and additional configuration not yet in place.
- Concur webhook availability depends on the organisation's Concur subscription tier; polling may be needed as a fallback.
- Currency handling: if expenses are submitted in a currency other than EUR, a conversion step will be required before threshold evaluation.

### Assumptions

- The organisation uses SAP Concur as the primary expense management system.
- SAP Task Center is provisioned and configured in the BTP subaccount with at least one active task provider.
- The expense report data returned by the Concur API includes a single total amount in EUR (or the base currency is EUR).
- Manager assignment is resolvable from the submitter's user record (organisational hierarchy).

### Dependencies

- Concur Expense API credentials (OAuth2 client ID/secret).
- SAP Task Center REST API credentials (BTP service binding or destination).
- n8n instance with HTTP Request nodes and credential store available.
