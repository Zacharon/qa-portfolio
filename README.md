# QA portfolio for Zachary Hatch

Prepared Saturday, December 5, 2026, America/New_York, as a public QA evidence packet for Zachary Hatch. It supports a Manual QA Engineer (QA Engineer I) application at Multi Media LLC. This repository is not itself an application, and nothing has been submitted to the employer by publishing these files.

This packet shows how Zachary plans tests, writes cases, reports failures, and checks data on software he built. It is not a claim of a prior paid QA job, and it is not experience on a live-streaming, payments, or smart-TV platform.

## Honesty first

- Zachary has not held a paid QA title. The work below is on his own public repositories since June 2026.
- The Multi Media posting also covers payment gateways, live chat, and video streaming on web, mobile, smart TVs, and consoles. Those product surfaces are not in these projects. He would start from the team's cases and product.
- Test counts below were taken from the GitHub trees and pull request text on this date. They are not user counts, uptime, or traffic.

## What is in this folder

| File | What it is |
|---|---|
| [TEST-PLAN.md](TEST-PLAN.md) | How he scopes and runs tests on these projects |
| [TEST-CASES.md](TEST-CASES.md) | Cases in table form, each tied to a real repo and feature |
| [BUG-REPORTS.md](BUG-REPORTS.md) | Five reports reconstructed from merged pull requests |
| [DATABASE-TESTING.md](DATABASE-TESTING.md) | Postgres role, privilege, and migration checks from Civic Ledger |
| [MULTI-MEDIA-MAP.md](MULTI-MEDIA-MAP.md) | Each posting requirement mapped to evidence, plus README gap tables |

## Repositories used for this packet

| Repo | Visibility | Why it is here |
|---|---|---|
| [Zacharon/live-map](https://github.com/Zacharon/live-map) | Public. Live site: https://liveworldmap.netlify.app/ | Manual checklist, production smoke tests, regression tests, and merged bug-fix pull requests in JavaScript |
| [Zacharon/civic-ledger](https://github.com/Zacharon/civic-ledger) | Public. Status on the current README: build phase, not deployed | Vitest unit tests, Playwright end-to-end tests (including accessibility and keyboard), and Postgres tests |
| [Zacharon/vuln-fix-log](https://github.com/Zacharon/vuln-fix-log) | Public | Python tests and write-ups around a small SQLite helpdesk app. The flaws were planted as worked examples, which the repo itself states |

Other projects with substantial tests (MindWand, the Creations by Hatch site, merged Open States scraper fixes) are not the primary evidence in this packet. They can be added later if Zachary wants a wider set.

## Verified test surfaces (current main trees, December 5, 2026)

### Live Map

- 38 files under `tests/`, including fixtures, helpers, and the runner `tests/run-tests.mjs`.
- `npm test` runs the platform suite, the repository validator, an end-to-end smoke script, and a source-explorer smoke script.
- Other scripts include `npm run smoke:production`, `npm run test:audit-repair`, and `npm run check:syntax`.
- Five GitHub Actions workflow files: `validate.yml`, `production-smoke-test.yml`, `security.yml`, `cloudflare-validation.yml`, and `labeler.yml`. The first three are the ones that validate the product, smoke-test production, and scan for browser-side secrets.
- The README already includes a written manual testing checklist (layout, filters, basemaps, APIs).

### Civic Ledger

Counted test files in the suites below on current `main`. This is a breakdown, not a single headline metric, and it does not include fixtures or helper modules.

| Suite | Test files counted |
|---|---|
| `packages/core/test/*.test.ts` | 27 |
| `packages/ingest/test/*.test.ts` | 24 |
| `packages/db/test/*.test.ts` | 6 |
| `packages/mcp/test/*.test.ts` | 3 |
| `test-pg/*.pgtest.ts` (real Postgres) | 11 |
| `apps/web/e2e/*.spec.ts` (Playwright) | 16 |
| `apps/web/e2e-real/*.spec.ts` | 1 |
| **Total in those folders** | **88** |

Commands on the current root `package.json`: `pnpm test` (Vitest), `pnpm test:pg` (Vitest with `vitest.pg.config.ts`), and `pnpm check` (lint, typecheck, unit tests, and build). Playwright lives in `apps/web` (`playwright.config.ts`).

Dated local result, not re-run in this pass: in [pull request #23](https://github.com/Zacharon/civic-ledger/pull/23) on November 18, 2026, Zachary recorded `vitest 827/827`, `test:pg 91/91`, and CI `14/14` including e2e, before merge. Those numbers are from that pull request, not from a fresh run today.

### vuln-fix-log

- 11 `tests/test_*.py` modules plus `conftest.py`, run with pytest.
- The README describes six planted findings, each with a write-up, a fix, and tests that the old code still shows the flaw and the new code refuses it.
- One merged pull request: [#1, Document administrative remediation records](https://github.com/Zacharon/vuln-fix-log/pull/1).
- The current README still says CI has not run on GitHub. This pass did not re-run those workflows, so that line is left as "confirm before any README push."

## What this packet deliberately leaves out

- Secrets, `.env` values, API keys, and production credentials.
- Exploit steps, payloads, or copy from `vuln-fix-log/vulnerable/` or `exploits/`.
- Invented traffic, users, uptime, or tools he has not used.
- Test counts from other repos that were not re-counted in this pass.

Full code available on request.
