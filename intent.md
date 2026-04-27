# Travel Expense Approval Workflow

Automated travel expense approval workflow using n8n that enforces a 50 EUR threshold rule — auto-approving low-value expenses and routing higher-value ones to managers via SAP Task Center.

## Business challenge

Finance and procurement teams face manual bottlenecks in reviewing all travel expense submissions regardless of amount. Low-value expenses below 50 EUR do not warrant manager review, yet they consume the same approval cycle time as larger claims. The goal is to auto-approve expenses below 50 EUR while routing those at or above 50 EUR to the responsible manager via SAP Task Center for review and decision.

## Key Milestones

1. **Expense Received** – A new travel expense report or claim is submitted and picked up by the workflow trigger.
2. **Threshold Evaluated** – The expense amount is compared against the 50 EUR threshold.
3. **Auto-Approved** – Expenses below 50 EUR are automatically approved and the submitter is notified.
4. **Manager Task Created** – Expenses at or above 50 EUR are routed to SAP Task Center as a manager approval task.
5. **Manager Decision Recorded** – Manager approves or rejects the expense; the outcome is written back to the source system.

## Business Architecture (RBA)

### End-to-End Process

Travel to Reimburse (TravelToReimburseBPV2324)

### Process Hierarchy

```
Travel to Reimburse (E2E)
└── Travel to Report (Phase)
    └── Manage travel and expense related requests (Sub-Process)
        └── Manage and process travel and expense request (BA-2952_001)
```

### Summary

The challenge maps directly to the "Manage travel and expense related requests" sub-process within the Travel to Reimburse E2E process, which governs the end-to-end lifecycle of expense submission, validation, and approval.

## Fit Gap Analysis

| Requirement (business) | Standard asset(s) found | Gap? | Notes / assumptions |
| ---------------------- | ----------------------- | ---- | ------------------- |
| Receive and evaluate expense submissions | Concur Expense – Travel and Expense Compliance Validation (SC1394) | No | Concur handles native compliance validation; n8n triggers from its API or webhook |
| Auto-approve expenses below 50 EUR | Concur Expense – standard approval workflow config | Yes | Concur's native threshold-based auto-approval is limited; n8n provides the conditional branching logic |
| Route expenses ≥ 50 EUR to manager | SAP Task Center (via BTP) | No | SAP Task Center supports cross-system task routing; available in the landscape via SAP BTP |
| Manager approval / rejection decision | SAP Task Center + Concur callback | Maybe | Requires SAP Task Center REST API to create tasks and a callback mechanism to write the decision back |
| Notification to submitter | n8n HTTP/email node | Yes | No dedicated notification capability found in landscape; n8n handles this natively |

### Key findings

- SAP Concur (Concur Expense / Concur Request) is the standard product covering travel and expense management — it should serve as the expense data source.
- The landscape includes **SAP S/4HANA On Premise** (active, functionally perfect) and **SAP Build Process Automation** (active, business-critical) — both are potential back-end systems where approval status can be recorded.
- **SAP Task Center** is available on SAP BTP and integrates with Concur and S/4HANA for unified task management; it is the target for manager approval tasks.
- Concur's native auto-approval rules cover some threshold scenarios, but the explicit 50 EUR conditional routing to SAP Task Center requires a custom orchestration layer — best handled by n8n.
- The workflow steps are fully defined (trigger → evaluate → branch → auto-approve or create task → notify), making this an n8n Workflow solution with no open-ended reasoning required.

## Recommendations

### n8n Workflow for Travel Expense Threshold-Based Approval

#### Executive Summary

Implement an n8n workflow that polls or receives expense events from SAP Concur, evaluates the 50 EUR threshold, auto-approves low-value expenses via the Concur API, and creates manager approval tasks in SAP Task Center for higher-value expenses.

#### Recommended Solution

An **n8n Workflow** (.n8n.json) composed of the following nodes:
1. **Trigger** – Webhook or scheduled HTTP poll against the Concur Expense Report API to fetch pending expense reports.
2. **Expense Amount Check** – IF node comparing total expense amount against 50 EUR.
3. **Auto-Approve Branch** – HTTP Request node calling the Concur Expense Report API to set the approval status to "Approved".
4. **Manager Task Branch** – HTTP Request node calling the SAP Task Center REST API to create a new approval task, supplying expense ID, amount, submitter, and manager recipient.
5. **Notification** – HTTP or email node informing the submitter of the auto-approval outcome or that their expense is pending manager review.
6. **Error Handling** – Error trigger node to catch and log failures.

#### Recommended solution category

n8n Workflow

#### Intent fit
90%
