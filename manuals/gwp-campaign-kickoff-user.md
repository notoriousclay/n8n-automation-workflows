# GwP Campaign Kickoff Automation – User Manual

Nov 28, 2026 · @Clarence Amoranto

## What it does

When a campaign's Status is set to Confirmed on the roadmap sheet, the automation copies the Jira template epic GMO-4386 into a new epic named after the partner, then emails and Slack-messages everyone assigned. Nobody clones tickets by hand.

Read the part that fits your role:

- Campaign owners (you set the status): Starting a campaign.
- Assignees (you receive tickets): If you were assigned.
- Maintainers (you keep it running): For maintainers.
## How it works

campaign kickoff flow · 6 steps, 1 decision, 1 failure path

A Confirmed status on a new campaign creates the epic and notifies the assignees. Anything else stops quietly. If a step fails, the maintainer gets an alert email.

## Starting a campaign

Setting the status takes seconds, and the epic appears in about half a minute.

- Open the 2026/ 2027 Campaign Road Map tab.
- On the campaign's header row, check that column A shows the year and column G shows the final partner name.
- Set Status (column F) to Confirmed.
- After about half a minute, find the new epic in Jira. Its key and link are in the GWP Automation Log tab, with the status Done.
Follow these rules:

- One campaign per partner and year. A second Confirmed row for the same partner and year is ignored.
- Check the partner name first. The epic title is set when you confirm, so fixing a typo in the sheet later does not rename the epic.
- Do not re-confirm to retry. Changing the status again does nothing once the epic exists.
- Use header rows only. Rows without a year in column A or a partner name in column G are ignored.
## If you were assigned

You get one email and one Slack message per campaign, listing all your tickets and linking to the epic. The Slack message comes from GwP Campaign Bot and appears under Apps in Slack. Jira may also send its own assignment emails.

Then:

- Open the epic and read your tickets.
- Set your due dates. They are not copied from the template.
- Adjust the ticket titles and details where needed. The epic title still contains the placeholders for the start date and owner.
Comments from the template are copied and start with "Originally posted by" and the author's name.

## What is copied

The new epic is a copy of GMO-4386 with the partner's name in the title. Due dates, attachments and custom fields are left out.

| Item | Copied? | Notes |
| --- | --- | --- |
| Epic title | Changed | "Template" is replaced by the partner name. The rest of the title stays. |
| Child tickets and their sub-tasks | Yes | All of them, under the new epic. |
| Assignees | Yes | Same people as in the template. |
| Descriptions, labels, priority, components | Yes | Images embedded in a description are dropped. |
| Comments | Yes | Marked "Originally posted by" with the author and date. |
| Due dates | No | Assignees set their own. |
| Attachments, custom fields, issue links, watchers | No | Add by hand if needed. |

## Troubleshooting

Most problems come from the row itself or from an email address. Check the table first, then contact the maintainer.

| What you see | Likely cause | What to do |
| --- | --- | --- |
| No epic after setting Confirmed | The row has no year in column A or no partner in column G, or the campaign already has an epic. | Check both cells, then look for the campaign in the GWP Automation Log tab. |
| A log row stays on Started | A step failed midway. The maintainer gets an alert email. | Maintainer: delete that log row and any partly created epic in Jira, then set the status to another value and back to Confirmed. |
| Two epics for one campaign | Two edits arrived within a second or two. | Delete the extra epic and its duplicate log row. |
| No email | The address is unknown to the workflow, or mistyped (the sender gets an "Address not found" bounce). | Maintainer: add the correct address in the Notifications node. |
| No Slack message | The Slack profile email differs, or the message is under Apps in Slack. | Check Apps first, then tell the maintainer. |
| Wrong partner name in the epic title | The name was misspelled when confirming. | Rename the epic in Jira by hand. Do not confirm again. |

## For maintainers

One n8n workflow, GwP Campaign Kickoff - Clone Jira Epic from Google Sheet, connects the roadmap sheet to Jira, the log sheet, Gmail and Slack.

system overview · 5 components, 1 workflow

The Apps Script triggers the workflow. The workflow reads template GMO-4386, creates the new tickets in Jira, writes the log row, and sends one email and one Slack DM per assignee.

| Setting | Where | Notes |
| --- | --- | --- |
| Webhook secret | SECRET in the Apps Script and in the Validate Payload node | Both values must match exactly, or n8n ignores every request. |
| Test mode | TEST_EMAIL in Notifications | Set your own address to redirect all emails and Slack DMs while testing. Keep it empty in production. |
| Contact overrides | CONTACT_OVERRIDES in Notifications | Name as shown in Jira, email as on the Slack profile. Needed when Jira hides an email or it differs from Slack. |
| Due dates | COPY_DUE_DATES in Build Epic Payload, Build Child Payloads and Build Subtask Payloads | false means due dates are not copied. |
| Template | GMO-4386 in Get Template Epic, Get Template Children and Build Subtask Query | Update all three if the template changes. |
| Log | Google Sheets tab GWP Automation Log | Key = year and partner in lowercase, for example 2026|braun. |

To retry a failed run:

- Delete the campaign's Started row in the log tab.
- Delete any partly created epic in Jira.
- Set the status to another value and back to Confirmed.
To fill in: workflow owner [name], backup maintainer [name], Jira API token expiry [date].
