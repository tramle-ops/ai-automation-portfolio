# FS02 Test Log — Customer Support Knowledge Assistant

**Case status:** Three tests reported as passed on the original workflow; the sanitized template has not been retested.  
**Test data:** Fictional BrightPath knowledge-base content and controlled test enquiries.  
**Evidence rule:** Redact real names, email addresses, avatars, Gmail/Drive URLs, spreadsheet IDs, browser details, and Telegram group details before publishing. The opaque inbound message ID remains visible only in `FS02-03_dedup.png` to demonstrate the deduplication match; it is not linked to a public account or URL.

| Test ID | Scenario | Expected result | Actual result | Status | Public-safe evidence filename |
|---|---|---|---|---|---|
| FS02-01 | Customer asks how to update the pickup person/contact information. Relevant policy exists in the knowledge base. | The system retrieves relevant sources, returns `AUTO_REPLY`, sends one HTML-formatted reply, and appends one row with `status = SENT`. | The workflow returned `AUTO_REPLY`; Gmail displayed a formatted reply with paragraphs and bullet points; the email log recorded `SENT` and internal source IDs. | Passed | `FS02-01_auto_reply.png` |
| FS02-02 | Customer asks whether the center supports US study-abroad application services. The knowledge base does not define this service. | The system does not invent a policy; it returns `HUMAN_REVIEW`, creates a Gmail draft in the original thread, sends a Telegram CS alert, and appends `status = DRAFT_CREATE`. | The workflow returned `HUMAN_REVIEW` with no source IDs; Gmail created a draft; Telegram sent the internal review alert with a draft/thread link; the log recorded `DRAFT_CREATE`. | Passed | `FS02-02_review_draft.png`; `FS02-02_telegram_alert.png` |
| FS02-03 | The inbound Gmail message ID already exists in the processed-email log. | The Sheets lookup finds the existing ID; `if_new_email` follows the false branch; no reply, draft, Telegram alert, or second log row is created. | The Gmail Trigger ID matched an existing `inbound_message_id`; `if_new_email` followed the false branch; the number of log rows did not increase. | Passed | `FS02-03_dedup.png` |

## Evidence mapping

| Filename | Covers | Visible proof after redaction |
|---|---|---|
| `FS02-01_auto_reply.png` | FS02-01 | Readable HTML email and corresponding `SENT` record. |
| `FS02-02_review_draft.png` | FS02-02 | Gmail draft in the original thread and `DRAFT_CREATE` record. |
| `FS02-02_telegram_alert.png` | FS02-02 | Telegram notification identifying the review handoff. |
| `FS02-03_dedup.png` | FS02-03 | Matching message IDs and the false branch are visible. A single screenshot does not independently establish the previous log count. |

## Test conclusion

The three documented tests passed. They demonstrate only the tested scope: a grounded auto-reply path, a safe human-review path, and duplicate-message suppression.

## Publication decision

**Publication:** Original workflow results only; inspect the redacted evidence and test the imported template in a controlled environment before operational use. Check the uploaded GitHub files after publication.
