# FS01 Test Log

The tests were recorded on **12 December 2026**. Results below come from the supplied screenshots and the final [invoice_tracking.xlsx](../data/invoice_tracking.xlsx) export. The invoices use fictional data.

| ID | Scenario and input | Expected result | Observed result | Evidence |
| --- | --- | --- | --- | --- |
| T01 | Upload the [text-based PDF](../data/FS01_T01_Text_Invoice.pdf). | Extract the invoice and register it if validation and duplicate checks pass. | Invoice `000123` for supplier `0000000001`, totaling 880,000 VND, was added to the register. The log shows `REGISTERED`. | [T01 screenshot](../evidence/T01_readable_pdf_invoice.png) |
| T02 | Upload the [image-only scanned PDF](../data/FS01_T02_Scanned_Invoice.pdf). | Create a review row with `NO_EXTRACTABLE_TEXT`. The register count stays unchanged. | The scan was logged as `REVIEW_REQUIRED` with reason `NO_EXTRACTABLE_TEXT`. The register still contained only T01 at this point. | [T02 screenshot](../evidence/T02_unreadable_pdf_invoice.png) |
| T03 | Upload the [JPG invoice](../data/FS01_T03_Invoice_Image.jpg). It uses the same invoice number as T01 for a different supplier. | Accept the invoice because the supplier ID and invoice number together form a new pair. | Invoice `000123` for supplier `0000000003` was registered for 650,000 VND. The register now held both suppliers' invoices with number `000123`. | [T03 screenshot](../evidence/T03_image_invoice.png) |
| T04 | Upload a new copy of the [T01 PDF](../data/FS01_T01_Text_Invoice.pdf) as `FS01_T01_Text_Invoice (1).pdf`. | Flag the matching supplier and invoice number for duplicate review. The register count stays unchanged. | The new file was logged as `REVIEW_REQUIRED` with reason `DUPLICATE`. The register still contained two invoices. | [T04 screenshot](../evidence/T04_deduplicate.png) |
| T05 | Upload the [PNG invoice with no supplier tax ID](../data/FS01_T05_Missing_Supplier_Tax_ID.png). | Route the invoice to review and leave the register count unchanged. | Invoice `000318` was logged as `REVIEW_REQUIRED` with reason `LACK_INFO_OR_INVALID_INVOICE`. The extraction note identified the missing supplier tax ID. | [T05 screenshot](../evidence/T05_lack_info_or_invalid_invoice.png) |
| T06 | Select `REJECT` for the confirmed duplicate from T04. | Close the intake as `REJECTED`, retain the duplicate reason, and leave the register unchanged. | The row changed to `REJECTED` with reason `DUPLICATE`. The workflow recorded the reviewer role and timestamp and cleared the decision field. The register still contained two invoices. | [T06 screenshot](../evidence/T06_review_decision_reject.png) |
| T07 | Enter the fictional supplier tax ID `0000000004` on the T05 row and select `APPROVE`. | Revalidate the corrected row and register it once if there is no match. | Invoice `000318` was added to the register as its third entry, with a total of 792,000 VND. The intake changed to `REGISTERED` and the decision field was cleared. | [T07 screenshot](../evidence/T07_review_decision_approve.png) |

## Final workbook

The log contains five intake rows and the register contains three accepted invoices. T02 is still awaiting review. T04 and T06 record successive states of the same duplicate intake. T05 and T07 record successive states of the same PNG intake. The before-review screenshots preserve those intermediate states.

The public workbook uses demo file IDs and blank Drive URLs. Dark bars conceal source references in the screenshots. T01 shows the register twice. Its log status is documented in the workbook.
