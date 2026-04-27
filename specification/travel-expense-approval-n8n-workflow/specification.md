# Specification: travel-expense-approval-n8n-workflow

> **Guidelines**: Read [guidelines.md](../guidelines.md) and [guidelines-n8n-workflow.md](../guidelines-n8n-workflow.md) before executing ANY tasks below. Follow all constraints described there throughout execution.

## Basic Setup

- [ ] Read the project input (`product-requirements-document.md` and `intent.md`)

## Workflow Design

- [ ] Invoke the `n8n-workflow` skill to write the workflow JSON
- [ ] Design one workflow file: `travel-expense-approval.n8n.json` covering the full approval lifecycle
- [ ] Workflow nodes must be laid out in logical execution order with clear node names matching the descriptions below

## Node: Trigger — Receive Expense Submission

- [ ] Add a **Webhook** node named `Receive Expense Submission`
  - Method: POST
  - Path: `/expense-approval`
  - Response mode: `lastNode`
  - Expected body fields: `expenseReportId` (string), `submitterId` (string), `submitterEmail` (string), `amount` (number), `currency` (string, expected `EUR`), `expenseReportUrl` (string)
- [ ] Add a **Set** node named `Extract Expense Data` immediately after the webhook to map and normalise incoming fields into the workflow data context:
  - `expenseReportId` ← `{{ $json.body.expenseReportId }}`
  - `submitterId` ← `{{ $json.body.submitterId }}`
  - `submitterEmail` ← `{{ $json.body.submitterEmail }}`
  - `amount` ← `{{ $json.body.amount }}`
  - `currency` ← `{{ $json.body.currency }}`
  - `expenseReportUrl` ← `{{ $json.body.expenseReportUrl }}`

## Node: Milestone M1 — Expense Received Log

- [ ] Add a **Code** node named `Log M1 Expense Received` after `Extract Expense Data`:
  ```js
  const item = $input.item.json;
  console.log(`M1.achieved: expense report ${item.expenseReportId} received from Concur, amount=${item.amount} EUR, submitter=${item.submitterId}`);
  return $input.all();
  ```

## Node: Threshold Evaluation (IF)

- [ ] Add an **IF** node named `Threshold Check (50 EUR)` after `Log M1 Expense Received`
  - Condition: `{{ $json.amount }}` **less than** `50`
  - True branch → auto-approve path
  - False branch → manager task path

## Node: Milestone M2 — Threshold Evaluated Log

- [ ] Add a **Code** node named `Log M2 Threshold Evaluated (Auto-Approve)` on the **True** output of the IF node:
  ```js
  const item = $input.item.json;
  console.log(`M2.achieved: threshold evaluation complete for expenseId=${item.expenseReportId}, decision=auto-approve`);
  return $input.all();
  ```
- [ ] Add a **Code** node named `Log M2 Threshold Evaluated (Route to Manager)` on the **False** output of the IF node:
  ```js
  const item = $input.item.json;
  console.log(`M2.achieved: threshold evaluation complete for expenseId=${item.expenseReportId}, decision=route-to-manager`);
  return $input.all();
  ```

## Node: Auto-Approve Branch (amount < 50 EUR)

- [ ] Add an **HTTP Request** node named `Auto-Approve via Concur API` after `Log M2 Threshold Evaluated (Auto-Approve)`:
  - Method: PATCH
  - URL: `{{ $vars.CONCUR_BASE_URL }}/api/expense/expensereport/v2.0/report/{{ $json.expenseReportId }}/workflowaction`
  - Body (JSON):
    ```json
    {
      "WorkflowAction": "Approve",
      "Comment": "Auto-approved: amount below 50 EUR threshold"
    }
    ```
  - Headers: `Content-Type: application/json`, `Accept: application/json`
  - Do NOT add credentials block — user configures OAuth2 in n8n UI
- [ ] Add a **Code** node named `Log M3 Auto-Approved` after `Auto-Approve via Concur API`:
  ```js
  const item = $input.item.json;
  console.log(`M3.achieved: expense ${item.expenseReportId} auto-approved (amount < 50 EUR)`);
  return $input.all();
  ```

## Node: Manager Task Branch (amount >= 50 EUR)

- [ ] Add an **HTTP Request** node named `Create Task Center Task` after `Log M2 Threshold Evaluated (Route to Manager)`:
  - Method: POST
  - URL: `{{ $vars.TASK_CENTER_BASE_URL }}/taskprovider/v1/tasks`
  - Body (JSON):
    ```json
    {
      "subject": "Expense Approval Required: {{ $json.expenseReportId }}",
      "description": "An expense report of {{ $json.amount }} EUR submitted by {{ $json.submitterId }} requires your approval.",
      "priority": "MEDIUM",
      "dueDate": null,
      "context": {
        "expenseReportId": "{{ $json.expenseReportId }}",
        "expenseReportUrl": "{{ $json.expenseReportUrl }}",
        "amount": "{{ $json.amount }}",
        "currency": "{{ $json.currency }}",
        "submitterId": "{{ $json.submitterId }}"
      }
    }
    ```
  - Headers: `Content-Type: application/json`, `Accept: application/json`
  - Do NOT add credentials block — user configures OAuth2/BTP destination in n8n UI
- [ ] Add a **Set** node named `Extract Task ID` after `Create Task Center Task`:
  - `taskId` ← `{{ $json.id }}` (or `{{ $json.taskId }}` — match Task Center API response field)
- [ ] Add a **Code** node named `Log M4 Task Created` after `Extract Task ID`:
  ```js
  const item = $input.item.json;
  console.log(`M4.achieved: Task Center task ${item.taskId} created for expenseId=${item.expenseReportId}, amount=${item.amount} EUR`);
  return $input.all();
  ```

## Node: Submitter Notification — Auto-Approved

- [ ] Add an **HTTP Request** node named `Notify Submitter (Auto-Approved)` after `Log M3 Auto-Approved`:
  - Method: POST
  - URL: `{{ $vars.NOTIFICATION_WEBHOOK_URL }}`
  - Body (JSON):
    ```json
    {
      "to": "{{ $json.submitterEmail }}",
      "subject": "Expense Approved: {{ $json.expenseReportId }}",
      "message": "Your expense report {{ $json.expenseReportId }} for {{ $json.amount }} EUR has been automatically approved. No further action is required."
    }
    ```
  - Note: Replace this node with an **Email** node or **Send Email (SMTP)** node if email sending is preferred over a webhook notification service

## Node: Submitter Notification — Pending Manager Review

- [ ] Add an **HTTP Request** node named `Notify Submitter (Pending Review)` after `Log M4 Task Created`:
  - Method: POST
  - URL: `{{ $vars.NOTIFICATION_WEBHOOK_URL }}`
  - Body (JSON):
    ```json
    {
      "to": "{{ $json.submitterEmail }}",
      "subject": "Expense Pending Approval: {{ $json.expenseReportId }}",
      "message": "Your expense report {{ $json.expenseReportId }} for {{ $json.amount }} EUR has been forwarded to your manager for approval. You will be notified once a decision is made."
    }
    ```

## Node: Error Handling

- [ ] Add an **Error Trigger** node named `On Workflow Error` (positioned separately, not in the main chain — it is a dedicated error handler)
- [ ] Add a **Code** node named `Log Workflow Error` connected to `On Workflow Error`:
  ```js
  const err = $input.item.json;
  console.error(`WORKFLOW_ERROR: node=${err.execution?.lastNodeExecuted}, error=${err.execution?.error?.message}, expenseId=${err.execution?.data?.resultData?.runData?.['Extract Expense Data']?.[0]?.data?.main?.[0]?.[0]?.json?.expenseReportId ?? 'unknown'}`);
  return $input.all();
  ```
- [ ] Add an **HTTP Request** node named `Send Error Alert` after `Log Workflow Error`:
  - Method: POST
  - URL: `{{ $vars.ERROR_ALERT_WEBHOOK_URL }}`
  - Body (JSON):
    ```json
    {
      "alert": "n8n Travel Expense Workflow Error",
      "details": "{{ $json.execution.error.message }}",
      "node": "{{ $json.execution.lastNodeExecuted }}"
    }
    ```

## Workflow Variables

- [ ] Document the following variables in a `README.md` at `assets/travel-expense-approval-n8n-workflow/`:
  | Variable | Description | Example |
  |---|---|---|
  | `CONCUR_BASE_URL` | SAP Concur API base URL | `https://us.api.concursolutions.com` |
  | `TASK_CENTER_BASE_URL` | SAP Task Center REST API base URL on BTP | `https://<subaccount>.task-center.cfapps.eu10.hana.ondemand.com` |
  | `NOTIFICATION_WEBHOOK_URL` | Notification endpoint (email service / webhook) | `https://api.sendgrid.com/v3/mail/send` |
  | `ERROR_ALERT_WEBHOOK_URL` | Operations alert webhook | `https://hooks.slack.com/services/...` |

## Write Workflow JSON

- [ ] Write all workflow JSON files to `assets/travel-expense-approval-n8n-workflow/n8n/workflows/` using the `n8n-workflow` skill
- [ ] Ensure `connections` in JSON reference nodes by `name`, not `id`
- [ ] Validate all workflow JSON files are well-formed
