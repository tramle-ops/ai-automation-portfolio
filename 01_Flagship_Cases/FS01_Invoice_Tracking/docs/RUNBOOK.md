# FS01 Runbook

## 1. Set up Drive and Sheets

1. Create a Google Drive inbox folder that the n8n Google Drive credential can watch and read.
2. Open a copy of [invoice_tracking.xlsx](../data/invoice_tracking.xlsx) in Google Sheets and save it as a native spreadsheet. Use the supplied rows to inspect the recorded results. To rerun the cases from scratch, create a separate test copy and clear the data rows from both tabs in that copy. Keep the original header rows, column names, and tab names.
3. Use Plain text for `source_file_id`, `supplier_id`, and `invoice_number` so file IDs and leading zeros are preserved. Enter amounts as numbers and enter dates in `YYYY-MM-DD` format. In `invoice_log`, an optional dropdown on `review_decision` can offer `APPROVE` and `REJECT`. Leave the cell blank until a decision is ready.

Use the following tab names and headers.

**`invoice_log`** — one row per source file. This tab tracks exceptions and is where the accountant works.

```text
source_file_id,source_file_name,source_file_url,received_at,updated_at,current_status,status_reason,supplier_id,supplier_name,invoice_number,invoice_date,due_date,currency,subtotal,tax_amount,total_amount,extraction_note,review_decision,review_note,reviewed_by,reviewed_at
```

**`invoice_register`** — the accepted invoices and the lookup table for duplicate checks.

```text
supplier_id,supplier_name,invoice_number,invoice_date,due_date,currency,subtotal,tax_amount,total_amount,source_file_id,source_file_name,source_file_url,registered_at
```

## 2. Connect the n8n workflow

1. Import [FS01_invoice_tracking.json](../workflow/FS01_invoice_tracking.json) into n8n. Configure the nodes against the test folder and test spreadsheet before activating the workflow.
2. Assign credentials and select the target resources in the nodes below.

| Exported node | Configuration |
| --- | --- |
| `watch_invoice_inbox_folder` | Select the Drive credential and inbox folder. Keep the **File Created** event and one-minute polling. |
| `dowload_invoice_file` | Select the Drive credential. Keep the file-ID expression so the node downloads the file from the trigger. |
| `analyze_image`, `OpenAI Chat Model` | Select an OpenAI credential. The export uses `gpt-4.1` in both nodes. The chat model is connected to `Information Extractor`. |
| `Google Sheets Trigger` | Select the Sheets credential, test spreadsheet, and `invoice_log`. Keep **Row Updated**, one-minute polling, and `review_decision` as the watched column. |
| `lookup_supplier_id_and_invoice_number`, `append_invoice_register` | Select the same spreadsheet and `invoice_register`. The lookup matches `supplier_id` and `invoice_number` together. Confirm **Always Output Data** is on for this lookup so the no-match path can continue. |
| `upsert_registered_invoice`, `upsert_duplicated_invoice`, `upsert_lack_or_invalid_info_invoice`, `upsert_no_extractable_text`, `upsert_review_by_and_review_at`, `update_current_status_rejected` | Select the same spreadsheet and `invoice_log`. Keep `source_file_id` as the matching column. |

3. Set the workflow timezone to match your spreadsheet. For the supplied demo, use `Asia/Ho_Chi_Minh` to match the explicit conversion used for `received_at`.
4. Activate the workflow with both triggers enabled. Upload a new test file to the watched folder after activation. Check the execution and confirm the corresponding row in `invoice_log`. If the outcome is `REGISTERED`, confirm there is a matching row in `invoice_register`.

## 3. Review and resolve an invoice

Filter `invoice_log` to `REVIEW_REQUIRED`. Open the source document using `source_file_url` and finish editing the invoice fields **before** setting `review_decision`. Changes to invoice fields alone do not trigger review processing.

| Reason | Reviewer action |
| --- | --- |
| `NO_EXTRACTABLE_TEXT` | Read the PDF, enter the required invoice fields manually, and select `APPROVE` when the row is complete. Use `REJECT` if the file cannot be accepted. |
| `LACK_INFO_OR_INVALID_INVOICE` | Check the invoice and `extraction_note`. Correct missing or invalid fields and select `APPROVE`, or select `REJECT` if the issue cannot be resolved. |
| `DUPLICATE` | Compare the source file with the existing register entry. Select `REJECT` if it is a confirmed duplicate. If the extracted supplier ID or invoice number was wrong, correct it from the source document before selecting `APPROVE`. |

An approval runs the same checks as intake. It registers the invoice only if validation succeeds and the supplier ID and invoice number do not match an existing register row. An unsuccessful approval returns the row to `REVIEW_REQUIRED` with the current reason. A rejection updates the intake to `REJECTED` and leaves the register unchanged.

Once the decision is processed, the workflow clears `review_decision` and records `reviewed_at` and the role `Accountant`. Use `current_status`, `status_reason`, and the review timestamp to check the result. Add optional context in `review_note`.

## 4. Troubleshoot

| Symptom | What to check |
| --- | --- |
| The new file does not appear in the log | Check that the Drive trigger is enabled, the workflow is active, and the credential can read the file. Check the next polling cycle and the execution history. The current switch routes `pdf`, `jpg`, and `png` only. |
| A Drive intake is missing source metadata | Check the output of `watch_invoice_inbox_folder` for `id`, `name`, `webViewLink`, and `createdTime`. For extracted invoices, `prepare_field_to_normalize` adds these to the structured fields before `normalized_input`. |
| The decision has not been processed | Check the Sheets trigger, spreadsheet, tab, and watched column. Confirm the row was `REVIEW_REQUIRED` and that the decision used the exact value `APPROVE` or `REJECT`. |
| Approval sends the row back to review | Check the updated reason. Verify supplier ID and name, invoice number and date, VND currency, and the numeric amounts. The total must be positive and differ from subtotal plus tax by less than 1 VND. Compare the supplier ID and invoice number with the register. |
| The register and log disagree after an execution error | Check the register by supplier ID and invoice number before retrying. The register append happens before the log update, so a failed log write can leave an invoice already recorded in the register. |

For sample run order and expected outputs, see the [test log](TEST_LOG.md).
