# Demo files

`spv-demo.zip`: a test ZIP shaped like an SPV e-Factura download, with three synthetic invoices (UBL 2.1 / CIUS-RO) and their placeholder signature files. No real transaction.

- Suppliers are real companies with public company data (GREEN TEAM SRL, BITDEFENDER SRL, DANTE INTERNATIONAL SA); the invoice numbers, amounts and dates are made up.
- The buyer is fictitious (`BUYER CONFIDENTIAL TEST SRL`, unassigned CUI, `example.invalid` email, placeholder IBAN).

Used by the example task of the Apify actor `nocturntools/ro-efactura-supplier-check`, which checks each invoice's supplier at ANAF as of the invoice date.

Not tax advice. Unofficial; not affiliated with ANAF.
