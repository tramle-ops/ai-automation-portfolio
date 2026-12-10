# FS03 Runbook — Lead Intake and AI Draft Review

## 1. Purpose

Use this runbook to configure, operate, test, and troubleshoot the FS03 workflow in n8n.

## 2. Prerequisites

Configure these n8n credentials before activating the workflow:

- Google Sheets OAuth2 account with access to the FS03 spreadsheet.
- Gmail OAuth2 account used for both reviewer requests and customer replies.
- OpenAI credential or managed AI Gateway access for the Chat Model.

Import the [spreadsheet template](../data/FS03_Sheet_Template.xlsx) into Google Sheets. Use these tabs and headers when mapping the nodes.

| Sheet | Required columns |
|---|---|
| `Form_Responses` | `timestamp`, `full_name`, `email`, `phone`, `company_name`, `service_interest`, `requirement_summary`, `budget_range`, `normalized_email`, `normalized_phone`, `first_name`, `normalized_company_name`, `intake_id`, `qualification_status`, `qualification_reason`, `matched_lead_id`, `processed_at` |
| `Lead_Register` | `lead_id`, `created_at`, `full_name`, `first_name`, `normalized_email`, `normalized_phone`, `normalized_company_name` |
| `Email_Processing_Register` | `logged_at`, `intake_id`, `current_status`, `recipient_email`, `email_subject`, `email_body`, `review_feedback`, `gmail_message_id` |

`intake_id` must be unique in `Form_Responses` and `Email_Processing_Register`. `normalized_email` must be unique in `Lead_Register`.

## 3. Initial setup

1. Import the [workflow JSON](../workflow/FS03_01_Lead_Intake_and_Draft_Review.json) into n8n.
2. Connect the Google Sheets credential to every Google Sheets node.
3. Select the correct spreadsheet and sheet tab in each Google Sheets node. Use the mappings below and confirm that the saved filters, mapped fields and match columns still match the template.
4. Connect the Gmail credential to `human_in_the_loop` and `send_email_reply_to_lead`.
5. Replace `reviewer@example.com` in `human_in_the_loop` with your reviewer’s email address.
6. In `send_email_reply_to_lead`, set **Email Type** to **HTML**.
7. Assign your OpenAI credential to the shared Chat Model. Confirm that both AI chains are connected to the model and Structured Output Parser.
8. Open the n8n Form Trigger, use the Test URL for controlled testing, then publish and use the Production URL only when ready for real submissions.

| Sheet | Nodes |
|---|---|
| `Form_Responses` | `append_row_in_form_responses`, `look_up_service_interest`, `update_duplicate`, `update_ready_for_draft_existing_lead_new_inquiry`, `update_ready_for_draft_for_new_lead`, `update_needs_information` |
| `Lead_Register` | `look_up_normalized_email_in_lead_register`, `append_row_in_lead_register` |
| `Email_Processing_Register` | `upsert_feedback_required`, `upsert_email_sent`, `upsert_pending_review` |

## 4. Form fields

The form collects:

- Full name — required
- Email — required; n8n Form uses the email field type
- Phone — required
- Company name — optional
- Budget — required dropdown
- Service Interest — required dropdown
- Requirement Summary — required

The workflow creates an `intake_id` from the n8n execution ID. A new execution therefore produces a different intake ID, including when several forms are submitted close together.

## 5. Daily operating flow

### 5.1 New or existing inquiry

1. A lead submits the form.
2. Check `Form_Responses` for the intake and its qualification outcome.
3. When qualification is `READY_FOR_DRAFT`, the reviewer receives a Gmail approval form.
4. Open the request email. Confirm the lead context, subject, HTML draft, and any proposed call wording.

### 5.2 Reviewer actions

| Reviewer choice | Workflow result |
|---|---|
| Select **Yes** | Sends the HTML draft to the lead and updates the intake to `SENT`. |
| Select **No** and provide feedback | Sends the feedback to AI, creates a revised draft, updates the same intake to `PENDING_REVIEW`, and sends a new approval form. |
| Select **No** without feedback | Updates the intake to `FEEDBACK_REQUIRED` and stops without sending the customer email. |

Reviewers are accountable for the customer-facing content. This workflow does not check live team calendars, prices, availability, or delivery commitments.

## 6. Status monitoring

Use `Email_Processing_Register` as the operational queue.

| Current status | Meaning | Action |
|---|---|---|
| `PENDING_REVIEW` | A draft is waiting for reviewer action. | Open the corresponding Gmail approval request. |
| `FEEDBACK_REQUIRED` | The reviewer rejected the draft without usable feedback. | Obtain clear revision instructions and handle the inquiry manually. The completed Gmail response cannot be reopened by this workflow. |
| `SENT` | Customer email was sent. | Verify `gmail_message_id` if an audit trail is needed. |

Use `Form_Responses` for qualification outcomes:

| Qualification status | Action |
|---|---|
| `NEEDS_INFORMATION` | Contact data must be corrected before a draft can be produced. |
| `DUPLICATE` | No action is needed unless the business chooses to follow up manually. |
| `READY_FOR_DRAFT` | The case has proceeded to draft generation and review. |

## 7. Troubleshooting

| Symptom | Check | Resolution |
|---|---|---|
| Form does not trigger automatically | Workflow is unpublished or Production URL is not being used. | Publish the workflow and submit through the Production URL. |
| Intake stops at `NEEDS_INFORMATION` | `normalized_email` and `normalized_phone` in `Form_Responses`. | Correct the submitted contact data and submit a new inquiry. |
| Existing lead becomes a new lead | `Lead_Register.normalized_email` and lookup-node filter. | Verify the normalized email values and ensure the lookup node uses `normalized_email`. |
| Duplicate does not stop | `matched_lead_id` and `service_interest` in `Form_Responses`. | Verify that both values exist for the earlier inquiry and match the current lead. |
| Reviewer email is not received | Gmail credential, recipient address, and execution status. | Reconnect Gmail, confirm the reviewer address, then retry with test data. |
| Customer sees HTML tags | Gmail node Email Type. | Set `send_email_reply_to_lead` to HTML and re-test before production use. |
| Case is `FEEDBACK_REQUIRED` | Reviewer submitted No without feedback. | Capture actionable feedback and handle the inquiry manually. A new form submission for the same service may be flagged as a duplicate. |

## 8. Safe changes

- Add or rename Sheet columns only after updating every affected Google Sheets node mapping.
- Keep the three email-processing upserts matched on `intake_id` so one inquiry retains one current state.
- Do not remove the revision loop from `revise_email_reply` back to `set_subject_and_body`.
- Re-test the full approval loop after changing prompts, custom-form labels, Sheet columns, or Gmail configuration.
