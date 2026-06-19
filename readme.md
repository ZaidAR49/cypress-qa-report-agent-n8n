# 🤖 cypress-qa-report-agent-n8n

An AI-powered n8n automation workflow that listens for Cypress test run results via a GitHub Actions webhook, parses the raw terminal log using an AI Agent (GPT-5-mini), writes structured test results row-by-row into a Google Sheets QA report, and dispatches smart notifications to Slack and Gmail based on whether the suite passed or failed.

---

## 📋 Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Node Architecture](#node-architecture)
- [Tech Stack](#tech-stack)
- [Google Sheets Schema](#google-sheets-schema)
- [Prerequisites](#prerequisites)
- [Setup & Installation](#setup--installation)
- [Configuration](#configuration)
- [Notification Behavior](#notification-behavior)
- [Output & Response Schema](#output--response-schema)
- [Edge Cases & Fallbacks](#edge-cases--fallbacks)
- [Repository Info](#repository-info)

---

## Overview

This workflow automates the entire QA reporting cycle after a Cypress test suite runs in CI. Instead of manually copying test results into a spreadsheet or writing custom scripts, this pipeline:

1. Receives the raw Cypress terminal output from GitHub Actions via webhook.
2. Uses an AI Agent to deterministically parse the log and extract per-spec metrics.
3. Appends one row per spec file to a Google Sheet — plus a computed TOTALS row.
4. Formats a human-readable summary message.
5. Routes notifications: failures trigger both a Slack alert **and** a Gmail alert; passes trigger Slack only.

**Reporter:** Zaid Ashraf Radaideh (configured in the AI Agent prompt)

---

## How It Works

```
GitHub Actions (Cypress Run Completes)
              │
              ▼ POST /webhook
    [GitHub Actions Webhook Trigger]
              │
              ▼
       [AI Agent — QA Report Agent]
       (Parses Cypress log, extracts
        per-spec data, appends rows
        one-by-one to Google Sheets)
              │
              ▼
       [QA Message — JavaScript Node]
       (Parses AI JSON output, builds
        formatted_message + isFailed flag)
              │
              ▼
           [If Node]
          /         \
    isFailed=true   isFailed=false
        │                 │
        ▼                 ▼
  [Gmail Alert]     [Slack Notification]
        +
  [Slack Notification]
```

---

## Node Architecture

| Node | Type | Role |
|---|---|---|
| **GitHub Actions** | Webhook (POST) | Entry point — receives the Cypress terminal log from GitHub Actions as `body.text_result` |
| **AI Agent** | LangChain AI Agent | Core processing node — parses the Cypress log, extracts per-spec results, and calls the Google Sheets tool once per row |
| **OpenAI Chat Model** | `gpt-5-mini` | Language model powering the AI Agent |
| **Append row in sheet** | Google Sheets Tool | Appends one structured row per spec file (+ one TOTALS row) to the QA report spreadsheet |
| **QA Message** | JavaScript Code | Parses the AI Agent's JSON output and produces a `formatted_message` string and `isFailed` boolean |
| **If** | Conditional | Routes flow: `isFailed = true` → Gmail + Slack; `isFailed = false` → Slack only |
| **Send a message** | Slack | Posts the QA summary to the configured Slack channel |
| **Send a message1** | Gmail | Sends a styled HTML failure alert email to `zaidradaideh.dev@gmail.com` |

---

## Tech Stack

| Component | Technology |
|---|---|
| Workflow Engine | [n8n](https://n8n.io/) |
| Trigger | GitHub Actions → n8n Webhook (HTTP POST) |
| AI Model | OpenAI `gpt-5-mini` |
| Test Framework | [Cypress](https://www.cypress.io/) (log source) |
| Report Storage | Google Sheets (`Daily Test` sheet) |
| Notifications | Slack + Gmail |
| Scripting | JavaScript (n8n Code node) |

---

## Google Sheets Schema

The AI Agent appends data to the **"Daily Test"** sheet of the connected Google Sheets document. Each Cypress spec file produces one row, followed by a final TOTALS row.

| Column | Type | Notes |
|---|---|---|
| **Date** | string (YYYY-MM-DD) | Populated on the **first spec row only**; blank on all subsequent rows |
| **Reporter** | string | `"Zaid Ashraf Radaideh"` on the **first spec row only**; blank on all subsequent rows |
| **Test Case** | string | Full spec file path (e.g. `1-getting-started/todo.cy.js`), or `"TOTALS"` for the final row |
| **Status** | string | `"Passed"` or `"Failed"` |
| **Duration** | string | As it appears in the log (e.g. `"00:02"`); summed as `MM:SS` for TOTALS |
| **Total Tests** | integer | Count of all tests in the spec |
| **Passing** | integer | Count of passing tests |
| **Failing** | integer | Count of failing tests |
| **Pending** | integer | Count of pending tests |
| **Skipped** | integer | Count of skipped tests |
| **Notes** | string | Empty `""` if Passed; one-sentence failure description if Failed |

> **Important:** The AI Agent always uses the **final summary table** at the bottom of the Cypress log as the authoritative data source — never the per-spec result blocks mid-log.

---

## Prerequisites

Before importing and running this workflow, you will need:

- **n8n instance** (self-hosted or cloud) running version 1.0+
- **OpenAI API Key** — [platform.openai.com](https://platform.openai.com/)
- **Google Sheets OAuth2** — A Google account with access to the target spreadsheet
- **Slack Bot Token** — A Slack app with `chat:write` permissions in the target channel
- **Gmail OAuth2** — A Gmail account for sending failure alert emails
- **GitHub Actions** configured to POST Cypress results to the n8n webhook URL

---

## Setup & Installation

### 1. Import the Workflow

1. Open your n8n instance.
2. Go to **Workflows → Import from File**.
3. Upload `QA_Agent_Reports.json`.

### 2. Configure Credentials

Set up four credentials in n8n (**Settings → Credentials → New**):

**OpenAI:**
- Type: **OpenAI API**
- Enter your OpenAI API key.

**Google Sheets:**
- Type: **Google Sheets OAuth2 API**
- Complete the OAuth2 flow with your Google account.

**Slack:**
- Type: **Slack API**
- Enter your Slack Bot OAuth token.

**Gmail:**
- Type: **Gmail OAuth2 API**
- Complete the OAuth2 flow with your Gmail account.

### 3. Link Credentials to Nodes

After import, open each node and assign the correct credential:
- **AI Agent / OpenAI Chat Model** → OpenAI credential
- **Append row in sheet in Google Sheets** → Google Sheets credential
- **Send a message** (Slack) → Slack credential
- **Send a message1** (Gmail) → Gmail credential

### 4. Set Up the Google Sheet

1. Create or open your Google Sheets document.
2. Name the first sheet `Daily Test`.
3. Add these column headers in row 1:
   `Date` | `Reporter` | `Test Case` | `Status` | `Duration` | `Total Tests` | `Passing` | `Failing` | `Pending` | `Skipped` | `Notes`
4. Copy the Spreadsheet ID from the URL and update the **Append row in sheet** node if needed.

### 5. Configure GitHub Actions

Add a step to your Cypress GitHub Actions workflow to POST the terminal log to n8n after tests complete:

```yaml
- name: Send results to n8n QA Agent
  if: always()
  run: |
    curl -X POST \
      -H "Content-Type: application/json" \
      -d "{\"text_result\": $(cypress run 2>&1 | jq -Rs .)}" \
      https://your-n8n-instance.com/webhook/6abbfb4c-547d-4b84-8887-8364708f3bf3
```

> Replace the webhook URL with your actual n8n instance URL. The webhook path is `6abbfb4c-547d-4b84-8887-8364708f3bf3` as defined in the workflow.

### 6. Update Notification Targets

- **Slack channel ID:** In the **Send a message** node, update the `channelId` to your target Slack channel.
- **Gmail recipient:** In the **Send a message1** node, update the `sendTo` field if needed (currently `zaidradaideh.dev@gmail.com`).

### 7. Activate the Workflow

Toggle the workflow to **Active** in n8n.

---

## Configuration

### AI Agent Behavior Rules

The AI Agent is highly constrained to ensure deterministic, accurate output:

- **Data source:** Only the Cypress **final summary table** (`Run Finished` block) is used for numeric data — never mid-log result blocks.
- **Row ordering:** Rows are appended in the exact order specs appear in the log.
- **One call per row:** The Google Sheets tool is called exactly once per spec, then once for TOTALS. Batching is not permitted.
- **Date/Reporter logic:** Only the first spec row receives the date and reporter name. All subsequent rows (including TOTALS) leave these fields blank for visual grouping in the sheet.
- **Failure notes:** A concise one-sentence description is extracted from the log body for any failing spec. Passing specs always have an empty `Notes` field.
- **Max iterations:** Set to `100` to handle large test suites with many spec files.

### Model

| Node | Model | Notes |
|---|---|---|
| AI Agent | `gpt-5-mini` | Can be upgraded to `gpt-5` or `gpt-4o` for more complex logs |

---

## Notification Behavior

After the AI Agent writes to Google Sheets, the **QA Message** JavaScript node parses the result and sets two values:

- `formatted_message` — a human-readable Slack/email message
- `isFailed` — `true` if any tests failed OR if the agent returned an error

| Condition | Slack | Gmail |
|---|---|---|
| All tests passed (`isFailed = false`) | ✅ Success message sent | ❌ No email |
| Tests failed or error (`isFailed = true`) | ⚠️ Alert message sent | ✅ Styled HTML alert sent |

**Slack success message example:**
```
✅ All tests passed successfully!

The QA report for 2025-06-19 is complete.
Total tests executed: 42.
Everything is running smoothly! 🚀
You can check the detailed report here:
https://docs.google.com/spreadsheets/d/...
```

**Gmail failure email:**
- Subject: `Quality Assurance Report alert`
- Includes: run date, failure count, error reason, and a direct link to the GitHub Actions dashboard.

---

## Output & Response Schema

After all Google Sheets rows are written successfully, the AI Agent returns:

```json
{
  "status": "success",
  "data": {
    "rows_written": 6,
    "specs_processed": 5,
    "overall_status": "Passed",
    "total_tests": 42,
    "total_passing": 42,
    "total_failing": 0,
    "run_date": "2025-06-19"
  },
  "err": null,
  "meta": {
    "tool_used": "Append row in sheet in Google Sheets",
    "warnings": []
  }
}
```

| Field | Description |
|---|---|
| `status` | `"success"` or `"error"` |
| `rows_written` | Total rows appended including the TOTALS row |
| `specs_processed` | Number of spec file rows (excludes TOTALS) |
| `overall_status` | `"Passed"` if `total_failing = 0`, otherwise `"Failed"` |
| `run_date` | Date of the test run in `YYYY-MM-DD` format |
| `err` | `null` on success; error reason string on failure |
| `meta.warnings` | Array of any parsing issues encountered; `[]` if clean |

---

## Edge Cases & Fallbacks

| Scenario | Behavior |
|---|---|
| `text_result` is missing or empty | Returns `{ "status": "error", "reason": "missing_field:text_result", "data": null }` |
| Final summary table not found in log | Returns `{ "status": "error", "reason": "parse_failure:summary_table_not_found", "data": null }` |
| A spec row is missing a numeric value | Uses `0` for that integer; adds a warning to `meta.warnings` |
| A Google Sheets tool call fails | Stops immediately; does not retry; does not append remaining rows |
| Row count from log ≠ successful tool calls | Returns `{ "status": "error", "reason": "row_count_mismatch", "data": null }` |
| All agents return uncertainty language | Score defaults to 5; `meta.warnings` notes insufficient data |
| `isFailed = true` in QA Message node | Triggers both Slack alert and Gmail failure email |

---

## Repository Info

**Recommended GitHub Repository Name:**
```
cypress-qa-report-agent-n8n
```

**Recommended Description:**
```
An n8n workflow that automatically parses Cypress terminal logs via GitHub Actions webhook, uses an AI Agent (GPT-5-mini) to extract test results, writes structured reports to Google Sheets row-by-row, and routes pass/fail notifications to Slack and Gmail.
```

**Suggested GitHub Topics/Tags:**
`n8n` `automation` `cypress` `qa-automation` `testing` `google-sheets` `github-actions` `openai` `slack` `gmail` `ai-agents` `test-reporting`

---

## Disclaimer

This workflow depends on the structure of the Cypress terminal log remaining consistent. Changes to the Cypress output format or the `Run Finished` summary table layout may require updates to the AI Agent system prompt.
