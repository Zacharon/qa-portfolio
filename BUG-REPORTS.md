# Bug reports

Prepared Saturday, December 5, 2026, America/New_York.

These five reports are reconstructed from merged pull request descriptions and follow-up comments that Zachary wrote or recorded on GitHub. They are not copies of tickets from a QA tool, and Live Map's GitHub issues for these items were not filed as separate bug tickets (open and closed issues reviewed in this pass were mostly "Wayfinder" design notes). Each report is labeled accordingly.

No secrets, production data, or exploit steps are included.

---

## BR-01. `/api/events` kept running after the function timeout

- **Kind:** Reconstructed from a merged pull request, not from a pre-existing issue ticket.
- **Project / feature:** Live Map, `/api/events` and `/.netlify/functions/events`.
- **Source:** [Zacharon/live-map#95](https://github.com/Zacharon/live-map/pull/95), merged October 28, 2026.
- **Environment:** Production function timeout behavior described in the PR: `/.netlify/functions/events` returned no status and no bytes within 25 seconds, while `/` and `/api/sources` returned 200. A local run was still inside the fifth official feed at 20 seconds.
- **Severity (as discussed in the PR):** High for the events API. The map page could load while the events endpoint never returned.

### Steps to reproduce (from the PR)

1. Call the events function or `/api/events` when several official feeds are slow.
2. Observe that official feeds were awaited one after another, each with a 15 second timeout, and that the handler waited for the slowest provider with no overall deadline.

### Expected

The events endpoint returns before the platform function timeout, including when some providers are slow or fail. Other providers' events can still be returned. A timed-out provider is marked degraded or unavailable in `sourceStatus`.

### Actual (before the fix)

The handler could still be running after the browser and the Netlify synchronous function had given up. Production `/.netlify/functions/events` returned no status and no bytes within 25 seconds.

### Fix and verification (from the PR)

- A shared 8 second orchestration deadline; in-flight fetches abort so the function can return.
- Official feeds run concurrently so their timeouts no longer stack.
- Tests: `node tests/events-deadline-tests.mjs` (deadline returns partial `sourceStatus`, feeds overlap). Also `tests/run-tests.mjs`, `tests/public-provider-tests.mjs`, `npm run check:syntax`, and `npm run validate` as recorded in the PR.
- The PR also recorded a local post-fix handler result of HTTP 200 in 4.5 seconds. That figure is from the pull request text, not from a re-run in this pass.

**Status:** Fixed and merged in #95.

---

## BR-02. Missing severity was treated as low or zero

- **Kind:** Reconstructed from a merged pull request, not from a pre-existing issue ticket.
- **Project / feature:** Live Map event severity (filters, sorting, clustering, country risk, threat level).
- **Source:** [Zacharon/live-map#110](https://github.com/Zacharon/live-map/pull/110), merged November 17, 2026.
- **Environment:** Application code on the branch before the shared helper landed. Not a production traffic incident report.

### Steps to reproduce (from the PR)

1. Process or display events whose severity is missing, genuinely zero, or a known score.
2. Read the value from more than one consumer (normalizers, filters, sorting, clustering, change awareness, threat level, country risk).

### Expected

Unknown, genuine zero, and known scores stay distinct. Unknown has its own filter band and sorts after known zero. Country risk counts unknown-severity events but leaves them out of severity-weighted pressure. An all-unknown cluster stays unscored.

### Actual (before the fix)

Missing severity used to turn into low/0, 25, or a default 20, depending on which consumer read it.

### Fix and verification (from the PR)

- Shared nullable severity helper in `src/events/severity.js`.
- Focused tests in `tests/unknown-severity-tests.mjs`.
- Zachary's merge comment on November 17, 2026 recorded a local re-check after conflict resolution: `check:syntax` pass, unknown-severity tests pass, audit-repair 51/51, `run-tests` all passed, validator `--offline` 10/10, and CI green on that commit. Those results were not re-run in this pass.

**Status:** Fixed and merged in #110.

---

## BR-03. Manual refresh always said "Refreshed"

- **Kind:** Reconstructed from a merged pull request, not from a pre-existing issue ticket.
- **Project / feature:** Live Map operator UI, manual refresh feedback.
- **Source:** [Zacharon/live-map#112](https://github.com/Zacharon/live-map/pull/112), merged November 17, 2026.
- **Environment:** Dashboard UI. The PR also notes related source-URL handling for NWS alert links.

### Steps to reproduce (from the PR)

1. Trigger a manual refresh when the outcome is success, partial data, no provider data, or failure.
2. Read the button's reported status, including when an older request finishes after a newer one.

### Expected

The button reports the real result (reports refreshed, partial data, no provider data, saved public reads, public snapshots, or refresh failed). An older timer must not overwrite feedback for a newer request.

### Actual (before the fix)

Manual refresh used to say "Refreshed" whatever the outcome.

### Fix and verification (from the PR)

- Result-specific feedback and generation guards.
- Regressions added to `tests/audit-repair-tests.mjs`.
- On 2026-11-17 the PR recorded `node --test tests/audit-repair-tests.mjs` as 65 pass, 0 fail, and 67/67 on the merged tree after conflict resolution, plus `run-tests` passing and CI green on that commit. Those counts were not re-run in this pass.

**Status:** Fixed and merged in #112. The PR also recorded that browser and keyboard acceptance had not been run on the first draft of the branch.

---

## BR-04. Comparison controls overflowed on a 320px phone

- **Kind:** Reconstructed from a merged pull request, not from a pre-existing issue ticket.
- **Project / feature:** Civic Ledger research/comparison UI.
- **Source:** [Zacharon/civic-ledger#30](https://github.com/Zacharon/civic-ledger/pull/30), merged December 4, 2026.
- **Environment:** Narrow phone layout (320px). Civic Ledger is not deployed; this was a local/UI fix.

### Steps to reproduce (from the PR)

1. Open a comparison with four members.
2. View it at 320px width.
3. Inspect Remove links and percentage meters.

### Expected

Controls stay inside their columns and remain usable. Remove links are a usable tap target. Percentage labels remain readable.

### Actual (before the fix)

Four members could fit side by side on a 320px phone, but the Remove links and percentage meters could extend outside their columns.

### Fix and verification (from the PR)

- Links wrap and retain a 44px minimum target height. Percentage labels can wrap in their own columns.
- A focused Playwright test, which the PR says passed locally in Chromium at 320px, checks all four targets, a 100% label, page width, and removal of the selected member.

**Status:** Fixed and merged in #30.

---

## BR-05. House votes could be attributed using the wrong chamber's term

- **Kind:** Reconstructed from a merged pull request (a re-check of earlier review findings), not from a pre-existing issue ticket.
- **Project / feature:** Civic Ledger vote attribution and related data checks.
- **Source:** [Zacharon/civic-ledger#23](https://github.com/Zacharon/civic-ledger/pull/23), merged November 18, 2026. The PR also fixed audit-guard bypasses and added a migration drift check. This report covers the vote-attribution finding.
- **Environment:** Application rules plus tests. A later comment describes a replay over a copy of a 119th Congress snapshot. That replay is described in the PR; this packet does not copy snapshot data.

### Steps to reproduce (from the PR)

1. Take a House vote on a day when a House term ended the day before and a Senate term starts that day.
2. Resolve `partyAtVote` / term attribution.

### Expected

Only terms in the roll call's chamber are eligible. In the review's case, the House vote is attributed to the House term and never matches the Senate term. A vote more than 2 days after a term's recorded end, or with no term in that chamber, is unattributed.

### Actual (before the fix)

The re-check of pull request #22 found this as a medium finding: attribution could use the wrong chamber's term. The PR states the new unit tests were red on the parent commit and green after the fix.

### Fix and verification (from the PR)

- Same-chamber eligibility and a bounded 2-day window, documented in project decision A98.
- New tests, including the House/Senate case and 2-day vs 3-day boundaries.
- Zachary recorded before merge: the new attribution tests fail on the parent commit and pass on the branch; `vitest 827/827`, `test:pg 91/91`; CI 14/14 including e2e. He also noted that the SQL resolver itself had been run on fixtures and seed data, and that a later snapshot replay re-implemented the rule in JavaScript. Those results were not re-run in this pass.

**Status:** Fixed and merged in #23.

---

## What is not included

- No planted "finding reports" from vuln-fix-log are written up here as if they were production bugs. That repo is a worked example with planted flaws. See [TEST-CASES.md](TEST-CASES.md) VF-01 and the repo README.
- Civic Ledger issue #6 (`security: remediate pre-existing MCP transitive production audit findings`) exists, but the details were not used as a sample report in this pass.
