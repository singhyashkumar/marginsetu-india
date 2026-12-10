# MarginSetu India

**India-first seller profit and settlement analytics.**

This repository contains a browser-based visual preview for manual marketplace report imports.

## What works in this preview

- Overview dashboard with gross sales, estimated net profit, marketplace fees and payouts.
- Orders, products / COGS, settlements, reconciliation, returns / RTO and advertising views.
- CSV, TSV and TXT report imports, plus XLSX / XLS imports through a lazily loaded SheetJS library.
- Import history and downloadable CSV summaries for P&L, SKU profitability, settlement reconciliation, returns, tax withholding and imports.
- Starter CSV templates for common report types.
- Demo data on first open; the first successful import replaces demo data in that browser profile.
- Browser-local persistence. Original report files are parsed in the browser and are not sent to an application server.

## Strict integration boundary

**No Amazon, Flipkart or Meesho account is connected.** This preview contains no marketplace OAuth, API credentials, seller passwords, scraping or background marketplace sync. Upload your downloaded reports manually, like any other spreadsheet.

TCS and TDS are displayed separately from operating fees. GST / ITC classification and deductions should be verified with your accountant and source statements. Reconciliation flags are leads to investigate, not proof of an incorrect deduction.

## Preview deployment

GitHub Actions validates the inline application JavaScript and deploys the static preview to GitHub Pages on pushes to `preview/manual-dashboard-v1` and `main`. Pull requests to `main` run validation without deploying.

After the first successful Pages run, open **Settings → Pages** and confirm that the build source is set to **GitHub Actions** if GitHub asks for it.

## Important limitations

This is a live-test prototype, not yet the production public multi-tenant SaaS. Data is isolated to the browser profile, not to authenticated seller accounts. There is no backend database, authentication, shared workspaces, encrypted server storage, support console or production operational monitoring yet. Do not upload sensitive customer details or confidential reports to this public preview.

See `PROJECT_SCOPE.md` and `AGENTS.md` for the implementation boundary and working rules.
