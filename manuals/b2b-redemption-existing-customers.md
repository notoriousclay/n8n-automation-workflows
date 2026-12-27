# DACH B2B Redemption Data – Existing Customers: Workflow Manual

Nov 28, 2026 · @Clarence Amoranto

## What it does

Once a month this workflow counts B2B voucher redemptions by campaign for existing customers (DE, AT, CH) in Databricks and writes the result to the Redemption Raw Data - Existing Customers tab of the DACH B2B Dashboard sheet. Each row is a campaign, with one column per calendar month (1 to 12). Because the query can be slow, the workflow waits and checks until Databricks has finished.

| Item | Detail |
| --- | --- |
| Trigger | Monthly at 09:00 (day of the month left at the default), or by hand with Execute workflow |
| Source | Databricks tables order_line_items, sales_order_voucher_codes, voucher_lookup and marketing_voucher_template_dimension: orders delivered from week 2023-W01 in the B2B Revenue (Auto-Cancel) and B2B Conversion channels |
| Output columns | country, vs_channel_category, vs_channel, campaign, and the monthly counts 1 to 12 |
| Destination | Google Sheet DACH B2B Dashboard, tab Redemption Raw Data - Existing Customers; rows matched on campaign |
| Run log | Google Sheet DACH | Daily Conversions | n8n Execution Logs, tab Execution-Logs |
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
| 5 | Append Rows | Adds or updates each row in the Redemption Raw Data - Existing Customers tab, matched on campaign. |
| 6 | Code in JavaScript, Append row in sheet | Counts the rows and adds a line to Execution-Logs. |

## Settings, risks and troubleshooting

Most changes are edits to the SQL in HTTP Request 01. One risk below comes from reading the configuration, so check it against the sheet.

| What | Where | Notes |
| --- | --- | --- |
| Run frequency | Trigger | Monthly at 09:00. |
| Which redemptions | SQL in HTTP Request 01 | Channels B2B Revenue (Auto-Cancel) and B2B Conversion; DE, AT, CH; deliveries from week 2023-W01. |
| Check interval | Wait | 15 seconds between status checks. |
| Destination | Append Rows | Tab Redemption Raw Data - Existing Customers of DACH B2B Dashboard; rows matched on campaign only. |
| Error handling | Workflow Settings | Error Logger. |

| What you see | Likely cause | What to do |
| --- | --- | --- |
| Rows overwrite each other | Matching uses campaign alone. The same campaign name in several countries or channels counts as one row | If the sheet should keep them apart, match on more columns or add a unique key to the query. |
| The run did not happen this month | The workflow was not active, or the schedule did not fire | Check the Active switch and the Executions tab; run it by hand if needed. |
| The run stops with “Databricks query ended with state ...” | The query ended as FAILED, CANCELED or CLOSED, and Query failed? stopped the run on purpose. A query that stays in another state, such as RUNNING, keeps the loop waiting. | Read the state in the error message and in Check Status, fix the query or the Databricks side, and run again. Error Logger records the failure. If a query hangs in RUNNING, stop the execution. |
| A campaign row is missing | The campaign has no redemption in the included channels or period | Check the channel and date filters in the SQL. |
| Authorization error | The Databricks token expired | Renew the Databricks header auth credential. |
