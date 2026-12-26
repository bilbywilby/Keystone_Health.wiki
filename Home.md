# Keystone Health Wiki

Welcome. Keystone Health is a **simple, local, no-network** helper for understanding medical bills and insurance claim problems.

**You do not need to be technical.** If a bill or letter feels confusing, start here.

## If you are worried right now
1. **Find the letter/EOB and envelope.** Keep the dates.
2. **Do not pay in panic.** Check the facts first.
3. **Run the easy check** (or ask someone to help):
   ```sh
   sh scripts/peepaw_meemaw_check.sh
   sh scripts/run_case_audit.sh Health/fixtures/claim_fixtures_nsa_oon.json --out-dir /tmp/case_out
   ```
4. Open `/tmp/case_out/case_packet.html` and click **Print / Save as PDF**.
5. Use the phone notes/checklist before calling.

## What it does
- Validates claim/fixture JSON and explains issues in plain language
- Runs audit checks (NSA/COB/denial/appeal/IDR workflows) with deterministic outputs
- Produces printable case packets (HTML/Markdown, print-to-PDF in browser)
- Includes PA public-health briefing snapshots and action steps (EN/ES)

## Key docs (in the repo)
- `README.md` — overview
- `START_HERE.md` — first steps
- `EXPLAINED_FOR_FAMILY.md` — plain English
- `briefings/pa-health-public/2026-12-26.md` — PA briefing
- `briefings/pa-health-public/ACTION_STEPS_EN_ES.md` — EN/ES next steps

## Safety
- No PHI in fixtures.
- No network in core gates/tools.
- Not legal or medical advice — review outputs before any external action.


## Pages (easy)
- [For Peepaw & Meemaw (Plain English)](For-Peepaw-and-Meemaw.md)
- [Quick Start](Quick-Start.md)
- [Quick Reference](Quick-Reference.md)
- [Common Bill Words](Common-Bill-Words.md)
- [How To Read an EOB](How-To-Read-EOB.md)
- [Phone Script](Phone-Script.md)
- [Printable Report (PDF-ready)](Printable-Report.md)
- [Make a Case Folder](Make-a-Case-Folder.md)
- [Denial Playbook](Denial-Playbook.md)
- [What To Gather for an Appeal](Appeal-Checklist.md)
- [Dispute Letter Template](Dispute-Letter-Template.md)
- [Check a Bill/Claim File](Check-a-File.md)
- [PA Health Action Steps (EN/ES)](PA-Health-Action-Steps-EN-ES.md)
- [Troubleshooting](Troubleshooting.md)
