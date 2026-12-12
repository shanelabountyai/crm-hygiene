# CRM Hygiene in Brief

*Project write-up dated 2026-12-11, written on 2026-12-12 by a scheduled run. N2, the second workflow in the n8n Automation track (README). It is a sample build on demo data, not a client engagement. Each claim cites the file or commit it rests on. Anything this run could not check is marked "not verified". The repo's decisions live in the PRD artifact and in `NEXT.md` under "Decided (Shane)". This run's own calls are in `docs/DECISIONS.md` D-01.*

## At a glance

| Question | Answer |
|---|---|
| **Who it's for** | Tallgrass Advisory, a fictional firm (README; `fixtures/n2-fixtures.json` `demo_firm`). The intended user is whoever owns that firm's CRM and reviews a list of proposed fixes. The demo line for the portal is "what a CRM looks like after two years" (`docs/DEMO.md`, screen 1). Nobody real uses it: there are no users or customers, and nothing runs on real contacts (README, SETUP.md). |
| **What was decided** | Nothing in HubSpot changes until a person sets a proposal to `accept` in a Google Sheet. That includes merges. Before any write, a before-image goes to the `snapshots` tab (`NEXT.md`, "Decided (Shane)"). Rules find candidates, and Claude judges only borderline pairs. The sure tier is email-only (Shane, 2026-11-03, commit `1c45da9`), because a shared phone can be a household or office line. It uses the same HubSpot portal and n8n instance as N1, not a saas-foundation clone, and has no web port (`NEXT.md`). On 2026-11-04 the borderline targets were revised to "rules miss no borderline duplicate" and "the judge never calls two different people a duplicate", replacing the earlier 90/85 targets (`NEXT.md`; commit `9b591b8`). |
| **What was left out** | The PRD's daily cost cap (P0-9) is not built. Nightly token cost is not measured; only the call count is (`docs/DEMO.md`, "Concede"; `docs/COST_REVIEW.md`). It is not deployed: n8n runs on a laptop (`docs/DEMO.md`). There is no web screen; the review surface is a Sheet tab (`NEXT.md`). Missing-lifecycle-stage tasks never fire live, because HubSpot appears to fill that field on create (SETUP.md). |
| **The complete journey** | Seeded `[demo]` contacts and deals sit in the portal. The 02:00 nightly runs apply, then detect, then judge (`workflows/nightly.json`). The `proposals` tab fills with one row per finding (merge, fill, missing_task or stale_task), each with a tier, and borderline merges get a Claude rationale. A person picks `accept` or `reject` from the dropdown. The next apply re-reads each record, writes a snapshot, writes to HubSpot and records the status. A record edited after the scan comes back as `stale_skipped` and is reopened (`docs/DEMO.md`, screens 1–6). A failing scheduled run sends N1's alert email (verified 2026-11-03, `NEXT.md`). |
| **Why someone comes back in week three** | Not designed for, and not verified. The product's own reason to return is that the nightly scan keeps adding proposals as the CRM changes, and the review queue is where they land (`docs/DEMO.md`, screen 5). The repo records no usage data. The run only happens while n8n is running on Shane's machine (`docs/COST_REVIEW.md`), and Google OAuth in Testing mode lapses every 7 days (SETUP.md), so an unattended week three would stop without someone reconnecting it. |
| **Design** | There is no designed UI. The surfaces are HubSpot itself, a Google Sheet with three tabs (`proposals` A:M, `snapshots` A:F, `run_log` A:R) plus an accept/reject dropdown on column J, and the n8n editor (`NEXT.md`, SETUP.md). The deliberate design choices are in the proposal: every proposal names its kind, records, tier and the fields it `matched_on`, so a reviewer sees why before accepting (`detect/detect.js`; `docs/DEMO.md` screen 2). Before a merge is accepted, the proposal has to show the values the merge would lose (`docs/PHASE1_FINDINGS.md`, Q1). |

## What it is

A nightly n8n workflow over a HubSpot portal. It proposes one fix per finding for three kinds of mess: likely duplicate contacts, contacts missing required fields (owner, company, lifecycle stage), and deals idle past a per-stage limit. It changes nothing until a person accepts the fix (README; `rules/`). Stack: self-hosted n8n, HubSpot, Google Sheets and Claude (`claude-sonnet-5-5` in `workflows/build-judge.js`). It runs on the N1 (speed-to-lead) n8n instance and reuses its credentials and error handler (SETUP.md).

## How it decides

- **Rules first.** Contacts are compared only when they share a blocking key: last name, phone, email domain, or company name. The company-name key was added in Phase 1, because a pair with the same first name at the same company shared none of the PRD's three keys (`docs/PHASE1_FINDINGS.md`). The same email gives the **sure** tier. A shared inbox (`info@`, `sales@`, `hello@`), or the same last or first name (with nicknames) plus a second signal, gives **borderline** (`detect/detect.js`, `rules/match.json`, `rules/nicknames.json`).
- **Claude only on doubt.** Borderline pairs get a verdict of `likely_duplicate`, `likely_not_duplicate` or `unsure`, with a one-sentence reason. A reply that isn't valid JSON is recorded as `unsure` (`workflows/build-judge.js`).
- **What a merge keeps.** A live probe found that the primary's value wins wherever it has one, and the secondary only fills blanks. A merge also returns a new record id, and the old ids answer 200, not 404. Apply therefore detects `already_merged` as "returned id ≠ requested id" (`docs/PHASE1_FINDINGS.md`, Q1).

## What the numbers are

From `scripts/eval.sh` on the seeded demo portal (`NEXT.md`, `docs/DEMO.md`). There are 161 contacts, 12 deals and 77 labelled pairs. The fixtures were written by the same author who wrote the rules, with a held-out set committed before the first run (commit `cdb17ae`).

| Measure | Tuned | Held-out |
|---|---|---|
| Borderline pairs found (TP / FP / FN) | 24 / 15 / 0 | 8 / 6 / 0 |
| Judge right (unsure counts as not right) | 32 of 39 | 10 of 14 |
| Judge said "duplicate" on two different people | 0 | 0 |
| Sure-tier wrong merges | none | none |

The run produced 74 proposals in total and made 53 Claude calls on a fresh scan. The false positives are mostly the shared-phone pairs, by design: separating them is the judge's job, and a person still decides (`NEXT.md`, `docs/DEMO.md`). These numbers show the workflow agrees with its own labelled fixtures on one fictional portal. They do not measure accuracy on any real CRM.

## Status

- **Closed 2026-11-04** (`NEXT.md`). There are no open PRs, and every commit went straight to `main` (`git log`; the GitHub pulls list is empty). The repo has no CI workflow.
- **Not deployed.** It runs locally when n8n is started (`docs/DEMO.md`, `docs/COST_REVIEW.md`).
- **Portal state** was last recorded as "seeded, scanned, 2 merges applied, 1 rejected, rest pending" (`NEXT.md`). Its state today is **not verified**: this run made no HubSpot call.
- **Cost:** only Anthropic calls are metered. Token spend per scan has not been measured (`docs/COST_REVIEW.md`).
- **Earlier write-ups:** an exec brief and LinkedIn posts #160 and #161, recorded as queued in the Ledger (`NEXT.md`). This run did not open them, so whether they overlap this brief, and whether the posts went out, is **not verified**.

## What is next (from the repo, not new proposals)

`NEXT.md` says "Nothing left to pick up." It also leaves these open: re-measure token cost from the Anthropic console (`docs/COST_REVIEW.md`); add the column-J dropdown step to `scripts/eval.sh` after the sheet reset; three known limits in apply (no run_log row when nothing is accepted, a fill's derived value not in its fingerprint, and a possible duplicate task on a retried status write); and the lifecycle-stage probe for when the secondary record is further down the funnel (`docs/PHASE1_FINDINGS.md`).

Technical detail: `docs/WRITEUP.md`.
