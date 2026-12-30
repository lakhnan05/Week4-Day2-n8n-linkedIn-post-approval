# n8n LinkedIn Post Approval Workflow

This repository contains an n8n workflow that generates LinkedIn post drafts with OpenAI, reviews them against a predefined quality checklist, sends the draft to a human reviewer by email, and records the review result in Google Sheets.

The workflow uses a form to collect a topic and does not publish directly to LinkedIn. It is designed as an approval gate before manual posting.

## Workflow

1. A user submits a topic through the n8n form.
2. The Writer Agent generates a LinkedIn post.
3. The Review Agent checks the draft for:
   - a strong hook;
   - readable structure;
   - accuracy and clarity;
   - an engagement question or call-to-action; and
   - 3-5 relevant hashtags.
4. If the draft fails the automated review, the workflow can revise it using the reviewer's corrections.
5. The draft is sent to the configured Gmail recipient using an approval/deny request.
6. The approval decision is mapped to `Posted` or `Not Posted`.
7. The date, topic, final post, and status are appended to Google Sheets.

## Included files

- [`Approval Flow.json`](Approval%20Flow.json): n8n workflow export.
- [`Week4-Day2-n8n-linkedIn-post-withapproval-a.png`](Week4-Day2-n8n-linkedIn-post-withapproval-a.png): workflow overview.
- [`Week4-Day2-n8n-linkedIn-post-withapproval-b.png`](Week4-Day2-n8n-linkedIn-post-withapproval-b.png): workflow detail.
- [`Week4-Day2-n8n-linkedIn-post-withapproval-c.png`](Week4-Day2-n8n-linkedIn-post-withapproval-c.png): workflow detail.

## Prerequisites

- An n8n instance with the LangChain AI nodes available.
- An OpenAI API credential.
- A Gmail OAuth2 credential.
- A Google Sheets OAuth2 credential.
- Access to the destination Google Sheet.

## Import and configure

1. In n8n, select **Import from File** and import [`Approval Flow.json`](Approval%20Flow.json).
2. Open the workflow and assign your own credentials to:
   - `OpenAI Chat Model`;
   - `OpenAI Chat Model1`;
   - `Send message and wait for Human Approval`; and
   - `Append row in sheet`.
3. In **Topic Submission**, review the form title and description.
4. In **Send message and wait for Human Approval**, replace the configured recipient address with the address of the intended reviewer.
5. In **Append row in sheet**, select your Google Sheet and sheet tab. The workflow expects these columns:
   - `Date`
   - `Topic`
   - `Final Post`
   - `Status`
6. Review the OpenAI model names and prompt criteria to match your requirements.
7. Save and activate the workflow.

> The workflow export contains credential references and a previously configured Google Sheet reference. Reconnect them to your own n8n credentials and Google Sheet before running it.

## Run the workflow

1. Open the production URL for the **Topic Submission** form.
2. Enter a LinkedIn post topic and submit the form.
3. Review the generated email.
4. Select the approval or denial option.
5. Confirm that a row was added to the configured Google Sheet.

The workflow is currently exported in an inactive state. Activate it only after credential, recipient, and destination-sheet validation is complete.

## Notes

- The automated review and rewriting loop uses bounded retry logic.
- Human approval is handled in Gmail through n8n's send-and-wait functionality.
- The sheet status reflects the human decision: `Posted` or `Not Posted`.
- The workflow records the final post but does not directly publish it to LinkedIn.
