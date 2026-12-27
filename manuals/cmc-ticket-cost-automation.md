# GMO CMC Ticket Cost Automation v1.1: Workflow Manual

Nov 28, 2026 · @Clarence Amoranto

## What it does

When a CMC cost ticket's description changes in Jira, this workflow reads the cost table in the description, adds its rows to the CMC_Tickets_Overview sheet, and waits for the sheet formulas to calculate the cost (Price HF). It then emails the approvers only if a row is new or its Price HF changed since the last email.

| Item | Detail |
| --- | --- |
| Trigger | Webhook (POST), called by a Jira Automation rule when a ticket is created or its description changes |
| Input | The table in the ticket description, with columns such as Channel, Market, Format, Specs, Concepts, Variants and Total # of assets |
| Sheets | CMC_Tickets_Overview: tab JIRA_Raw_Data receives every row sent; tab CMC_Tickets_Overview_v2 holds the calculated rows, including Price HF |
| Email | Gmail to two approvers. Subject "New CMC Cost" or "Updated CMC Cost" followed by the ticket summary, with an HTML table to review |
| Memory | The last emailed Price HF per ticket and row, kept in the workflow's saved data |
| Error workflow | Error Logger (ID L5hkyONlxZViccTe) |
| Owner | Clarence Amoranto |

## How it works

workflow steps · 8 steps, 1 decision

A row counts as the same row when all its columns match, ignoring Price HF and the columns that change on every Jira save. A new row means an email; so does a different Price HF on a known row.

| Step | Node | What it does |
| --- | --- | --- |
| 1 | Webhook | Receives the ticket data from the Jira Automation rule. |
| 2 | Code in JavaScript | Reads the ticket key, summary, status, assignee and dates, then parses the table in the description into one item per row. |
| 3 | Append row in sheet | Adds the rows to JIRA_Raw_Data. |
| 4 | Wait | Pauses 30 seconds so the formulas in the v2 tab can calculate. |
| 5 | Get row(s) in sheet | Reads the rows of this ticket from CMC_Tickets_Overview_v2. |
| 6 | Detect New Row / Price HF Change | Compares each row with the saved prices. Skips rows whose Price HF is empty or an error, and rows seen twice in one run. |
| 7 | New row or Price HF changed? | Passes only rows marked for sending. |
| 8 | Send a message | Emails the approvers a table of the rows to review. |
| 9 | Save Price HF Snapshot | After the email is sent, saves each emailed price. |

## Settings, risks and troubleshooting

The Jira Automation rule must call the production URL of the Webhook node and send the ticket data, including the description.

| What | Where | Notes |
| --- | --- | --- |
| Trigger URL | Webhook node | POST. The Jira Automation rule uses its production URL. |
| Wait time | Wait node | 30 seconds. The note on the canvas says 15 seconds, but the node is set to 30. |
| Columns ignored when comparing rows | IGNORE_COLUMNS in Detect New Row / Price HF Change | row_number, Price HF, Summary, Status, Assignee, Created, Updated. Add any other column that changes on every save. |
| Price column | PRICE_COLUMN in the same node | Price HF. |
| Recipients and subject | Send a message | Two approvers; subject "New" or "Updated" CMC Cost plus the ticket summary. |
| Test nodes | Get row(s) in sheet1, If | Not connected to the live path. They are for testing and can be removed. |
| Error handling | Workflow Settings | Error Logger (ID L5hkyONlxZViccTe) is set, so failed production runs are logged. |

| What you see | Likely cause | What to do |
| --- | --- | --- |
| No email after a change | No new row and no price change, or Price HF was not calculated within 30 seconds | Open the execution and read emailReason in the output of Detect New Row / Price HF Change. |
| An email for every row after the workflow was copied or re-imported | The saved prices live in the workflow's own data, which a copy does not carry | Expect one email per row once; later changes behave normally. |
| The same email twice | Two Jira saves arrived within about 40 seconds, or the workflow was run manually | Wait for the first run to finish before editing again. |
| JIRA_Raw_Data keeps growing | Every webhook appends its rows, even when nothing changed | Clean the tab from time to time, or switch the node to append or update. |
| Anyone with the URL can trigger it | The Webhook node has no authentication | Add header authentication to the node and the same header in the Jira rule. |
| A failed run is not in the log | The Error workflow setting was changed or removed, or the failure was a manual test run | In Workflow Settings, check that Error workflow is Error Logger (ID L5hkyONlxZViccTe). Only production runs are logged. |
