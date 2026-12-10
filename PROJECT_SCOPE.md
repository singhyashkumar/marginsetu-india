# MarginSetu India — preview scope

## Product goal
A report-first profit and settlement analytics product for Indian marketplace sellers. The first customer problem is simple: upload downloaded order, settlement, return, product-cost and advertising reports and understand profit by SKU, marketplace and period.

## Included in the current visual preview
- Manual CSV / TSV / TXT / XLSX / XLS upload.
- In-browser report parsing and local browser-profile persistence.
- Demo workspace and seeded example data.
- Overview, order, product / COGS, settlement, reconciliation, returns / RTO, advertising, report and import-history views.
- CSV report exports and starter templates.
- Fee, refund, COGS, advertising and expense estimates.
- GST, TCS and TDS are shown as separate report values.

## Explicitly excluded
- No Amazon Selling Partner API / SP-API integration.
- No Flipkart API / partner integration.
- No Meesho API or seller-account integration.
- No OAuth, seller passwords, account-token storage, scraping or scheduled/background sync.
- No automated submission of marketplace disputes or reimbursement claims.

All marketplace data enters through files the seller chooses to upload.

## Financial assumptions
The preview uses a simple operational estimate, not a statutory accounting ledger. Marketplace report columns vary and must be mapped and tested against real anonymized samples. TCS and TDS are treated as withholding / tax-credit values, not ordinary platform expenses. GST and ITC classification must be checked for each applicable supply and seller case by a qualified accountant.

## Production work still required
- Real anonymized report fixtures and versioned parser adapters for each marketplace.
- Parser confidence, reconciliation tolerances and traceability back to original rows.
- Authentication, tenant isolation, authorization tests, secure file handling and production persistence.
- Backup, monitoring, audit log, retention / deletion controls and support tooling.
- Legal, privacy, GST and security review before onboarding external sellers.

The current static preview stores normalized values only in the browser's local storage. It is not a public multi-tenant account system and must not be represented as one.
