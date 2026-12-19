# Public data contract v1

`releases/current.json` carries schema_version **1**, sequence (positive integer), published_at (UTC seconds), policy `prevention-only-v1`, and records (1–100 in the current runtime). The current serialized release envelope limit is 100 KiB; an increase requires a runtime contract migration, not editing this file alone.

| Record field | Contract |
|---|---|
| id | unique stable slug, lowercase ASCII, 1–64 |
| version | positive integer, strictly increased for changed content |
| type | pattern, alert, news, education, guidance |
| title / summary | Persian, max 160 / 800 |
| actions | 1–8 preventive actions, max 400 each |
| citations | 1–8 citations, each containing url, publisher, retrieved_at, locator |
| status | approved, corrected, retracted |
| risk / locale | prevention / fa-IR |

Citation URLs are exact HTTPS references (max 500 characters); publisher max 80, locator max 200, retrieved_at UTC seconds. A schema-valid URL is **not** authority to retrieve or publish it; the runtime checks its source policy separately. No credentials, names of alleged perpetrators or victim evidence in the release.

Public API:
- GET /api/v1/records — current approved projection, sequence and digest
- GET /api/v1/records/:id — published record
- GET /rss.xml — published records only
- GET /healthz — projection readiness, sequence, digest
- GET /api/v1/source-watch — source monitoring state and candidate titles
- GET /api/v1/signal-schema — safe structured intake taxonomy
- POST /api/v1/signals — bounded consent-based ingress; no raw public read

Base URL: https://kolahbardari-engine.tcommerce.workers.dev

Release updates are append-only through the canonical release-control process, preserve previous records and allow explicit corrections/retractions. JSON byte digest and Git commit are checked before promotion. The D1 storage administrator retains operational control; this is not a claim of hardware WORM.
