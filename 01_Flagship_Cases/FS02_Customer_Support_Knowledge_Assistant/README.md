# FS02 — Customer Support Knowledge Assistant

## Overview

FS02 is a two-workflow customer-service assistant for a fictional English center. It ingests approved regulation files into Supabase, retrieves relevant policy for inbound Gmail enquiries, and routes each response safely:

- **AUTO_REPLY** — sends a formatted HTML reply only when the retrieved policy supports a direct, low-risk answer.
- **HUMAN_REVIEW** — creates a Gmail draft and alerts the CS team in Telegram. A staff member checks, edits, and sends the draft manually.

This is a portfolio demonstration using fictional regulations and controlled test emails; it is not a production deployment.

## Business problem

CS staff need to find policy details quickly without inventing rules or automatically deciding customer-specific cases. FS02 separates knowledge ingestion from email routing, automates only supported low-risk replies, and keeps a human in control whenever the source is insufficient or the request needs review.

## Architecture

```mermaid
flowchart TB
    A[Approved knowledge-base file] --> B[Google Drive Trigger]
    B --> C[Download file]
    C --> D[Default Data Loader]
    D --> E[OpenAI Embeddings]
    E --> F[(Supabase documents)]

    G[Inbound Gmail email] --> H[Message-ID lookup]
    H --> I{New email?}
    I -- No --> J[Stop]
    I -- Yes --> K[Classify email]
    K --> L[AI Agent + Supabase retrieval]
    F --> L
    L --> M{Structured route}
    M -- AUTO_REPLY --> N[HTML Gmail reply + SENT log]
    M -- HUMAN_REVIEW --> O[Gmail draft + DRAFT_CREATE log]
    O --> P[Telegram CS alert]
```

## Workflows

### FS02_01_Knowledge_Ingestion

```text
Google Drive Trigger (file created)
→ Download file
→ Default Data Loader (binary)
→ OpenAI Embeddings
→ Supabase Vector Store (insert into documents)
```

The knowledge-ingestion workflow watches a designated Google Drive folder. When a new file is created, it downloads the binary file, loads it as a document, creates embeddings, and inserts it into the Supabase `documents` table. The response-routing workflow retrieves through `match_documents`.

### FS02_02_Email_Response_Routing

```text
Gmail Trigger
→ Edit Fields
→ Google Sheets lookup by inbound_message_id
→ if_new_email
→ Text Classifier
→ Merge
→ AI Agent + Supabase Vector Store + Structured Output Parser
→ Switch
   ├─ AUTO_REPLY → Gmail HTML reply → append SENT log
   └─ HUMAN_REVIEW → Gmail draft → append DRAFT_CREATE log → Telegram CS alert
```

## Scope

Included:

- Google Drive-triggered ingestion of new approved knowledge-base files.
- OpenAI embeddings and Supabase Vector Store insertion/retrieval.
- Gmail intake, Google Sheets message-ID deduplication, text classification, and structured AI output.
- HTML auto-reply for direct, low-risk policy questions.
- Gmail draft and Telegram CS-team handoff for `HUMAN_REVIEW`.
- Internal delivery/audit logging.

Out of scope:

- Automatic approval, refund, class transfer, exception, or account-specific decision.
- Automatic sending after staff review.
- Automatic replacement/removal of chunks from an older Google Drive file version.
- Knowledge-base version conflict resolution, analytics, and SLA reporting.

## Routing policy

`AUTO_REPLY` is allowed only when an approved source supports a low-risk answer and the request does not require account verification, an exception, payment/refund processing, complaint handling, sensitive documents, or staff approval.

All other situations route to `HUMAN_REVIEW`. The system creates a draft but does not automatically email the customer from that route.

## Components

| Workflow | Component | Responsibility |
|---|---|---|
| Knowledge Ingestion | Google Drive Trigger | Detects a newly created source file in the selected folder. |
| Knowledge Ingestion | Download file + Default Data Loader | Downloads and loads the binary document. |
| Knowledge Ingestion | OpenAI Embeddings + Supabase | Inserts knowledge-base document embeddings into `documents`. |
| Email Routing | Gmail Trigger + Edit Fields | Receives inbound email and retains required fields. |
| Email Routing | Sheets lookup + `if_new_email` | Finds prior message IDs and blocks reprocessing. |
| Email Routing | Text Classifier + Merge | Selects customer-service emails while retaining original fields. |
| Email Routing | AI Agent + Supabase | Retrieves regulations, drafts a response, and chooses a route. |
| Email Routing | Structured Output Parser + Switch | Enforces and routes `AUTO_REPLY` or `HUMAN_REVIEW`. |
| Email Routing | Gmail / Sheets / Telegram | Delivers, drafts, logs, and alerts. |

## Processed-email log

```text
inbound_message_id | thread_id | sender_email | original_subject | delivery_route | review_reason | sources | draft_id | draft_link | email_sent_at | status | created_at
```

`inbound_message_id` is the deduplication key. The log records either `SENT` for an auto-reply or `DRAFT_CREATE` for a review handoff.

## Tested behaviour

Three executed tests are documented in [`docs/FS02_TEST_LOG.md`](docs/FS02_TEST_LOG.md):

1. A policy-supported HTML auto-reply and `SENT` log.
2. An unsupported enquiry routed to a Gmail draft, Telegram alert, and `DRAFT_CREATE` log.
3. A duplicate message ID stopped at `if_new_email` without a second log entry.

## Limitations

- The ingestion workflow inserts **new** files detected by Google Drive; it does not update/delete chunks from an earlier file version.
- The current routing workflow passes the Gmail preview/snippet to the AI input. Long emails may need full-body extraction before production use.
- Message-ID deduplication is not a transactional lock against simultaneous executions or a failure between send and log append.
- Draft/thread links require the reviewer to have access to the relevant Gmail mailbox.
- Routing and source relevance depend on AI instructions; a structured parser does not guarantee accurate decisions or enforce the policy. Test thoroughly before relying on auto-replies.
- The classifier routes customer-service emails onward; promotion and other outputs are not connected. Model/parse failures have no documented recovery path, and Telegram failure after logging needs manual follow-up.
- A Gmail trigger with no filters may also pick up sent or unrelated messages; configure and test inbox/sender filtering before activation.
- Timestamps use a 12-hour format without an AM/PM marker. Set a timezone and use an unambiguous 24-hour format for operational use.

## Public-safe setup

1. Import the [Knowledge Ingestion workflow](workflows/FS02_01_Knowledge_Ingestion.json) and the [Email Response Routing workflow](workflows/FS02_02_Email_Response_Routing.json). Keep both workflows inactive during setup.
2. Configure Google Drive, Gmail, Google Sheets, Supabase, OpenAI, Gemini, and Telegram credentials. The exports contain no credentials or pinned test data.
3. Point Knowledge Ingestion to a designated Drive folder; configure table `documents` and query `match_documents` in Supabase.
4. Create the processed-email log with the listed headers and enable **Always Output Data** on the lookup node.
5. Check that Gmail reply and draft render HTML correctly in your n8n version.
6. Replace all placeholder resource IDs, URLs, and chat IDs with local resources.
7. Activate only one copy of Email Response Routing for each inbox.

For detailed configuration and troubleshooting, see the [FS02 Runbook](docs/FS02_RUNBOOK.md).

## Repository structure

```text
FS02_Customer_Support/
├── README.md
├── workflows/
│   ├── FS02_01_Knowledge_Ingestion.json
│   └── FS02_02_Email_Response_Routing.json
├── data/
│   ├── Regulations_RAG_Knowledge_Base.md
│   └── FS02_email_log_sample.xlsx
├── docs/
│   ├── FS02_RUNBOOK.md
│   └── FS02_TEST_LOG.md
└── evidence/
    ├── FS02-01_auto_reply.png
    ├── FS02-02_review_draft.png
    ├── FS02-02_telegram_alert.png
    └── FS02-03_dedup.png
```

## Status

**Demonstration:** Three tests were reported as passed on the original workflow. The sanitized template has not been imported or retested after packaging. See the test log for evidence limitations.
