# DACH B2B Redemption Data – ACT & REA: Workflow Manual

Nov 28, 2026 · @Clarence Amoranto

## What it does

Once a month this workflow pulls per-customer data for B2B activations and reactivations (DE, AT, CH) from Databricks into the Redemption Raw Data - ACT & REA tab of the DACH B2B Dashboard sheet. Customers are matched on customer_uuid, so existing rows are updated and none are duplicated. Because the query can be slow, the workflow waits and checks until Databricks has finished.

| Item | Detail |
| --- | --- |
| Trigger | Monthly at 09:00 (day of the month left at the default), or by hand with Execute workflow |
| Source | Databricks Morpheus tables historical_predictions and predictions: customers from the channels B2B Conversion and B2B Revenue who converted from 2026-01-01, with first box type, boxes after 6 and 10 weeks, actual order value and the 52-week predictions |
| Destination | Google Sheet DACH B2B Dashboard, tab Redemption Raw Data - ACT & REA |
| Run log | Google Sheet DACH | Daily Conversions | n8n Execution Logs, tab Execution-Logs |
| Credentials | Databricks header auth, Google Sheets account 87 |
| Error workflow | Error Logger |
| Owner | Clarence Amoranto |

## How it works

workflow steps · 7 steps, 1 decision, 1 wait loop, 1 failure path

The loop waits 15 seconds and checks again until Databricks reports the query as finished. If the query ends as FAILED, CANCELED or CLOSED, the run stops with an error that Error Logger records. Otherwise the result is reshaped and written.

| Step | Node | What it does |
| --- | --- | --- |
| 1 | Trigger | Starts the run once a month at 09:00. The manual trigger does the same on demand. |
| 2 | HTTP Request 01 | Sends the SQL to Databricks, which returns a statement ID. |
| 3 | Wait, Check Status, If | Waits 15 seconds, asks Databricks for the status, and continues only when it is SUCCEEDED; if the state is FAILED, CANCELED or CLOSED it goes to Query failed?, which stops the run with an error (node Stop: Query Failed); any other state waits again. |
| 4 | JavaScript 01 | Turns Databricks' column list and row list into one item per row. |
| 5 | Append Rows | Adds or updates each row in the Redemption Raw Data - ACT & REA tab, matched on customer_uuid. |
| 6 | Code in JavaScript, Append row in sheet | Counts the rows and adds a line to Execution-Logs. |

## Settings, risks and troubleshooting

Most changes are edits to the SQL in HTTP Request 01.

| What | Where | Notes |
| --- | --- | --- |
| Run frequency | Trigger | Monthly at 09:00. |
| Which customers | SQL in HTTP Request 01 | Channels B2B Conversion and B2B Revenue; DE, AT, CH; conversion dates from 2026-01-01. Change the start date at the new year. |
| Check interval | Wait | 15 seconds between status checks. |
| Destination | Append Rows | Tab Redemption Raw Data - ACT & REA of DACH B2B Dashboard; rows matched on customer_uuid. |
| Error handling | Workflow Settings | Error Logger. |

| What you see | Likely cause | What to do |
| --- | --- | --- |
| The run did not happen this month | The workflow was not active, or the schedule did not fire | Check the Active switch and the Executions tab; run it by hand if needed. |
| The run stops with “Databricks query ended with state ...” | The query ended as FAILED, CANCELED or CLOSED, and Query failed? stopped the run on purpose. A query that stays in another state, such as RUNNING, keeps the loop waiting. | Read the state in the error message and in Check Status, fix the query or the Databricks side, and run again. Error Logger records the failure. If a query hangs in RUNNING, stop the execution. |
| Customers from last year are missing | The SQL only includes conversions from 2026-01-01 | Move the start date in both date filters of the SQL. |
| Duplicated rows | The customer_uuid column was renamed or deleted in the sheet | Restore the column; matching depends on it. |
| Authorization error | The Databricks token expired | Renew the Databricks header auth credential. |
