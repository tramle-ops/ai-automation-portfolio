# FS01 — Invoice Intake and Review Automation

An n8n workflow that takes supplier invoices from a Google Drive inbox and records valid invoices in Google Sheets. Invoices with missing data, unreadable PDF text, or an existing supplier and invoice-number match go to an accountant for review.

## How it works

1. A Google Drive Trigger watches for new files in a designated folder. The workflow downloads each file, reads the text layer of PDFs, and uses OpenAI to read JPG and PNG images. When text is available, the Information Extractor produces structured invoice fields.
2. The workflow adds file metadata directly from Drive, normalizes the extracted fields, and checks the required fields, invoice date, and amounts. Valid invoices are checked against `invoice_register` using both `supplier_id` and `invoice_number`.
3. A valid invoice with no matching pair is appended to `invoice_register` and marked `REGISTERED` in `invoice_log`. Exceptions are logged as `REVIEW_REQUIRED` with the reason.
4. The accountant reviews the source file and records a decision in `invoice_log`. `APPROVE` sends the corrected fields through the same validation and duplicate checks. `REJECT` closes the intake as `REJECTED`.

The workflow uses `source_file_id` to update the same intake row during review. This keeps repeated invoice submissions visible in the log while the register contains accepted invoices only.

| Review reason | When it applies |
| --- | --- |
| `NO_EXTRACTABLE_TEXT` | The PDF has no usable text layer. |
| `LACK_INFO_OR_INVALID_INVOICE` | Required fields are missing or the data fails validation. |
| `DUPLICATE` | The supplier tax ID and invoice number already match a register row. |

## Repository contents

| File or folder | Contents |
| --- | --- |
| [Workflow JSON](workflow/FS01_invoice_tracking.json) | n8n workflow for intake and review |
| [Runbook](docs/RUNBOOK.md) | Setup, reviewer instructions, and troubleshooting |
| [Test log](docs/TEST_LOG.md) | Seven recorded results with linked evidence |
| [Data](data/) | Fictional test invoices and the two-tab tracking workbook |
| [Evidence](evidence/) | Screenshots of the intake and review scenarios |

## Run the workflow

Import the workflow into n8n and follow the [runbook](docs/RUNBOOK.md) to connect Google Drive, Google Sheets, and OpenAI. Upload a sample invoice to the inbox once the workflow is active. To see the exception and approval path, use the [PNG with a missing supplier tax ID](data/FS01_T05_Missing_Supplier_Tax_ID.png) and follow T05 and T07 in the [test log](docs/TEST_LOG.md).

## Scope

- The intake switch routes `pdf`, `jpg`, and `png`. Image-only PDFs go to manual review.
- Invoices use VND. The workflow requires a valid invoice date, a positive total, and an absolute difference under 1 VND between the total and the sum of subtotal and tax. The due date is optional.
- The workflow records `Accountant` as the reviewer role. The Google Sheets trigger checks for decision changes once per minute.

- The template is inactive. Connect your own accounts and select the folder, spreadsheet and tabs before activation.
- Duplicate lookup and registration are separate operations. Concurrent submissions can both pass the lookup. Run demo cases sequentially.
