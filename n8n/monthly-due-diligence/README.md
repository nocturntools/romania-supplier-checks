# Monthly supplier due diligence

A monthly batch due-diligence check of all your suppliers (ANAF status, balance sheets, court cases). On the 1st of every month it reads your supplier list from Google Sheets, checks every Romanian company and writes a risk level (HIGH / MEDIUM / LOW / INCOMPLETE) with short reasons back into the sheet. Suppliers that just became HIGH trigger an alert email; everyone gets a monthly digest.

n8n gallery: [Monthly Romanian supplier due diligence: ANAF status, financials and court cases](https://n8n.io/workflows/23268)

## Credentials

- **Apify** (OAuth2 or API token) on the 3 check nodes
- **Google Sheets** on the 3 sheet nodes
- **Gmail** on the 3 email nodes

## Setup

1. Create a Google Sheet with a tab `Suppliers` and these columns in row 1: `CUI`, `Supplier name`, `Notes`, `Risk level`, `Risk reasons`, `ANAF status`, `Financial flags`, `Court cases`, `Last checked`, `Previous risk level`. One CUI per row (with or without "RO").
2. In n8n, import `workflow.json` (Workflows → Import from file).
3. Install the Apify community node if it shows as unknown: `@apify/n8n-nodes-apify`.
4. Connect the credentials above.
5. Fill in the **Settings** node: sheet ID (from the sheet URL), digest email, alert email, thresholds.
6. Click **Execute workflow** to test, then activate.

## Cost

The checks run on your own Apify account, pay per event, per company checked:

| Check | Actor | Price |
|---|---|---|
| ANAF status | [ro-supplier-monitor](https://apify.com/nocturntools/ro-supplier-monitor) | $0.005 |
| Balance sheets | [ro-supplier-financial-health](https://apify.com/nocturntools/ro-supplier-financial-health) | $0.02 |
| Court cases | [ro-supplier-litigation](https://apify.com/nocturntools/ro-supplier-litigation) | $0.05 |

About **$0.075 per company** for all three (≈ $75 per 1,000), at the Apify Free-plan prices; paid Apify plans pay less. Invalid CUIs and failed checks are not charged.

Not tax or legal advice. Unofficial; not affiliated with ANAF or the Romanian Ministry of Justice.
