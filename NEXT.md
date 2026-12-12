# Next

## 2026-12-12 (scheduled run): project write-up

- **Built:** `docs/BRIEF.md` ("CRM Hygiene in Brief", opens with the At-a-glance block) and `docs/WRITEUP.md` (technical), on branch `docs/writeup-2026-12-11` cut from `main` `7c616ee`. Docs only; every claim cites a file or commit.
- **Decided:** `docs/DECISIONS.md` created with D-01: a new log because none existed, the format taken from the batch-A write-ups because countersign returned 403, week three "not verified", and no connector calls.
- **Left open (Shane):** review and merge the draft PR; rename the files if countersign's layout differs. The portal's state, Anthropic spend and whether LinkedIn #160/#161 were posted are not verified.
- **Gate:** no CI in this repo. The diff is 4 markdown files. `node detect/check.js` and `node detect/check-apply.js` both print OK on `7c616ee`.

**PROJECT CLOSED 2026-11-04.** Nothing left to pick up. PRD: https://claude.ai/artifact/BQBBTKvzCcAysjsWzFdTFg

N2 sheet: https://docs.google.com/spreadsheets/d/1vwwpyjgoN8xu1GPMPlgagbNIyd15KIvgQE7FtJsogRw/edit (tabs `proposals` A:M, `snapshots` A:F, `run_log` A:R).

## Done this session
- `workflows/nightly.json` (`n2Nightly0000001`, built by `build-nightly.js`): schedule 02:00 plus a manual trigger for CLI runs, then Apply, Detect, Judge as Execute Workflow nodes; `errorWorkflow: n1ErrorHandler01`. The three sub-workflows now start from an execute-workflow trigger (the CLI still runs them). Verified by CLI: all three steps succeed.
- `scripts/eval.sh` (live, n8n stopped): offline gates, teardown, seed, sheet reset, nightly, dump (`dev-eval-dump.json`), `detect/score.js`. Result: **EVAL PASS**, 74 proposals, sure tier has zero wrong merges, borderline tuned TP 24 / FP 15 / FN 0, held-out TP 8 / FP 6 / FN 0, judge right 32/39 tuned and 10/14 held-out, 0 likely_duplicate verdicts on different people. 2026-11-04: score.js now gates the revised PRD borderline targets (rules FN 0, judge 0 wrong-merge verdicts); the 90/85 targets were replaced, see PRD Decisions. The FPs are the shared-phone pairs by design; the judge is what separates them.
- SETUP.md.

## Left
1. **Error alert from a scheduled run: VERIFIED 2026-11-03.** A published every-minute throwaway with `errorWorkflow: n1ErrorHandler01` failed; the handler ran (success) and its "Alert owner" Gmail node executed (execution data). Mailbox receipt not checked. Throwaway deleted.
2. **DEMO.md DONE, apply step verified by hand-accepted rows 2026-11-03** (2 merges applied, 1 rejected; portal now holds those 2 merges; fresh slate = `scripts/eval.sh`). The dropdown on column J had to be re-applied once (`n2DevSheetDrop001`); consider adding it to `scripts/eval.sh` after the sheet reset.
3. **Closure DONE 2026-11-04.** Cost review (docs/COST_REVIEW.md), exec brief (shared), DEMO.md, LinkedIn posts #160 (father-and-son sure rule, Impact) and #161 (what a HubSpot merge keeps, MarTech) queued in the Ledger.

## Artifacts
- PRD: https://claude.ai/artifact/BQBBTKvzCcAysjsWzFdTFg
- Exec brief: https://claude.ai/artifact/HGD5yud5GTFUkPbrpaJBB6
- LinkedIn: Lab Intelligence Ledger https://claude.ai/artifact/Ai5xKScgT2sWtqXRQ1ZA8i posts #160, #161

## Portal state now
Seeded by eval.sh and scanned, then the DEMO apply step ran on hand-accepted rows: 2 merges applied, 1 rejected, the rest pending. `scripts/eval.sh` restores a fresh slate.

## Known limits (ponytail notes in code)
- No accepted rows means apply writes no run_log row.
- A fill's derived value is not in its fingerprint: if the source deal's owner changes after the scan, apply writes the old value.
- A write that succeeds but whose status write fails is retried as a new attempt next run (a task could be created twice).

## Decided (Shane), also in the PRD
- Review surface = Sheet tab with an accept/reject dropdown; accepted proposals applied, merges included, after a before-image goes to `snapshots`.
- Rules find candidates; Claude judges only borderline pairs. Sure tier is email-only (2026-11-03).
- Same HubSpot portal as N1; n8n like N1, not a saas foundation clone; no web port.
