# Decisions — CRM Hygiene (N2)

This repo had no decision log before 2026-12-12. Product decisions made earlier live in the PRD artifact (linked in README) and in `NEXT.md` under "Decided (Shane)". This file starts the numbered log, so later calls get the next `D-` number.

## D-01 — Project write-up: file names, format and the calls made unattended (2026-12-12)
This was a scheduled run (task "Re-run the missing project write-ups … batch B") with no one to ask, so these are defaults taken and recorded. The owner can change any of them.
- **Decision log created here.** The task asks for the judgment calls to go in "DECISIONS.md or docs/<project>/DECISIONS.md, next number". There was none, so this file starts at D-01. Earlier decisions were not copied in, because their source of record is the PRD artifact, which this run could not open.
- **Format reference not readable.** The countersign `docs/writeup-2026-12-06` branch (PR #16) and speed-to-lead PR #3 answered HTTP 403, because neither repository is attached to this run. The layout follows the batch-A write-ups (for example ledgerleave PR #13) and the batch-B ones from this run (quorum #12, housefile #17, use-case-studio #4, saas-foundation #34): `docs/BRIEF.md` ("CRM Hygiene in Brief", opening with the At-a-glance block) and `docs/WRITEUP.md` (technical). Rename them if countersign's layout differs.
- **Week three** is answered "not designed for, not verified". The repo records no usage data, the nightly runs only while n8n is up on a laptop, and Google OAuth lapses weekly.
- **No connector calls.** The portal's current state, Anthropic spend and the linked PRD, exec brief and LinkedIn artifacts are written as "not verified". This run called no HubSpot, Google or Anthropic API.
- **Gate:** the repo has no CI. The gate is a check that the diff is markdown-only, plus a re-run of the two offline checks (`detect/check.js`, `detect/check-apply.js`), which need no network.
- **Model-fit check skipped.** Shane's standing preference asks for a model pick before multi-step work. An unattended run cannot ask, so it ran on the session's configured model (Opus 5.5).
- Docs only: README, code, workflows, rules and fixtures are untouched. The PR stays a draft for Shane to review and merge.
