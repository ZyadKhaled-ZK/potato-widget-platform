# Potato Widget Platform — archived early snapshot

> **This repository is not the active version.** It is an earlier snapshot of the Potato Widget Platform, published in Week 9 of the FlyRank backend internship, and is kept only as a record.

## Where the project lives now

**[ZyadKhaled-ZK/potato-api](https://github.com/ZyadKhaled-ZK/potato-api)** is the maintained version: hardened validation and JSON error handling, corrected CORS, real provider timeouts, cache headers for widget config, a rebuilt demo customer page, 37 passing tests, a GitHub Actions CI workflow, and a README with real captures and verification results.

## What this snapshot contains

- `server.js`, `db.js`, `geo.js`, `spam.js`, `supabase.js` — the API as it stood then.
- `public/widget.js` and `public/customer-site.html` — the original embed script and an "Acme Corp" demo page.
- `test.js` — the original 19-check script (it expects an already-running, pre-seeded server).
- `Screenshot_20.png` — a screenshot of the older `/tasks` Swagger page, which no longer matched the widget platform.
- `ai/todo-api/` — an unrelated earlier FastAPI exercise.

## What was cleaned up here

- Removed `tasks.db-shm` and `tasks.db-wal`, two leftover SQLite sidecar files that had been committed by accident. SQLite is not used by this project.
- Replaced the old README — which still described the pre-cleanup behaviour and claimed 19 tests — with this pointer.

No further changes are planned in this repository.
