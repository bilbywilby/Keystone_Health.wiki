# Keystone Health Wiki

Keystone Health is a stdlib-only, fail-closed health-billing audit toolkit (no network in core tools).

## What it does
- Validates claim/fixture JSON and explains issues in plain language
- Runs audit checks (NSA/COB/denial/appeal/IDR workflows) with deterministic outputs
- Produces printable case packets (HTML/Markdown, print-to-PDF in browser)
- Includes PA public-health briefing snapshots and action steps (EN/ES)

## Quick start
```sh
sh scripts/run_all_checks.sh
sh scripts/run_case_audit.sh Health/fixtures/claim_fixtures_nsa_oon.json --out-dir /tmp/case_out
```

## Key docs
- `README.md` (repo)
- `START_HERE.md`
- `EXPLAINED_FOR_FAMILY.md`
- `briefings/pa-health-public/2026-12-26.md`
- `briefings/pa-health-public/ACTION_STEPS_EN_ES.md`

## Safety
- No PHI in fixtures.
- No network in core gates/tools.
- Review outputs before any external action.
