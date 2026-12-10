# Agent instructions — MarginSetu India

## User-confirmed project constraints
- Keep this repository and all work separate from ClearCutt.
- First milestone is a visual / functional report-upload preview.
- Do not connect to Amazon, Flipkart or Meesho accounts. No marketplace APIs, OAuth, tokens, passwords, scraping or scheduled sync unless the user explicitly changes scope.
- Use seller-downloaded CSV / Excel / text reports as the only marketplace inputs in this milestone.
- Keep the report import and reconciliation flow simple, explainable and traceable.
- Never claim the static preview is a production multi-tenant SaaS.

## GitHub workflow
- Use the connected GitHub integration or an authenticated local `git` / `gh` CLI for repository creation, branches, commits, PRs, CI checks and merges.
- Do not use TinyFish or browser automation for GitHub operations.
- Before edits, inspect the target repository, current branch and existing files.
- Keep changes scoped; do not overwrite unrelated work.
- Review the full diff, run syntax checks / tests / build, and inspect CI on the exact pushed commit.
- Open a PR for review when appropriate. Never merge unless the user explicitly asks.
- When the user explicitly asks to merge, verify the PR head, mergeability, reviews and all required CI first; then merge directly.
- Do not claim that a push, deployment or merge succeeded without checking the returned GitHub result.

## Data and financial correctness
- Never invent marketplace report columns. Build each parser against anonymized actual examples and preserve source-row references.
- Use integer minor units (paise) for production money calculations; avoid binary floating-point for stored accounting amounts.
- Reconcile orders, settlement line items, payouts, refunds, returns, RTO, COGS and advertising as distinguishable event types.
- Keep TCS / TDS separate from operating fees and profit expenses.
- Make GST classifications and ITC treatment configurable and subject to accountant review.
- Label estimates and unmatched rows clearly. A discrepancy alert is a lead, not proof of a wrongful deduction.

## Privacy and security
- Do not commit seller exports, customer PII, credentials, tokens or secrets.
- Treat imported spreadsheets and their cell contents as untrusted input. Escape output and avoid unsafe HTML injection.
- Keep local preview data in the browser only; do not imply it is uploaded to a server.
- Do not put real customer information into demo fixtures.

## Delivery
- Prioritize a working, readable dashboard and useful exports.
- Run the repository's tests and verify the actual deploy URL before reporting completion.
- Report what is implemented, what is only a prototype, and what still needs real report fixtures or production infrastructure.
