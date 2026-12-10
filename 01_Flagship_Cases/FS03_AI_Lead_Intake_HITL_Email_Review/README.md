# FS03 — Lead Intake and AI Draft Review

## Overview

This workflow receives a sales lead through an n8n Form, validates and deduplicates the request, creates an AI email draft, and requires a human reviewer to approve or revise that draft before any customer email is sent.

The design keeps one current processing record for each inquiry (`intake_id`) so the team can see whether the inquiry is awaiting review, blocked by missing feedback, or has been sent.

## Business problem

Sales teams often receive incomplete, duplicate, or repeated inquiries. Drafting every reply manually is slow, but automatically sending AI-written messages creates quality and accuracy risk.

FS03 automates the repeatable work while retaining human control over the customer-facing email.

## What the workflow does

1. Collects lead details through an n8n Form.
2. Normalizes email, phone, company name, and first name.
3. Records every submission in `Form_Responses`.
4. Validates the email and Vietnamese phone-number format.
5. Finds an existing lead by `normalized_email`.
6. Prevents a duplicate draft when the same lead has already submitted the same service interest.
7. Creates a new lead only when the normalized email is new.
8. Uses an AI model with structured output to create an email subject and HTML body.
9. Upserts the latest draft to `Email_Processing_Register` with `PENDING_REVIEW`.
10. Sends a Gmail **Send and Wait for Response** custom form to the reviewer.
11. Sends the approved HTML email to the lead and records `SENT`, or sends reviewer feedback to AI for a revised draft.

## Workflow logic

```mermaid
flowchart TD
    A["n8n Form submission"] --> B["Normalize and log inquiry"]
    B --> C{"Contact valid?"}
    C -- No --> D["Form_Responses: NEEDS_INFORMATION"]
    C -- Yes --> E{"Known normalized email?"}
    E -- No --> F["Create Lead_Register record"]
    E -- Yes --> G{"Same service interest?"}
    G -- Yes --> H["Form_Responses: DUPLICATE"]
    G -- No --> I["READY_FOR_DRAFT"]
    F --> I
    I --> J["AI creates HTML draft"]
    J --> K["Email register: PENDING_REVIEW"]
    K --> L["Gmail Send and Wait review form"]
    L --> M{"Approved?"}
    M -- Yes --> N["Send HTML email to lead"]
    N --> O["Email register: SENT"]
    M -- No --> P{"Feedback empty?"}
    P -- Yes --> Q["Email register: FEEDBACK_REQUIRED"]
    P -- No --> R["AI revises draft"]
    R --> K
```

## Data model

| Sheet | Purpose | Key fields |
|---|---|---|
| `Form_Responses` | Intake history and qualification outcome for every submitted form. | `intake_id`, `normalized_email`, `service_interest`, `qualification_status`, `qualification_reason`, `matched_lead_id` |
| `Lead_Register` | One customer record per normalized email. | `lead_id`, `normalized_email`, `first_name`, `normalized_phone`, `normalized_company_name` |
| `Email_Processing_Register` | One current email-processing state per intake. Upsert key: `intake_id`. | `current_status`, `email_subject`, `email_body`, `review_feedback`, `gmail_message_id`, `logged_at` |

### Qualification statuses

| Status | Meaning |
|---|---|
| `NEEDS_INFORMATION` | Email or phone did not pass validation. |
| `READY_FOR_DRAFT` | A valid new lead or a valid new inquiry from an existing lead is ready for an AI draft. |
| `DUPLICATE` | The same lead already submitted the same service interest. No draft or customer email is sent. |

### Email-processing statuses

| Status | Meaning |
|---|---|
| `PENDING_REVIEW` | The latest AI draft is waiting for human approval. |
| `FEEDBACK_REQUIRED` | Reviewer selected **No** but submitted no usable feedback. The execution ends safely. |
| `SENT` | Reviewer selected **Yes** and the customer email was sent successfully. |

## Human-in-the-loop design

The reviewer receives a Gmail custom form with the lead summary and current draft. The form has:

- A required decision: `Yes` or `No`.
- An optional feedback textarea. It becomes operationally required when `No` is selected; the workflow checks this after submission.

If feedback is supplied, the AI receives the current subject, current HTML body, and reviewer feedback, then creates a revised draft for another approval cycle. The workflow never sends a draft after a `No` response.

## Scope and limitation

This case focuses on lead qualification and Gmail human-in-the-loop review. It does not connect to Google Calendar or check real team availability. Any proposed call time in an AI draft must be reviewed and adjusted by the reviewer before approval.

## Tested evidence

The included test evidence covers invalid contact details, new-lead creation, pending review, approved sending, duplicate prevention, missing feedback, and revision followed by approval. See [Test Log](docs/TEST_LOG.md) for observed results and evidence files.

## Technology

- n8n Form Trigger
- Google Sheets
- OpenAI Chat Model and Structured Output Parser
- Gmail: Send Message and Send and Wait for Response

## Setup

1. Import the [workflow JSON](workflow/FS03_01_Lead_Intake_and_Draft_Review.json) into n8n.
2. Import the [spreadsheet template](data/FS03_Sheet_Template.xlsx) into Google Sheets. It contains the three required tabs and their headers.
3. Reconnect Google Sheets, Gmail, and OpenAI credentials. In each Sheets node, select the new spreadsheet and the matching tab. Replace the sample reviewer address in `human_in_the_loop`.
4. Use the form’s Test URL with a controlled test inbox. Follow the [Runbook](docs/RUNBOOK.md) for tab mappings and review steps before publishing.

The workflow is supplied inactive. Sheets lookups and writes are separate operations, so simultaneous submissions can race. If Gmail sends successfully but the status update fails, check sent mail before retrying.
