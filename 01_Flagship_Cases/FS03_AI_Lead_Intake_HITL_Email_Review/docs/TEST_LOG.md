# FS03 Test Log — Lead Intake and AI Draft Review

## Test scope

This log records the seven executed tests evidenced in the included screenshots. The linked screenshots retain their original dimensions. Names, phone numbers and email addresses are fictional test data. Masks cover form URLs, profile pictures and Gmail message IDs. The results record the source test runs.

## Results summary

| Test ID | Scenario | Result |
|---|---|---|
| T01 | Invalid email or phone | PASS |
| T02 | Valid new lead | PASS |
| T03 | AI draft enters review queue | PASS |
| T04 | Approved draft sends an HTML email | PASS |
| T05 | Existing lead with same service interest | PASS |
| T06 | Rejection without feedback | PASS |
| T07 | Rejection with feedback, revision, and second approval | PASS |

## Executed tests

### T01 — Invalid email or phone

| Item | Detail |
|---|---|
| Scenario | Submit a form with a contact value that fails email or Vietnamese phone validation. |
| Expected result | The inquiry is stored in `Form_Responses` with `qualification_status = NEEDS_INFORMATION` and `qualification_reason = invalid_email_or_phone`. No lead record, draft, reviewer request, or customer email is created. |
| Actual result | The submitted intake was recorded as `NEEDS_INFORMATION` with reason `invalid_email_or_phone`. |
| Status | PASS |
| Evidence | [T01_invalid_contact.png](../evidence/T01_invalid_contact.png) |

### T02 — Valid new lead

| Item | Detail |
|---|---|
| Scenario | Submit a valid inquiry from a normalized email that does not yet exist in `Lead_Register`. |
| Expected result | A new `lead_id` is created in `Lead_Register`; the form response records `READY_FOR_DRAFT`, reason `new_lead`, and the matched lead ID. |
| Actual result | A new lead record was created with `LEAD-002149`, including normalized contact fields and `first_name`. |
| Status | PASS |
| Evidence | [T02_new_lead.png](../evidence/T02_new_lead.png) |

### T03 — Draft is queued for human review

| Item | Detail |
|---|---|
| Scenario | Process a valid lead that is ready for an AI email draft. |
| Expected result | AI returns a structured subject and HTML body. `Email_Processing_Register` contains one row for the intake with `PENDING_REVIEW`. |
| Actual result | Intake `INTAKE-002149` was written to `Email_Processing_Register` with `PENDING_REVIEW`, recipient email, subject, and HTML email body. |
| Status | PASS |
| Evidence | [T03_pending_review.png](../evidence/T03_pending_review.png) |

### T04 — Approval sends customer email

| Item | Detail |
|---|---|
| Scenario | Reviewer selects **Yes** for a pending draft. |
| Expected result | The workflow sends an HTML email to the lead, then updates the same intake to `SENT` and records a Gmail message ID. |
| Actual result | The customer email was delivered in HTML format. The same intake was updated to `SENT` with a Gmail message ID. The public screenshot shows the status with the delivery identifier masked. |
| Status | PASS |
| Evidence | [T04_html_email.png](../evidence/T04_html_email.png), [T04_sent_register.png](../evidence/T04_sent_register.png) |

### T05 — Duplicate service-interest inquiry

| Item | Detail |
|---|---|
| Scenario | Submit an inquiry from an existing lead for the same service interest already recorded for that lead. |
| Expected result | The response is updated to `DUPLICATE` with reason `existing_lead_same_service`; the workflow does not create a new draft or send a customer email. |
| Actual result | The inquiry was updated to `DUPLICATE` with reason `existing_lead_same_service` and matched lead `LEAD-002149`. |
| Status | PASS |
| Evidence | [T05_duplicate.png](../evidence/T05_duplicate.png) |

### T06 — Rejection without feedback

| Item | Detail |
|---|---|
| Scenario | Reviewer selects **No** and leaves the feedback field empty. |
| Expected result | The workflow must not ask AI to infer a revision. It updates the current processing record to `FEEDBACK_REQUIRED` and does not send a customer email. |
| Actual result | The email-processing record was updated to `FEEDBACK_REQUIRED`. |
| Status | PASS |
| Evidence | [Review request for INTAKE-002151](../evidence/T06_review_request.png), [FEEDBACK_REQUIRED register entry](../evidence/T06_feedback_required.png) |

### T07 — Revision loop and second approval

| Item | Detail |
|---|---|
| Scenario | Reviewer selects **No** with actionable feedback, then approves the revised draft in the next review cycle. |
| Expected result | AI revises the active draft using reviewer feedback. The same intake returns to `PENDING_REVIEW`; a second approval form is sent. The reviewer can select **Yes** for the revised version. |
| Actual result | The reviewer feedback requested a clearer next-week date range. The revised draft reflected that instruction for the same `INTAKE-002149`, returned to `PENDING_REVIEW`, and the second reviewer response was `Yes`. |
| Status | PASS |
| Evidence | [T07_reviewer_feedback.png](../evidence/T07_reviewer_feedback.png), [T07_second_approval.png](../evidence/T07_second_approval.png) |

## Observed limitations

- This case does not use a calendar integration. The human reviewer must verify any proposed appointment wording before approval.
- `FEEDBACK_REQUIRED` safely stops the execution. Re-opening a completed reviewer response is outside the current scope and requires manual handling or a future follow-up workflow.
