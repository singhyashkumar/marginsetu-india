# MarginSetu India

India-first marketplace profit and settlement analytics preview.

This repository is being initialized for a **manual report upload only** visual/workflow preview. It does not connect to Amazon, Flipkart or Meesho accounts. There is no OAuth, marketplace API access, password collection, scraping or background sync.

## Source bundle

The complete application source, documentation, database draft, test scripts and templates are included in [marginsetu-india-source.zip](./marginsetu-india-source.zip). The GitHub Actions workflow extracts this archive, runs the tests and deploys the static dashboard from `apps/web/`.

The dashboard runs report parsing in the browser. Normalized rows are saved only in that browser profile's local storage; original report files are not uploaded to a server. The first visit displays clearly labelled demo data.

## Status

This is a static preview, not yet a production multi-tenant SaaS. Authentication, backend storage, tenant isolation, server upload controls, production parser fixtures and operational monitoring remain future work.

See `AGENTS.md` and `PROJECT_SCOPE.md` in the source bundle for the full project instructions and boundaries.
