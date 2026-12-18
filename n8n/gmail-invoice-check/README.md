# Check supplier invoices from Gmail against ANAF and flag risky ones

For every new email with a **PDF invoice or a ZIP downloaded from SPV (e-Factura)**, the workflow sends the files to the [Romania e-Factura Supplier Check](https://apify.com/nocturntools/ro-efactura-supplier-check) actor, which reads each invoice (supplier CUI, invoice date and number) and checks the supplier in the ANAF registers **as of the invoice date**: inactive taxpayer, deregistered, VAT registration cancelled, unknown CUI. Then:

| Result | What happens |
|---|---|
| **HIGH** risk | Alert email (Slack optional, disabled by default) with supplier, CUI, reason and a link to the email; the email also gets `De verificat manual` |
| **OK** | Gmail label `Verificat-OK` |
| **Unreadable PDF, duplicate, WATCH, unclear** | Gmail label `De verificat manual` |
| **Error** (upload or actor run failed) | Row marked ERROR, "Invoice check failed" email, nothing charged |
| **Every invoice** | One row in Google Sheets |

Emails without a PDF or ZIP attachment end the run quietly. The files are put in a temporary private key-value store in your Apify account and the store is deleted after each run.

n8n gallery: resubmitted (under review).

## Credentials

- **Apify** (OAuth2 on n8n Cloud): **Check invoices at ANAF** and the three HTTP nodes **Create temporary file store**, **Upload files to store**, **Delete temporary file store** (Predefined credential type → Apify OAuth2 API). On n8n Cloud, open the Apify credential and set Allowed HTTP Request Domains to Specific Domains → api.apify.com, otherwise the three store nodes are blocked. Self-hosted: use an Apify API token (Apify node: Authentication = API Key; HTTP nodes: credential type Apify API).
- **Gmail**: **New email with attachment**, **Get Gmail labels**, the two label nodes, **Send HIGH alert email**, **Send error notice**
- **Google Sheets**: **Log to Google Sheets**

## Setup (5 steps)

1. Connect the credentials above. Install the Apify node if it shows as unknown (`@apify/n8n-nodes-apify`).
2. Create a Google Sheet with a tab `Invoice checks` and these columns in row 1: `Received`, `From`, `Subject`, `File`, `Invoice number`, `Invoice date`, `Supplier CUI`, `Supplier`, `Risk`, `Status`, `Reason`, `Estimated cost (USD)`, `Checked at`, `Email link`. Paste its ID in **Settings** → `sheetId`.
3. In Gmail, create the labels `Verificat-OK` and `De verificat manual` (or set your own names in **Settings**).
4. Adjust the search in **New email with attachment** (default `has:attachment (filename:pdf OR filename:zip)`), e.g. `label:facturi`, `from:invoices@example.com`, `subject:factura`.
5. Set `alertEmail` in **Settings**, send yourself a test invoice, then activate.

Try it with the synthetic invoices in [`demo/`](../../demo).

## Cost

Pay per event on your own Apify account: **$0.005 per invoice checked** (status OK or NOT_FOUND) on the Apify Free plan, $0.0045 / $0.004 / $0.0035 on Starter / Scale / Business, plus Apify's run start event ($0.00005 per run). Unreadable PDFs, duplicates, invalid input and ANAF errors are free. The Apify free plan's monthly credit covers a small company's invoices. Each sheet row shows its estimated cost.

Text PDFs only: a scanned PDF has no text and gets `UNREADABLE_PDF` (free, manual-review label). The e-Factura XML from SPV is the legal source; PDFs are read for convenience.

Not tax or legal advice. Unofficial; not affiliated with or endorsed by ANAF. Suppliers that are natural persons (PFA / II / IF) are never named.

The first version of this template (PDF text read in n8n, three checks per supplier) is in [`v1/workflow.json`](v1/workflow.json). Fix of 17 Dec 2026: when v1 finds no usable invoice date it checks ANAF as of the day the email arrived, and such an invoice is now never LOW / `Supplier OK`. A clean result gets `DATE_NOT_VERIFIED` ("Check date manually: invoice date not found, checked on email date") and the `Supplier CHECK` label; HIGH and MEDIUM stay flagged. [dev.to write-up of that version](https://dev.to/nocturntools/steal-this-n8n-workflow-check-every-supplier-invoice-against-anaf-automatically-json-included-550c).
