# Demo files

`spv-demo.zip`: a test ZIP shaped like an SPV e-Factura download, with three synthetic invoices (UBL 2.1 / CIUS-RO) and their placeholder signature files. No real transaction.

- Suppliers are real companies with public company data (GREEN TEAM SRL, BITDEFENDER SRL, DANTE INTERNATIONAL SA); the invoice numbers, amounts and dates are made up.
- The buyer is fictitious (`BUYER CONFIDENTIAL TEST SRL`, unassigned CUI, `example.invalid` email, placeholder IBAN).

Used by the example task of the Apify actor `nocturntools/ro-efactura-supplier-check`, which checks each invoice's supplier at ANAF as of the invoice date.

Not tax advice. Unofficial; not affiliated with ANAF.

`efactura-demo-xml-pdf.zip`: the one-click demo of the same actor (its prefilled input). One synthetic e-Factura XML and two synthetic PDF invoices, made as text PDFs. No real transaction.

- `4100000001.xml`: supplier BITDEFENDER SRL (RO18189442), with VAT.
- `factura-solo.pdf`: text layout of a SOLO invoice, supplier Solo Fintech S.R.L. (CUI 44884006), with VAT; the invoice number (`26/SOLO-000123`) is made up and the buyer (`TEST EXEMPLU PFA`, CUI 12345678) is fictitious.
- `factura-vx-0042.pdf`: supplier CUI 22420757 (deregistered at ANAF), shown under a made-up name; the buyer is fictitious.
