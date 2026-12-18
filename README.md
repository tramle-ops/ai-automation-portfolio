# Tram Le Ngoc | n8n Automation Portfolio

I design, build, and test n8n workflows that connect business tools and automate repetitive work. I bring six years of experience in education operations and project coordination, with a focus on improving processes and handling exceptions.

Based in Vietnam, I'm looking for a full-time remote role with an automation agency or an operations team, preferably with APAC working hours.

## Flagship projects

| Project | What it demonstrates |
| --- | --- |
| [FS01 · Invoice Intake and Review](01_Flagship_Cases/FS01_Invoice_Tracking/) | Extracts invoice data from PDFs and images, validates key fields, checks for duplicates, and routes exceptions for human review. |
| [FS02 · Customer Support Knowledge Assistant](01_Flagship_Cases/FS02_Customer_Support_Knowledge_Assistant/) | Retrieves policy information from Supabase and routes Gmail enquiries to an automatic reply or a draft for staff review. |
| [FS03 · Lead Intake and AI Draft Review](01_Flagship_Cases/FS03_AI_Lead_Intake_HITL_Email_Review/) | Validates and deduplicates inquiries, drafts emails, and sends the version a reviewer approves after any requested revisions. |

## Supporting projects

| Project | What it demonstrates |
| --- | --- |
| [SC03 · Scheduled KPI Report](02_Supporting_Cases/01_Scheduled_KPI_Report/) | Validates class completion records, logs invalid rows, and produces a scheduled KPI report from Google Sheets. |
| [SC04 · Homework Submission Matching and Reporting](02_Supporting_Cases/02_Homework_Checking_And_Reporting/) | Matches submissions to active student records, routes uncertain matches to a coordinator, and updates student and class reports. |
| [SC05 · Service Ticket Intake and Routing](02_Supporting_Cases/03_Service_Ticket_Intake/) | Assigns queues and SLA deadlines, supports staff-led reprocessing, and uses ticket IDs to prevent duplicate requester emails. |

## Tools and practices

- **n8n workflow design** — Built workflows with form, email, and scheduled triggers, plus reusable sub-workflows.
- **Integrations** — Google Drive, Google Sheets, Gmail, Telegram, Supabase, OpenAI, and Gemini.
- **AI workflow automation** — Extracted invoice data from PDFs and images, classified inbound emails, and answered customer questions using retrieval-augmented generation (RAG). Used structured LLM outputs to draft and revise sales emails.
- **Data transformation and reporting** — Normalized input data, matched records using exact criteria, and automated KPI calculations and reporting.
- **Workflow controls** — Implemented input validation, duplicate checks, exception routing, and a human-in-the-loop (HITL) workflow that lets reviewers request revisions and sends sales emails only after approval.
- **Testing and handoff** — Documented expected and actual results in test logs and provided runbooks and sanitized workflow exports.

These selected projects use sample data. Each case README describes its scope and points to the workflow files and supporting documentation. I add new projects as I build and test them.

[Certificates](03_Certificates/)
