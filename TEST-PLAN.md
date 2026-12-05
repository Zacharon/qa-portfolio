# Test plan (drawn from real projects)

Prepared Saturday, December 5, 2026, America/New_York. This plan describes how tests are actually scoped and run in the three public repos used for the Multi Media QA packet. It is not a plan for Chaturbate or any Multi Media product.

## Objective

Show a repeatable way to decide what to test after a code change, run the automated checks, and follow a written manual pass before merge or deploy.

## Products in scope

1. **Live Map** (`Zacharon/live-map`), deployed at https://liveworldmap.netlify.app/. A public-event dashboard with USGS, NASA EONET, NOAA/NWS, and GDACS feeds, plus source-health and partial-data behavior.
2. **Civic Ledger** (`Zacharon/civic-ledger`). A non-partisan officeholder ledger (campaign money, votes, scores, promises). Current README status: build phase, not deployed. Local and test databases use embedded Postgres (PGlite) unless `DATABASE_URL` is set.
3. **vuln-fix-log** (`Zacharon/vuln-fix-log`). A small Python and SQLite helpdesk app used as a worked example. Flaws were planted. It is not a production helpdesk and is not deployed.

Out of scope for this plan: payment gateways, live video, smart TVs, consoles, and any third-party production system.

## How scope is chosen

On these projects, scope starts from the change, not from a generic full-site run every time.

- Read the diff and name the behavior that can break. Examples: [live-map #110](https://github.com/Zacharon/live-map/pull/110) added a shared severity helper and then tested filters, sorting, clustering, and country risk, because each consumer had been treating "unknown" differently. [live-map #95](https://github.com/Zacharon/live-map/pull/95) changed `/api/events` deadlines, so tests targeted timeout, partial `sourceStatus`, and concurrent feeds.
- Prefer a focused regression test for the failure, then run the broader suite. [live-map #115](https://github.com/Zacharon/live-map/pull/115) added `tests/cluster-drawer-regression.mjs` for a null/selected cluster drawer. [live-map #112](https://github.com/Zacharon/live-map/pull/112) added refresh-result cases to `tests/audit-repair-tests.mjs`.
- For Civic Ledger data changes, run unit tests and the Postgres suite. [civic-ledger #23](https://github.com/Zacharon/civic-ledger/pull/23) required vote-attribution unit tests and new `test-pg` checks that a migration verification block refuses drift.
- For UI changes, use a written manual pass and Playwright where it exists. [civic-ledger #30](https://github.com/Zacharon/civic-ledger/pull/30) used a focused Playwright case at 320px width after comparison-control overflow on a narrow phone.
- Live Map's README also lists a manual checklist to run before merging a major pull request (layout, filters, basemaps, event dialogs, and API routes).

## Environments

| Project | Automated | Manual / exploratory |
|---|---|---|
| Live Map | Node 20+, `npm test`, `npm run smoke:production` against the live Netlify site, GitHub Actions validation and scheduled smoke | Browser at desktop and mobile width, local `netlify dev`, deploy previews on pull requests |
| Civic Ledger | Node 24+, pnpm, Vitest, `pnpm test:pg` on real Postgres, Playwright in `apps/web` | Local web app, 320px and desktop layouts. Not a production URL |
| vuln-fix-log | Python 3.11+, pytest | Local only. The repo warns that `vulnerable/` is unsafe on purpose and must not be deployed or exposed to a network |

## Entry and exit criteria

A change is ready to merge only after:

1. The focused regression or new case related to the change has been added or updated, when the change fixes or risks a failure.
2. The project check command has been run: `npm test` (Live Map), `pnpm check` and, when the change touches the database or migrations, `pnpm test:pg` (Civic Ledger), or `pytest` (vuln-fix-log).
3. For Live Map UI or feed changes, the relevant rows of the README manual checklist have been considered, and production smoke is used after deploy (`npm run smoke:production` or the scheduled workflow).
4. Failures are written down (pull request body or a report like the ones in [BUG-REPORTS.md](BUG-REPORTS.md)), including expected vs actual and how the result was verified.

This pass did not re-run the suites. Historical pass counts cited in pull requests are labeled as such in the other files.

## Risks and limits

- Provider outages can fail Live Map's production smoke test even when the page still loads. The README says this is intentional so provider failures are not hidden.
- Civic Ledger is not deployed. End-to-end tests run against the local app, not a public production site.
- vuln-fix-log is a set of worked examples, not a hunt for bugs in unfamiliar production code. The repo states that limit plainly.
