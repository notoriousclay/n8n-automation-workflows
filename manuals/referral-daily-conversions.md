# DACH Offline Daily Conversions – Referral: Workflow Manual

Nov 28, 2026 · @Clarence Amoranto

## What it does

Every 8 hours this workflow copies the last 90 days of freebie conversions for Germany, Austria and Switzerland from Databricks into the Raw_Data tab of the Freebies-Offline-Full-data-2025-Present sheet. Rows are matched on their ID, so an existing conversion is updated and never duplicated. Each run adds one line to the shared execution log.

The workflow name says Referral, but its query filters the channels Freebies and Freebies Offline. Check that this is what the report needs.

| Item | Detail |
| --- | --- |
| Trigger | Every 8 hours, or by hand with Execute workflow |
| Source | Databricks table marketing_attribution_conversions: activations, and reactivations not cancelled within 24 hours; DE, AT, CH; channels Freebies and Freebies Offline; last 90 days |
| Destination | Google Sheet Freebies-Offline-Full-data-2025-Present, tab Raw_Data |
| Run log | Google Sheet DACH | Daily Conversions | n8n Execution Logs, tab Execution-Logs |
| Credentials | Header Auth account 29 (Databricks), Google Sheets account 87 |
| Error workflow | Error Logger (ID L5hkyONlxZViccTe) |
| Owner | Clarence Amoranto |

## How it works

workflow steps · 6 steps, 1 early exit, 1 failure path

If Databricks returns no rows, the run ends quietly, so a missing log line means no data came back.

| Step | Node | What it does |
| --- | --- | --- |
| 1 | Trigger | Starts the run every 8 hours. The manual trigger does the same on demand. |
| 2 | HTTP Request 01 | Sends the SQL to Databricks and waits up to 30 seconds for the result. |
| 3 | JavaScript 01 | Turns Databricks' column list and row list into one item per row. |
| 4 | Append Rows | Adds or updates each row in the Raw_Data tab, matched on id. Columns: country, channel, voucher_code, fk_conversion_utc_date, iso_week, campaign, conversions, id. |
| 5 | Code in JavaScript | Counts the rows. |
| 6 | Append row in sheet | Adds a line to Execution-Logs: time, workflow name, Databricks status, rows processed. |

## Settings and troubleshooting

Most changes are edits to the SQL in HTTP Request 01 or to the schedule.

| What | Where | Notes |
| --- | --- | --- |
| Run frequency | Trigger node | Currently every 8 hours. |
| Which conversions | SQL in HTTP Request 01 | Channels Freebies and Freebies Offline; countries DE, AT, CH; the last 90 days. The campaign column comes from breakdown_value3. |
| Query time limit | wait_timeout in HTTP Request 01 | 30 seconds. A slower query returns no result, so nothing is written. |
| Destination | Append Rows | Tab Raw_Data of Freebies-Offline-Full-data-2025-Present; rows matched on id. |
| Run log | Append row in sheet | Rows Processed counts the rows written or updated, not only the new ones. |

| What you see | Likely cause | What to do |
| --- | --- | --- |
| No new log line after a run | Databricks returned no rows, or took longer than 30 seconds | Run it by hand and open HTTP Request 01 to read the status. |
| A conversion is missing | It is older than 90 days, or outside the channel or country filter | Adjust the SQL filter. |
| Duplicated rows | The id column was renamed or deleted in the sheet | Restore the column; matching depends on it. |
| Authorization error in HTTP Request 01 | The Databricks token expired | Renew the credential Header Auth account 29. |
| A failure is not in the error log | The Error workflow setting was changed or removed, or the failure was a manual test run | In Workflow Settings, check that Error workflow is Error Logger (ID L5hkyONlxZViccTe). Only production runs are logged. |
