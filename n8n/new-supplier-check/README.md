# New supplier check (on demand)

An n8n form where anyone on your team types a supplier's CUI and their email. The workflow checks that one Romanian company (ANAF status, balance sheets, court cases), shows the risk level on the form (usually 1–2 minutes), emails a verdict with reasons and logs every check as a row in Google Sheets (audit trail).

Available here only (not in the n8n gallery).

## Credentials

- **Apify** (OAuth2 or API token) on the 3 check nodes
- **Google Sheets** on **Log check to sheet**
- **Gmail** on **Send verdict email**

## Setup

1. Create a Google Sheet with a tab `Onboarding checks` and these columns in row 1: `Timestamp`, `CUI`, `Supplier name`, `Requested by`, `Risk level`, `Risk reasons`, `ANAF status`, `Financial flags`, `Court cases`, `Notes`.
2. In n8n, import `workflow.json` (Workflows → Import from file).
3. Install the Apify community node if it shows as unknown: `@apify/n8n-nodes-apify`.
4. Connect the credentials above.
5. Fill in the **Settings** node: log sheet ID and the CC email.
6. Activate the workflow and share the **Production URL** of **On form submission** with your team (use the Test URL while testing).

## Cost

The checks run on your own Apify account, pay per event, per company checked:

| Check | Actor | Price |
|---|---|---|
| ANAF status | [ro-supplier-monitor](https://apify.com/nocturntools/ro-supplier-monitor) | $0.005 |
| Balance sheets | [ro-supplier-financial-health](https://apify.com/nocturntools/ro-supplier-financial-health) | $0.02 |
| Court cases | [ro-supplier-litigation](https://apify.com/nocturntools/ro-supplier-litigation) | $0.05 |

About **$0.075 per company** for all three (≈ $75 per 1,000), at the Apify Free-plan prices; paid Apify plans pay less. Invalid CUIs and failed checks are not charged.

Not tax or legal advice. Unofficial; not affiliated with ANAF or the Romanian Ministry of Justice.
