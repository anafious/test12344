# Travel Expense Approval — n8n Workflow

## Overview

This n8n workflow automates travel expense approvals based on a 50 EUR threshold:

- **< 50 EUR** → Expense is **automatically approved**; submitter is notified immediately.
- **≥ 50 EUR** → Expense is **routed to the manager** via SAP Task Center for review. Submitter is notified of the manager's decision (approved or rejected).

## Workflow File

`n8n/workflows/travel-expense-approval.n8n.json`

## How to Import

1. Open your n8n instance.
2. Go to **Workflows → Import from File**.
3. Select `travel-expense-approval.n8n.json`.
4. Configure credentials (see below).
5. Activate the workflow.

## Credentials to Configure

After importing, configure the following credentials in the n8n **Credentials** panel and assign them to the relevant nodes:

| Node | Credential Type | Notes |
|---|---|---|
| `SAP Task Center` | `SAP Client Credentials` | OAuth2 credentials for SAP Task Center on BTP |
| `Send Error Alert` | `HTTP Request` (Header Auth or none) | Only if your alerting endpoint requires auth |

## Workflow Variables

Set these in n8n **Settings → Variables** (or use expressions):

| Variable | Description | Example Value |
|---|---|---|
| `ERROR_ALERT_WEBHOOK_URL` | Webhook URL for error alerts (e.g. Slack, Teams, PagerDuty) | `https://hooks.slack.com/services/...` |

## Webhook Trigger

The workflow starts when a POST request is received at:

```
POST <n8n-base-url>/webhook/travel-expense-approval-d242dd99-be2e-4603-b7ab-e03bbf5546a8
```

### Request Body (JSON)

```json
{
  "expenseReportId": "EXP-2026-001",
  "submitterId": "user123",
  "submitterEmail": "alex@example.com",
  "amount": 75.50,
  "currency": "EUR",
  "expenseReportUrl": "https://www.concursolutions.com/expense/reports/EXP-2026-001",
  "managerId": "manager456"
}
```

### Response Body (JSON)

```json
{
  "expenseReportId": "EXP-2026-001",
  "status": "approved",
  "message": "Your expense report EXP-2026-001 for 75.5 EUR has been approved by your manager."
}
```

## Milestone Logging

The workflow emits structured log messages at key milestones for observability:

| Milestone | Log Pattern |
|---|---|
| M1 — Expense Received | `M1.achieved: expense report {id} received, amount={amount} EUR, submitter={submitterId}` |
| M2 — Threshold Evaluated | `M2.achieved: threshold evaluation complete, decision=auto-approve\|route-to-manager` |
| M3 — Auto-Approved | `M3.achieved: expense {id} auto-approved (amount < 50 EUR)` |
| M4+M5 — Manager Decision | `M4.achieved + M5.achieved: manager decision recorded, decision=approved\|rejected` |
| Error | `WORKFLOW_ERROR: node={node}, error={message}` |

## Flow Diagram

```
Webhook ──► Extract Data ──► Log M1 ──► Threshold Check
                                              │
                          ┌───────────────────┴─────────────────────┐
                       < 50 EUR                                  ≥ 50 EUR
                          │                                          │
                   Log M2 (auto)                            Log M2 (manager)
                          │                                          │
                   Set Auto-Approved                         SAP Task Center
                          │                                          │
                   Log M3                                    Approval Decision
                          │                                    ┌─────┴──────┐
                          │                              Approved        Rejected
                          │                                 │                │
                          │                        Set Manager          Set Manager
                          │                          Approved              Rejected
                          │                                 │                │
                          │                          Log M4+M5         Log M4+M5
                          │                                 └──────┬─────────┘
                          └─────────────────────────────────────►Respond
                                                                    │
                                                            (submitter notified)

Error Trigger ──► Log Error ──► Send Error Alert
```
