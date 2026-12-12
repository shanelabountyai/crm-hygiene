# CRM Hygiene (N2): technical write-up

*Written 2026-12-12 by a scheduled run, for `main` at `7c616ee`. Demo data only, on a fictional firm (README). Every number below is agreement between the workflow and fixture labels written by the same author on one HubSpot portal. None of it measures accuracy on a real CRM.*

## 1. Shape of the system

| Part | Where | Rule |
|---|---|---|
| Rule tables | `rules/match.json`, `nicknames.json`, `required_fields.json`, `stale.json` | data, not code; per-stage idle limits (for example `contractsent` 10 days, `qualifiedtobuy` 21) |
| Detectors | `detect/detect.js` | pure, with no I/O: "the same file runs in the n8n Code node and in check.js" (file header) |
| Offline gates | `detect/check.js`, `detect/check-apply.js` | detectors and apply logic against `fixtures/n2-fixtures.json`, no network |
| Live scoring | `detect/score.js` | maps live HubSpot ids back to fixture keys by email or deal name; reports tuned and held-out separately |
| Workflows | `workflows/build-*.js` → `detect.json`, `judge.json`, `apply.json`, `nightly.json`, plus `seed`/`teardown` and `dev-*` probes | generated JSON imported into n8n; IDs such as `n2Nightly0000001` |
| Fixtures | `fixtures/build.py`, `gen_seed.py`, `n2-fixtures.json` | 1 company, 161 contacts, 12 deals, 77 pairs, 55 expected proposals |
| Eval | `scripts/eval.sh` | offline gates → build → import → publish → teardown → seed → sheet reset → nightly → dump → score |

Runtime: the N1 n8n instance (`~/.n8n-speed-to-lead`) with HubSpot, Google Sheets and Anthropic credentials and N1's `n1ErrorHandler01` (SETUP.md). The sheet ID is hard-coded in the builders. Credentials live in n8n, not in the repo (`docs/DEMO.md`).

## 2. The hard problems and how they were solved

### 2.1 Which pairs to compare

Comparing every contact with every other doesn't scale, so pairs are compared only inside a shared blocking key: last name, normalised phone, email domain, or normalised company name. The PRD named the first three. The fourth was added after one fixture pair turned out to share none of them (`docs/PHASE1_FINDINGS.md`). The fixture builder asserts that every tiered pair shares a blocking key and refuses to write otherwise. Normalisation: email loses `+tags` and, for dot-insensitive domains, its dots; phone keeps digits and drops a leading US `1`; company drops punctuation and legal suffixes (`detect/detect.js`).

### 2.2 What counts as "sure"

At first, the same phone plus a name was sure. Two tuned pairs broke that on purpose: a father and son on one home line, and two people with the same surname on one office line. A first-name requirement still merged the father and son, so the sure tier became email-only and shared phones moved to borderline (Shane, 2026-11-03; commit `1c45da9`; `docs/PHASE1_FINDINGS.md`). The gate is "sure tier makes zero wrong merges", and it holds on both sets (`NEXT.md`).

### 2.3 Claude as a judge, not a decider

Only borderline merges go to the model (`claude-sonnet-5-5`). It returns a JSON verdict from three values plus a reason that names the deciding fields. If the reply doesn't parse, the verdict is `unsure` (`workflows/build-judge.js`). The verdict is written as a rationale on the proposal row. A person still accepts or rejects. Steady state re-judges only new or changed pairs (`docs/COST_REVIEW.md`).

### 2.4 What a HubSpot merge actually does

This was probed live before any apply code existed (`workflows/dev-probe-merge.json`, `docs/PHASE1_FINDINGS.md` Q1):

- the primary's value wins wherever it has one, and the secondary only fills blanks. So choosing the primary decides what is lost, and the default primary is the older record;
- the secondary's email moves to `hs_additional_emails`;
- the merge returns a **new** id, and a `GET` on either old id answers **200 with the new id**. So `already_merged` is "returned id ≠ requested id", and the stale check and snapshot key on the id returned by the read.

The probe did not test the lifecycle stage when the secondary is further down the funnel. Three expected merges carry `unverified` until a probe confirms HubSpot's documented "furthest stage wins".

### 2.5 Which deal property means "activity"

On deals the property is `notes_last_updated`. `hs_last_sales_activity_timestamp` does not exist on deals in this portal. Back-dated engagements set it, so fixtures can seed a stale deal by back-dating a note (`workflows/dev-probe-deal-activity.json`, `docs/PHASE1_FINDINGS.md` Q2).

### 2.6 Apply without surprises

Apply handles one proposal per loop pass: re-read its records, decide, append a before-image to `snapshots`, write to HubSpot, then write the status. Each proposal kind has its own fingerprint, so a record edited after the scan is `stale_skipped` and reopened with a new fingerprint. A 404 (archived) also decides `stale_skipped`. Run counts go to `run_log`: applied, stale_skipped, already_merged, failed, guard_refused and rejected (`workflows/build-apply.js`, commits `d121e33`, `eeae225`). Every detector and the teardown touch only records with `demo_record=true` or named `[demo] …` (SETUP.md).

## 3. Testing and gates

| Gate | Result | Source |
|---|---|---|
| `node detect/check.js` (offline) | tuned borderline TP/FP/FN 24/15/0, held-out 8/6/0, sure-tier wrong merges none, "OK" | re-run by this scheduled run on `7c616ee`, 2026-12-12 |
| `node detect/check-apply.js` (offline) | "OK: apply decide/request/triage/snapshots and sheet upsert" | re-run by this run, 2026-12-12 |
| `scripts/eval.sh` (live) | EVAL PASS: 74 proposals; judge right 32/39 tuned, 10/14 held-out; 0 "duplicate" verdicts on different people | `NEXT.md` (2026-11-04); `docs/DEMO.md` (2026-11-03) |
| Nightly by CLI | exit 0, all three steps succeeded | `docs/DEMO.md` |
| Apply on hand-accepted rows | 2 applied, 0 stale, 0 failed, snapshot before each write, a run_log row | `docs/DEMO.md` (2026-11-03) |
| Error alert from a scheduled run | the handler ran and the Gmail node executed; mailbox receipt not checked | `NEXT.md` |
| CI | none configured (no `.github/workflows`); `eval.sh` is not in CI by design | repo tree; `docs/COST_REVIEW.md` |

The live eval needs the portal, n8n and credentials, so this run did not re-run it.

## 4. What broke, and what it taught

- **The service key had no deal scopes.** `crm.objects.deals.read`/`write` were added on 2026-11-02, and N1's SETUP.md still lists the old scope set (`docs/PHASE1_FINDINGS.md`).
- **`n8n execute` parks a Wait node over 65 s** and skips everything after it, so CLI waits stay at 60 s or less (`docs/PHASE1_FINDINGS.md`).
- **HubSpot refused contacts whose email matched one already stored, ignoring case.** Five email-unique pairs were dropped (171 → 161 contacts, 82 → 77 pairs) (commit `6a391ac`; `docs/PHASE1_FINDINGS.md`).
- **The search index lags archives,** so teardown waits 20 s between passes (commit `1ab5c16`).
- **HubSpot fills `lifecyclestage` on create** (inferred, not proven), so two fixture tasks never show live, and `score.js` leaves them out (SETUP.md).
- **Re-importing a workflow un-publishes it,** so publish again after each import (SETUP.md).
- **A sheet reset can lose the column-J dropdown**; it had to be re-applied once (`NEXT.md`).

## 5. Limits and not verified

- **Agreement with the author's own labels** on one fictional portal, not accuracy on a real CRM.
- **No cost cap** (PRD P0-9 not built). **Token cost** is not measured; only the call count is (53 on a fresh scan).
- **Known apply limits** (`NEXT.md`): with no accepted rows, apply writes no run_log row; a fill's derived value is not in its fingerprint; a write that succeeds while its status write fails is retried next run, so a task could be created twice.
- **Operational:** it runs only while n8n is up on a laptop. Google OAuth in Testing mode lapses every 7 days (SETUP.md).
- **Not verified in this run:**
  - the portal's current state and whether the nightly still runs;
  - whether the alert email reached the mailbox (it wasn't checked at the time either);
  - Anthropic spend;
  - the content of the PRD and exec brief artifacts, which this run could not open;
  - whether LinkedIn #160 and #161 were posted.

## 6. Sources

`README.md` · `SETUP.md` · `NEXT.md` · `docs/DEMO.md` · `docs/COST_REVIEW.md` · `docs/PHASE1_FINDINGS.md` · `detect/*.js` · `rules/*.json` · `workflows/build-*.js` · `fixtures/n2-fixtures.json` · `scripts/eval.sh` · commits `cdb17ae`, `6a391ac`, `1ab5c16`, `1c45da9`, `d121e33`, `eeae225`, `9b591b8`, `7c616ee`. No pull requests exist in this repo.
