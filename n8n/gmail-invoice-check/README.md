# Gmail invoice check

For every new email with a PDF invoice, reads the PDF, finds the **supplier's** CUI and the invoice date, checks the company (ANAF status as of the invoice date, balance sheets, court cases), labels the email (`Supplier OK` / `Supplier CHECK` / `CUI not found`), appends one audit row per invoice to Google Sheets and emails an alert for HIGH risk suppliers.

n8n gallery: submitted (under review).

Write-up: https://dev.to/nocturntools/steal-this-n8n-workflow-check-every-supplier-invoice-against-anaf-automatically-json-included-550c

Works with text PDFs; a scanned image has no text and gets `CUI not found`.

## Credentials

- **Apify** (OAuth2 or API token) on the 3 check nodes
- **Gmail** on **On new invoice email**, **Get Gmail labels**, **Label invoice email**, **Send HIGH alert**
- **Google Sheets** on **Log invoice check**

## Setup

1. In Gmail, create three labels: `Supplier OK`, `Supplier CHECK`, `CUI not found` (or your own names, set in **Settings**).
2. Create a Google Sheet with a tab `Invoice checks` and these columns in row 1: `Received`, `From`, `Subject`, `File`, `Status`, `CUI`, `CUI source`, `Supplier name`, `Risk level`, `Reasons`, `Checked at`, `Checked as of`, `Date source`, `Email link`.
3. In n8n, import `workflow.json` (Workflows → Import from file).
4. Install the Apify community node if it shows as unknown: `@apify/n8n-nodes-apify`.
5. Connect the credentials above.
6. Fill in the **Settings** node: your own company's CUI (`myCui`, so it is never taken for the supplier), the log sheet ID, the alert email.
7. Adjust the Gmail search in **On new invoice email** if needed (default: PDF attachments mentioning "factura" or "invoice"), then activate.

## Cost

The checks run on your own Apify account, pay per event, per company checked:

| Check | Actor | Price |
|---|---|---|
| ANAF status | [ro-supplier-monitor](https://apify.com/nocturntools/ro-supplier-monitor) | $0.002 |
| Balance sheets | [ro-supplier-financial-health](https://apify.com/nocturntools/ro-supplier-financial-health) | $0.005 |
| Court cases | [ro-supplier-litigation](https://apify.com/nocturntools/ro-supplier-litigation) | $0.01 |

About **$0.017 per company** for all three. Free during the launch period (until around mid-December 2026). Invalid CUIs and failed checks are not charged.

The ANAF check runs once per distinct invoice date in a poll, so a supplier with invoices on two different dates is checked (and charged) twice for ANAF status.

Not tax or legal advice. Unofficial; not affiliated with ANAF or the Romanian Ministry of Justice.
