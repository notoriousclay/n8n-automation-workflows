# DACH Influencer Daily Freebie Status – IG: Workflow Manual

Nov 28, 2026 · @Clarence Amoranto

## What it does

Every 8 hours this workflow rebuilds the Freebie Redemption Report: Voucher Prep tab. It reads the freebie voucher codes from the FREEBIES tab, asks Databricks which German orders used those codes, and writes the order details into the report tab. The tab is cleared first, so it always shows the latest picture and never accumulates old rows.

| Item | Detail |
| --- | --- |
| Trigger | Every 8 hours, or by hand with Execute workflow |
| Input | Voucher codes in the VOUCHER column of the FREEBIES tab of HELLOFRESH X Netzschreier |
| Source | Databricks tables order_line_items and sales_order_voucher_codes: orders for those codes in Germany that count as orders |
| Destination | Tab Freebie Redemption Report: Voucher Prep of HELLOFRESH X Netzschreier |
| Columns written | voucher_code, order_uuid, order_line_item_number, customer_uuid, create_date, expected_delivery_date, is_placed, is_delivered |
| Run log | Google Sheet DACH | Daily Conversions | n8n Execution Logs, tab Execution-Logs |
| Error workflow | Error Logger |
| Owner | Clarence Amoranto |

## How it works

workflow steps · 9 steps, 1 decision, 1 wait loop, 1 failure path

The tab is cleared before the query runs. If the query does not succeed, the tab stays empty until the next successful run.

| Step | Node | What it does |
| --- | --- | --- |
| 1 | Trigger | Starts the run every 8 hours. The manual trigger does the same on demand. |
| 2 | Clear Sheet | Empties the Freebie Redemption Report: Voucher Prep tab. |
| 3 | Get Row(s) | Reads the FREEBIES tab. |
| 4 | JavaScript 01 | Takes the VOUCHER column, drops blank cells, wraps each code in quotes and joins them into one list for the SQL. |
| 5 | HTTP Request 01 | Sends the SQL to Databricks with that list and waits up to 50 seconds. |
| 6 | Wait, Check Status, If | Waits 15 seconds, asks Databricks for the status, and continues only when it is SUCCEEDED; if the state is FAILED, CANCELED or CLOSED it goes to Query failed?, which stops the run with an error (node Stop: Query Failed); any other state waits again. |
| 7 | JavaScript 02 | Turns Databricks' column list and row list into one item per row. |
| 8 | Append Rows | Adds the rows to the report tab. |
| 9 | Code in JavaScript, Append row in sheet | Counts the rows and adds a line to Execution-Logs. |

## Settings, risks and troubleshooting

To add or remove voucher codes, edit the VOUCHER column of the FREEBIES tab. No change to the workflow is needed.

| What | Where | Notes |
| --- | --- | --- |
| Run frequency | Trigger | Currently every 8 hours. |
| Voucher codes | FREEBIES tab, column VOUCHER | Read on every run. The tab name ends with a space, so do not rename it. |
| Order filter | SQL in HTTP Request 01 | Germany only (DE), orders that count (include_ordercount = true), sorted by expected delivery date. |
| Query time limit | wait_timeout in HTTP Request 01 | 50 seconds, then the workflow waits and checks every 15 seconds. |
| Destination | Clear Sheet, Append Rows | Tab Freebie Redemption Report: Voucher Prep of HELLOFRESH X Netzschreier. |

| What you see | Likely cause | What to do |
| --- | --- | --- |
| The report tab is empty | The query failed or returned no rows after the tab was cleared | Check the latest execution and the Execution-Logs tab, then run it by hand. |
| The run stops with “Databricks query ended with state ...” | The query ended as FAILED, CANCELED or CLOSED, and Query failed? stopped the run on purpose. A query that stays in another state, such as RUNNING, keeps the loop waiting. | Read the state in the error message and in Check Status, fix the query or the Databricks side, and run again. Error Logger records the failure, and the report tab stays empty until a run succeeds. If a query hangs in RUNNING, stop the execution. |
| The query fails with a syntax error | A voucher code contains a single quote, which breaks the SQL list | Remove or fix that code in the FREEBIES tab. |
| A code shows no orders | The code has no German orders that count yet | Nothing to fix; it appears once an order uses it. |
| Authorization error | The Databricks token expired | Renew the credential Header Auth account 29. |
