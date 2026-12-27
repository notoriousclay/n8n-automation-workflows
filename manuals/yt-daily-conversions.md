# DACH Influencers Daily Conversions – YT: Workflow Manual

Nov 28, 2026 · @Clarence Amoranto

## What it does

Every 8 hours this workflow pulls per-customer conversion and value metrics for YouTube influencer customers (DE, AT, CH) from Databricks and writes them to the DATABRICKS tab of the YT Working Sheet - Inhouse. Customers are matched on customer_uuid, so existing rows are updated and none are duplicated. Because the query can be slow, the workflow waits and checks until Databricks has finished.

| Item | Detail |
| --- | --- |
| Trigger | Every 8 hours, or by hand with Execute workflow |
| Source | Databricks Morpheus tables historical_predictions and predictions: customers from the channels Influencer Performance and Influencer, split YouTube, with first box type, boxes after 6 and 10 weeks, actual order value and the 52-week predictions |
| Destination | Google Sheet YT Working Sheet - Inhouse, tab DATABRICKS |
| Run log | Google Sheet DACH | Daily Conversions | n8n Execution Logs, tab Execution-Logs |
| Credentials | Databricks header auth, Google Sheets account 87 |
| Error workflow | Error Logger (ID L5hkyONlxZViccTe) |
| Owner | Clarence Amoranto |

## How it works

workflow steps · 9 steps, 1 decision, 1 wait loop

The loop waits 15 seconds and checks again until Databricks reports the query as finished. If the query ends as FAILED, CANCELED or CLOSED, the run stops with an error that Error Logger records. Otherwise the result is downloaded, turned into rows, formatted and written.

| Step | Node | What it does |
| --- | --- | --- |
| 1 | Schedule Trigger | Starts the run every 8 hours. The manual trigger does the same on demand. |
| 2 | HTTP Request - Databricks 01 | Sends the SQL to Databricks, which returns a statement ID. |
| 3 | Wait | Pauses 15 seconds, because some queries take time to load. |
| 4 | Check Status | Asks Databricks for the state of that statement. |
| 5 | If | Continues when the state is SUCCEEDED; if the state is FAILED, CANCELED or CLOSED it goes to Query failed?, which stops the run with an error (node Stop: Query Failed); any other state goes back to Wait. |
| 6 | HTTP Request - Databricks 02 | Downloads the result. |
| 7 | JavaScript 02 | Turns Databricks’ column list and row list into one item per row. |
| 8 | JavaScript 01 | Swaps dots for commas in four number columns and rounds net_ccv_pred_52w to 2 decimals. It runs after JavaScript 02, so the rows already exist. |
| 9 | Append Rows | Adds or updates each row in the DATABRICKS tab, matched on customer_uuid. |
| 10 | Code in JavaScript, Append row in sheet | Counts the rows and adds a line to Execution-Logs. |

## Settings, risks and troubleshooting

Most changes are edits to the SQL in HTTP Request - Databricks 01. Three risks below come from reading how the nodes are wired, so check them against a real run.

| What | Where | Notes |
| --- | --- | --- |
| Run frequency | Schedule Trigger | Currently every 8 hours. |
| Which customers | SQL in HTTP Request - Databricks 01 | Channels Influencer Performance and Influencer, split YouTube, DE, AT, CH, conversion dates 2024-01-01 to 2029-12-31. |
| Check interval | Wait | 15 seconds between status checks. |
| Number format | JavaScript 01 | Columns aov_actual, boxes_total, boxes_predicted_52w, net_ccv_pred_52w. |
| Destination | Append Rows | Tab DATABRICKS of YT Working Sheet - Inhouse; rows matched on customer_uuid. |
| Error handling | Workflow Settings | Error Logger (ID L5hkyONlxZViccTe) is set, so failed production runs are logged, including query failures stopped by Stop: Query Failed. |

| What you see | Likely cause | What to do |
| --- | --- | --- |
| Numbers show dots, not commas | JavaScript 01 (formatting) ran before JavaScript 02 (rows). In the current version it runs after. | Check the order: HTTP Request - Databricks 02, JavaScript 02, JavaScript 01, Append Rows. Then test a run. |
| The run stops with “Databricks query ended with state ...” | The query ended as FAILED, CANCELED or CLOSED, and Query failed? stopped the run on purpose. A query that stays in another state, such as RUNNING, keeps the loop waiting. | Read the state in the error message and in Check Status, fix the query or the Databricks side, and run again. Error Logger records the failure. If a query hangs in RUNNING, stop the execution. |
| Rows missing at the end of a large result | Databricks can split a large result into chunks, and only the first is read | Check the chunk information in HTTP Request - Databricks 02. |
| A failure appears nowhere | The Error workflow setting was removed or points to a different ID, or the failure was a manual test run | In Settings, check that Error workflow is Error Logger (L5hkyONlxZViccTe). Only production runs are logged. |
| Authorization error | The Databricks token expired | Renew the Databricks header auth credential. |
