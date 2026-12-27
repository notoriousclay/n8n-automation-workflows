# Error Logger: Workflow Manual

Nov 28, 2026 · @Clarence Amoranto

## What it does

When another workflow fails, this workflow writes one line about the failure into the shared execution log. It only logs: it sends no email or Slack message, so a failure is seen only by reading the log.

| Item | Detail |
| --- | --- |
| Trigger | Error Trigger: runs when a workflow that names this one as its error workflow fails |
| Action | Adds a row to Google Sheet DACH | Daily Conversions | n8n Execution Logs, tab Execution-Logs |
| Row content | Timestamp, workflow name, Status Error, Rows Processed 0, and the error message |
| Credentials | Google Sheets account 87 |
| Owner | Clarence Amoranto |

## How it works

error logging · 3 steps, 1 exclusion

Only workflows that name this one in their settings are logged. All eight workflows documented here name this one.

| Workflow | Error workflow set in its settings | Logged here? |
| --- | --- | --- |
| DACH | Influencer | Daily Freebie Status - IG | L5hkyONlxZViccTe (this one) | Yes |
| DACH | B2B | Redemption Data - ACT & REA | L5hkyONlxZViccTe (this one) | Yes |
| DACH | B2B | Redemption Data - Existing Customers | L5hkyONlxZViccTe (this one) | Yes |
| DACH | Influencer | Daily Conversions - IG | L5hkyONlxZViccTe (this one) | Yes |
| DACH | Offline | Daily Conversions - Referral | L5hkyONlxZViccTe (this one) | Yes |
| DACH | Influencers | Daily Conversions - YT | L5hkyONlxZViccTe (this one) | Yes |
| DACH | Retail Media | Sampling Partner Onboarding Form | L5hkyONlxZViccTe (this one) | Yes |
| GMO | CMC Ticket Cost Automation v1.1 | L5hkyONlxZViccTe (this one) | Yes |

## Settings and troubleshooting

To log a workflow's failures here, open that workflow's Settings, choose Error workflow, and select Error Logger.

| What | Where | Notes |
| --- | --- | --- |
| Log destination | Append row in sheet node | Tab Execution-Logs of DACH | Daily Conversions | n8n Execution Logs. Rows are added below the last one. |
| Row fields | Append row in sheet node | Timestamp, Workflow Name, Status (always Error), Rows Processed (always 0), Error Message. |
| Success lines | Written by the daily workflows, not this one | They show the Databricks status, for example SUCCEEDED, and the real row count. |

| What you see | Likely cause | What to do |
| --- | --- | --- |
| A failure is not in the log | The workflow does not name this one, or the failure was a manual test run | Check the workflow's settings; only production runs are logged. |
| Nobody noticed a failure | This workflow only writes to the sheet and sends no alert | Read the log tab regularly, or add a Gmail or Slack node after Append row in sheet. |
| Two workflows show different error workflow IDs | IDs differ between copies of the workflow | Confirm the ID in each workflow's settings against this one (L5hkyONlxZViccTe). |
