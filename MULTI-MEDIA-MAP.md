# Multi Media LLC posting map and README gaps

Prepared Saturday, December 5, 2026, America/New_York.

Posting reviewed from the Workable page https://apply.workable.com/multimediallc/j/CDA26CF98C/. Nothing was submitted to the employer in the course of preparing this packet.

The posting's "You Will" and "You Have" lines are the requirements mapped below. "Database testing" is not a named requirement on the Workable page. It is included as supporting evidence because Civic Ledger has real Postgres tests, and this packet was asked to show that skill.

## Posting requirement to evidence

| Posting requirement | Evidence in this packet | Honest gap |
|---|---|---|
| Write test cases for manual testing, and test them (the team tests simultaneously; that part is their process) | Live Map README already has a written manual checklist. [TEST-CASES.md](TEST-CASES.md) LM-01 to LM-04 are those items. Civic Ledger has Playwright cases, including a 320px comparison case in [PR #30](https://github.com/Zacharon/civic-ledger/pull/30) | He has not written cases inside a QA team's shared tool or tested simultaneously with a QA team |
| Review code changes to understand what needs to be tested | [TEST-PLAN.md](TEST-PLAN.md) and bug reports BR-01 to BR-05 show tests added or scoped from a specific diff (severity helper, events deadline, refresh feedback, comparison overflow, vote attribution) | This is review of his own pull requests, not review of a teammate's change on a large consumer platform |
| Experience with white box testing | Unit and integration tests against application code and SQL: Live Map `tests/*.mjs`, Civic Ledger Vitest plus `test-pg/roles.pgtest.ts`, [DATABASE-TESTING.md](DATABASE-TESTING.md) | White-box testing on his own codebases, not as a hired QA Engineer I |
| You've written test cases independently | 38 files under Live Map `tests/`; 88 test files counted in the Civic Ledger suites listed in [README.md](README.md); 11 pytest modules in vuln-fix-log | Independent work on his own products since June 2026, not a prior QA employment test bank |
| Determining scope functionality for a variety of projects | Three different systems: a live public dashboard, a Next.js/Postgres ledger, and a Python/SQLite worked example. Scope examples are in [TEST-PLAN.md](TEST-PLAN.md) | Not yet scoped tests for payments, live chat, or video streaming, or for smart TVs and consoles |
| Self-motivated to learn new technologies / pick up skills | Public work in JavaScript, TypeScript, Python, Playwright, Vitest, pytest, Postgres, and GitHub Actions | No claim about Multi Media's internal tools |
| Willing to break things (go-getter) | Production smoke that is allowed to fail when a provider is down; privilege tests that expect SQL failures; vote-attribution tests that were red on the parent commit ([PR #23](https://github.com/Zacharon/civic-ledger/pull/23)) | No chaos or game-day testing on a high-traffic live-streaming site |
| Troubleshooting user issues | Live Map production smoke, source-health, and refresh-feedback fix (BR-03). Civic Ledger form/UI overflow on a phone (BR-04) | No formal customer-support or ticket-queue QA job |
| Bonus: Python or JavaScript | JavaScript/TypeScript in live-map and civic-ledger; Python in vuln-fix-log (pytest) | Comfortable in both; not a claim of Django/Spring or their exact stack |
| Identify opportunities for testing tools and implementing those ideas | He added focused regression files, Playwright coverage, a scheduled production smoke workflow, and a Postgres test suite. vuln-fix-log compares scanners to tests at a high level | Tooling was chosen for his own repos, not for Multi Media's platform |
| Work on payments, live chat, video streaming, browsers, mobile, smart TVs, consoles | Mobile-width and 320px phone UI tests exist (Live Map checklist; Civic Ledger PR #30). Browser end-to-end smoke exists on Live Map | No live video, payment-gateway, smart-TV, or console testing in these repos |
| Database testing (not a named posting line; supporting skill) | [DATABASE-TESTING.md](DATABASE-TESTING.md) from Civic Ledger `test-pg` | Not testing Multi Media's data stores |

## README notes as of December 5, 2026

- `Zacharon/civic-ledger` README was updated the same day with a Testing section (commit message: `docs: add Testing section and refresh README`).
- `Zacharon/vuln-fix-log` README status wording was updated the same day (`docs: update README status wording`). It claims no passing CI run and includes no Actions badge.
- `Zacharon/live-map` still needs a Testing section near the top. A direct push to `main` was blocked by a repository rule that requires a pull request. The gap table below still applies to the current `main` README.

## Gap table: live-map README (current GitHub README)

| Posting need | Does the current README show it? | Gap |
|---|---|---|
| Manual testing | Yes. A "Manual testing checklist" lists layout, dashboards, basemaps, filters, dialogs, and API routes | The checklist is far down a long product README, so a hiring manager may miss it |
| Written test cases | Partially. The checklist is a case list. Automated tests are named as commands (`npm test`, `smoke:production`) | Little explanation of individual cases or how a failure is reported |
| Bug reports | Weak. There is troubleshooting for smoke and validation failures, but no sample bug reports or links to fix PRs like #95, #110, #112 | Add links to those pull requests, or keep them in this packet only |
| White-box / some coding | Partial. Test and validation commands are documented in JavaScript/Node | Does not say "white-box" or show a short test sample |
| Database testing | No, and it should not pretend to. Stored USGS/Postgres is not presented as a QA suite in the README | Leave this to Civic Ledger |
| Overall | Strong product documentation, weak as a QA-hiring scan | A Testing section was drafted to place near the top. A direct push to `main` was blocked by a pull-request rule. |

## Gap table: civic-ledger README (as it stood before the December 5, 2026 Testing-section update)

| Posting need | Does the current README show it? | Gap |
|---|---|---|
| Manual testing | No | The README does not mention a manual pass, Playwright, or narrow-phone checks |
| Written test cases | Weak. It only says `pnpm check` includes test | It does not list suites, file counts, or how to run `pnpm test:pg` or Playwright |
| Bug reports | No | No link to #23 or #30 |
| White-box / some coding | Partial. Stack (Next.js, Postgres, pnpm, PGlite) is visible | Testing is one word in a command list |
| Database testing | Hint only (`pnpm db:migrate`, PGlite vs `DATABASE_URL`) | No mention of role privilege tests or `pnpm test:pg` |
| Overall | The previous README was about 47 lines and mainly architecture pointers and dev setup | A Testing section was added on December 5, 2026. |

## Gap table: vuln-fix-log README (as it stood before the December 5, 2026 status-wording update)

| Posting need | Does the current README show it? | Gap |
|---|---|---|
| Manual testing | Not really, and that is fair. This is an automated, local worked example | Do not invent a manual product checklist |
| Written test cases | Yes. Findings table, pytest commands, and the find / prove / fix / verify loop | Very security-exercise framed, not "QA Engineer I manual cases" |
| Bug reports | Partial. `findings/F-01` through `F-06` are written reports, but the flaws were planted | The README already says the flaws were planted. Keep that honesty |
| White-box / some coding | Yes. Python, tests, and write-ups | Good match for the Python bonus, if framed as a worked example |
| Database testing | Only in the sense of SQLite findings in a toy app | Do not use this repo to show production database testing; use Civic Ledger |
| Overall | Already unusually clear and honest | Status wording was updated on December 5, 2026 so the README claims no passing CI run and includes no Actions badge. |

## Suggested use for the application

This packet is in the public `Zacharon/qa-portfolio` repository so a hiring manager can read the test plan, cases, and bug reports. Do not attach exploit material from vuln-fix-log.
