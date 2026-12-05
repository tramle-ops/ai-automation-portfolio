# FS02 Runbook — Customer Support Knowledge Assistant

## 1. Purpose

FS02 has two connected workflows:

1. **Knowledge Ingestion** loads new approved knowledge-base files from Google Drive into Supabase.
2. **Email Response Routing** retrieves that knowledge for Gmail enquiries, then sends a supported auto-reply or prepares a staff-review draft.

## 2. Prerequisites

| Service | Used by | Purpose |
|---|---|---|
| Google Drive | Knowledge Ingestion | Watches a folder and downloads new knowledge-base files. |
| OpenAI Embeddings | Both workflows | Embeds ingested documents and supports compatible retrieval. |
| Supabase | Both workflows | Stores and retrieves from the `documents` table. |
| Gmail | Email Routing | Receives emails, replies, and creates review drafts. |
| Google Sheets | Email Routing | Holds processed-email records for audit and deduplication. |
| Gemini Chat Model | Email Routing | Runs the email classifier. |
| OpenAI Chat Model | Email Routing | Runs the RAG-enabled AI Agent. |
| Telegram | Email Routing | Alerts the internal CS team. |

Use fictional data for tests and public evidence.

## 3. Workflow A — Knowledge Ingestion

### Flow

```text
Google Drive Trigger (specific folder, file created)
→ Download file
→ Default Data Loader (binary)
→ OpenAI Embeddings
→ insert_documents_to_supabase
```

The Supabase Vector Store node uses insert mode, table `documents`, and query name `match_documents`.

### Setup

1. Create a folder for approved source documents in Google Drive.
2. In **Google Drive Trigger**, select this folder and event **File Created**.
3. Map the received file ID into **Download file**.
4. Keep **Default Data Loader** input type as `Binary`.
5. Connect both **Default Data Loader** and **Embeddings OpenAI** to `insert_documents_to_supabase`.
6. Configure Supabase table `documents` and query name `match_documents`.
7. Set up Supabase vector support, a compatible `documents` table and `match_documents` function using the Supabase Vector Store node setup instructions for your n8n version. The embedding dimensions must match the model configured in both workflows.
8. Activate the ingestion workflow only after configuration; create/upload the approved sample source file in the watched folder, then verify retrieval with a representative question. A file already present before activation may not trigger ingestion.

### Document lifecycle rule

This workflow inserts newly created files. It does not replace or delete chunks created from an older file version. A real policy update therefore needs an authorised versioning/removal process and relevant regression testing.

## 4. Workflow B — Email Response Routing

### Processed-email log

Create a Google Sheet with these headers:

```text
inbound_message_id | thread_id | sender_email | original_subject | delivery_route | review_reason | sources | draft_id | draft_link | email_sent_at | status | created_at
```

Replace the document and sheet placeholders in all three Google Sheets nodes with the same newly created spreadsheet and tab. The sample workbook contains synthetic examples; create a fresh Google Sheet with the same headers. In `lookup_processed_email`, map the incoming Gmail message ID to `inbound_message_id` and enable **Always Output Data**. In `if_new_email`, an existing row must follow the false branch without creating a reply, draft, Telegram alert, or new log row.

### Gmail setup

1. Authorise the customer-service Gmail account.
2. Configure **Gmail Trigger** for new inbound messages. The export has no filters: configure and test filters so sent messages, automated replies and unrelated mail cannot trigger unintended processing.
3. Set **Email Type = HTML** in both `auto_reply_email` and `draft_email`.
4. Map the original thread ID into `draft_email` so the draft remains in the original conversation.
5. Activate only one Email Response Routing workflow for a single inbox.

### AI, RAG, and Telegram setup

1. Connect the Supabase Vector Store to the AI Agent as a tool and retrieve with `match_documents`.
2. Connect Structured Output Parser to the AI Agent.
3. Require output fields `delivery_route`, `review_reason`, `email_subject`, `email_body`, and `sources`.
4. Keep source IDs internal: log/Telegram only, never customer-facing email content.
5. Map sender, subject, customer question, sources, review reason, and draft/thread link into Telegram.
6. Replace the Telegram chat ID placeholder with the intended CS group ID. If Telegram uses HTML parse mode, escape dynamic `<`, `>`, and `&` characters.
7. The classifier connects only the customer-service output; promotion and other categories stop. Test classification mistakes and unhandled errors before use. The AI selects the route; the parser does not prove the answer is grounded.
8. Use a controlled test inbox and group for initial tests. Check the node settings, spreadsheet mappings, timezone and model availability after importing; do not activate until configured.

## 5. Normal operation

### New knowledge-base file

1. Administrator creates an approved source file in the watched Drive folder.
2. Knowledge Ingestion downloads, loads, embeds, and inserts it into Supabase.
3. Administrator tests a representative question before relying on the new content.

### Supported, low-risk enquiry

1. Gmail Trigger receives an email.
2. Google Sheets confirms the message ID is new.
3. Classifier and AI Agent retrieve approved policy content.
4. `AUTO_REPLY` sends a Gmail HTML reply.
5. Google Sheets appends `SENT`.

### Unsupported or review-required enquiry

1. AI Agent returns `HUMAN_REVIEW`.
2. Gmail creates a draft in the original thread.
3. Google Sheets appends `DRAFT_CREATE`.
4. Telegram alerts the CS team.
5. A CS staff member verifies, edits if necessary, and sends the draft manually.

### Existing message

1. Sheets lookup finds the existing ID.
2. `if_new_email` follows the false branch.
3. No delivery action or new log row is created.

## 6. Recovery guide

| Symptom | Check | Safe response |
|---|---|---|
| Two replies to one inbound email | Active workflows and nearby executions | Deactivate old/duplicate Gmail-triggered versions; retain one active workflow; retest. |
| New email stops after the Sheets lookup | **Always Output Data** setting | Enable it and test with a new message ID. |
| Telegram parse-entity error | Dynamic content and parse mode | Escape/remove `<`, `>`, `&` in dynamic fields. |
| Draft link fails | Reviewer account access and thread mapping | Check mailbox access and use the authorised Gmail account. |
| No grounded answer | Retrieved chunks and internal sources | Keep/force `HUMAN_REVIEW`; never add unsourced policy text. |
| Long email is incomplete | Gmail input mapping | Current design uses preview/snippet data; implement/test full-body extraction before production. |

## 7. Public-release checklist

- [ ] Both workflows export with `active: false`.
- [ ] Credential blocks/IDs, Drive folder IDs, Supabase details, Sheet URLs/IDs, Telegram chat IDs, Gmail IDs, and private URLs are removed or replaced.
- [ ] Knowledge-base sample is fictional and safe to publish.
- [ ] Evidence is irreversibly redacted: names, addresses, avatars, URLs, browser tabs, sheet IDs, and Telegram details.
- [ ] Sanitized JSON files parse successfully.
- [ ] README, Runbook, Test Log, filenames, and repository tree match.
- [ ] GitHub files and links are checked after upload.
