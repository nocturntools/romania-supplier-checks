# Romanian supplier checks: court cases and insolvency (portal.just.ro), ANAF status, balance sheets

Before you pay a Romanian supplier, you want to know: is it in court or in insolvency, is it still active and VAT-registered at ANAF, and do its balance sheets look healthy? The court part is the slow one: portal.just.ro searches by company name, not by CUI, and returns every case where the name appears. These n8n workflows and the MCP setup below do all of it automatically for one company or a whole supplier list, from official public sources (portal.just.ro, ANAF), and give each company a risk level (HIGH / MEDIUM / LOW / INCOMPLETE) with short reasons.

## n8n workflows

| Folder | What it does | Link |
|---|---|---|
| [`n8n/monthly-due-diligence`](n8n/monthly-due-diligence) | Monthly batch due-diligence check of all your suppliers (ANAF status, balance sheets, court cases), from a Google Sheet: risk level written back to the sheet, alert email for new HIGH suppliers, monthly digest | [Monthly Romanian supplier due diligence: ANAF status, financials and court cases](https://n8n.io/workflows/23268) |
| [`n8n/new-supplier-check`](n8n/new-supplier-check) | On-demand form: type one CUI, get a verdict on screen and by email, audit row in Google Sheets | available here only |
| [`n8n/gmail-invoice-check`](n8n/gmail-invoice-check) | Every PDF invoice or SPV ZIP that arrives in Gmail: checks each supplier at ANAF as of the invoice date ([ro-efactura-supplier-check](https://apify.com/nocturntools/ro-efactura-supplier-check)), alerts on HIGH, labels the email `Verificat-OK` or `De verificat manual`, logs each invoice to Google Sheets | submitted to n8n (under review) |

Import a `workflow.json` in n8n (Workflows → Import from file) and follow the README in its folder.

## Use it from an AI agent (MCP)

One click to add the connector:

[![Add to Claude](https://img.shields.io/badge/Add_to-Claude-D97757?style=flat-square&logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Romania%20Supplier%20Checks&connectorUrl=https%3A%2F%2Fmcp.apify.com%2F%3Ftools%3Dnocturntools%2Fro-supplier-monitor%2Cnocturntools%2Fro-supplier-financial-health%2Cnocturntools%2Fro-supplier-litigation%2Cnocturntools%2Fro-efactura-supplier-check) [![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000000?style=flat-square&logo=cursor&logoColor=white)](https://cursor.com/install-mcp?name=romania-supplier-checks&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20vP3Rvb2xzPW5vY3R1cm50b29scy9yby1zdXBwbGllci1tb25pdG9yLG5vY3R1cm50b29scy9yby1zdXBwbGllci1maW5hbmNpYWwtaGVhbHRoLG5vY3R1cm50b29scy9yby1zdXBwbGllci1saXRpZ2F0aW9uLG5vY3R1cm50b29scy9yby1lZmFjdHVyYS1zdXBwbGllci1jaGVjayJ9) [![Install in VS Code](https://img.shields.io/badge/Install_in-VS_Code-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=romania-supplier-checks&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.apify.com%2F%3Ftools%3Dnocturntools%2Fro-supplier-monitor%2Cnocturntools%2Fro-supplier-financial-health%2Cnocturntools%2Fro-supplier-litigation%2Cnocturntools%2Fro-efactura-supplier-check%22%7D)

After adding it, click **Connect** and sign in with Apify (free account). Until you do, the assistant can't see the tools and will fall back to web search. Then make sure the connector is switched on in the chat's tools menu.

Add the four actors to Claude Code (or any MCP client) through the Apify MCP server:

```bash
claude mcp add apify "https://mcp.apify.com?tools=nocturntools/ro-supplier-monitor,nocturntools/ro-supplier-financial-health,nocturntools/ro-supplier-litigation,nocturntools/ro-efactura-supplier-check" -t http
```

Claude Code then shows the server as "Needs authentication": run `/mcp`, pick `apify` and sign in to Apify in the browser. Or skip the sign-in and pass your token from [Apify Console → Settings → Integrations](https://console.apify.com/settings/integrations) with `-H "Authorization: Bearer <your-apify-token>"`.

Through MCP the agent sees only the tool descriptions, not the skill's routing rules: for a company check, ask for ANAF status explicitly (`ro-supplier-monitor`); `ro-efactura-supplier-check` is for invoices. Installing the skill below as well gives the agent the full workflow and verdict rules.

Also listed in the official [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=romania-supplier-checks) as `io.github.nocturntools/romania-supplier-checks`.

Then ask, for example: "Check CUI 14399840: ANAF status, latest balance sheet and court cases." Walkthrough: [Give your AI agent Romanian company data](https://dev.to/nocturntools/give-your-ai-agent-romanian-company-data-supplier-due-diligence-with-claude-and-apify-mcp-2h9b).

## Use it from an AI agent (skill)

Install the agent skill (Claude Code, Cursor, Codex and other agents that read `SKILL.md`):

```bash
npx skills add nocturntools/romania-supplier-checks
```

Then ask, for example: "Here are our 40 suppliers' CUIs. Flag anything risky and tell me why, one line per company." The skill ([`skills/apify-romania-supplier-due-diligence`](skills/apify-romania-supplier-due-diligence/SKILL.md)) routes the agent to the four actors below and gives one HIGH / MEDIUM / LOW / INCOMPLETE verdict per company.

## Actors (Apify Store)

- [ro-supplier-monitor](https://apify.com/nocturntools/ro-supplier-monitor): ANAF registration, inactive taxpayer and VAT status ($0.005 per company)
- [ro-supplier-financial-health](https://apify.com/nocturntools/ro-supplier-financial-health): ANAF balance sheets, negative equity, losses, revenue drop ($0.02 per company)
- [ro-supplier-litigation](https://apify.com/nocturntools/ro-supplier-litigation): court cases from portal.just.ro, insolvency, cases as defendant ($0.05 per company)
- [ro-efactura-supplier-check](https://apify.com/nocturntools/ro-efactura-supplier-check): checks every supplier in your SPV e-Factura invoices against ANAF as of each invoice date ($0.005 per invoice). Try it with [`demo/spv-demo.zip`](demo/spv-demo.zip) (synthetic invoices)

Pay per event on your own Apify account.

## License

[MIT](LICENSE)

---

Not tax or legal advice. Unofficial; not affiliated with ANAF or the Romanian Ministry of Justice.
