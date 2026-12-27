# DACH Retail Media Sampling Partner Onboarding Form: Workflow Manual

Nov 28, 2026 · @Clarence Amoranto

## What it does

Every 8 hours this workflow checks four Google Sheet tabs that collect answers from the sampling partner onboarding forms. For each new answer it creates a Jira ticket, writes the ticket ID back into that row, and emails the sampling team a link to the ticket.

| Item | Detail |
| --- | --- |
| Trigger | Every 8 hours. The manual trigger starts only the Recipe Integrations branch. |
| Inputs | Tabs Sampling without Survey, Sampling with Survey and Recipe Integrations of HelloFresh | Partner Onboarding Form (Responses), and tab Form responses 1 of HelloFresh CH | Sampling Partner Onboarding Form CH (Responses) |
| What counts as new | A row whose Jira_Ticket_ID cell is empty |
| Jira ticket | Project Growth Marketing Operations, issue type Sampling - Partner Onboarding, title = company name, assigned to one fixed person |
| Email | Subject "New Sampling Onboarding Form Filled In", sent to two recipients set in each Gmail node |
| Error workflow | Error Logger (ID L5hkyONlxZViccTe) |
| Owner | Clarence Amoranto |

## How it works

four form tabs, one repeated chain · 3 steps

Writing the ticket ID into the row is what marks an answer as handled. The next run skips it because Jira_Ticket_ID is no longer empty.

| Step | Nodes | What they do |
| --- | --- | --- |
| 1 | Schedule Trigger | Starts the four branches every 8 hours. |
| 2 | Sampling without Survey, Sampling with Survey, Sampling with Survey CH, Sampling with Recipe Integration | Each reads its tab and keeps only rows whose Jira_Ticket_ID is empty. |
| 3 | Create an issue, 1, 2, 3 | One Jira ticket per new row, in the project Growth Marketing Operations with the title taken from Company name. |
| 4 | Update row in sheet, 1, 2, 3 | Writes the new ticket key into Jira_Ticket_ID of that row, found by its row number. |
| 5 | Send a message, 1, 2, 3 | Emails the team with the link https://hellofresh.atlassian.net/browse/ plus the ticket key. |

## Settings, risks and troubleshooting

The four branches are separate copies, so any change to the ticket or the email must be made four times.

| What | Where | Notes |
| --- | --- | --- |
| Run frequency | Schedule Trigger | Currently every 8 hours, so a new answer can wait up to 8 hours for its ticket. |
| What counts as new | Filter on Jira_Ticket_ID in the four read nodes | An empty cell means the answer has no ticket yet. |
| Ticket project, type, title, assignee | Create an issue, 1, 2, 3 | Project Growth Marketing Operations, type Sampling - Partner Onboarding, title from Company name, one fixed assignee and a greeting in the description. |
| Email recipients and text | Send a message, 1, 2, 3 | Two recipients and the subject "New Sampling Onboarding Form Filled In" in each. |
| Ticket ID column | Update row in sheet, 1, 2, 3 | Writes to Jira_Ticket_ID, found by row number. Do not delete or rename the column. |
| Error handling | Workflow Settings | Error Logger (ID L5hkyONlxZViccTe) is set, so failed production runs are logged. |

| What you see | Likely cause | What to do |
| --- | --- | --- |
| An answer got no ticket | Its Jira_Ticket_ID cell already holds a value, or it arrived in a tab the workflow does not read | Clear the cell if it was filled by mistake, and check the tab name. |
| Two tickets for one answer | The ticket was created but writing the ID back failed, so the next run created another | Close the duplicate, then check the Update row in sheet node in that branch. |
| The ticket has the wrong assignee | The assignee is fixed in each Create an issue node | Change it in all four nodes, or reassign in Jira. |
| No email arrived | The Gmail credential expired, or a recipient address is wrong | Open the Send a message node of that branch and re-test it. |
| A failed run is not in the log | The Error workflow setting was changed or removed, or the failure was a manual test run | In Workflow Settings, check that Error workflow is Error Logger (ID L5hkyONlxZViccTe). Only production runs are logged. |
