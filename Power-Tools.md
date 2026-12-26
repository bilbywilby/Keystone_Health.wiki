# Power Tools (Wildcard)

These tools build on the core Keystone Health engine to make real-world cases easier.

## One-command case run
- `scripts/start_here.sh <claim.json> [--unknowns ledger.jsonl]`  
  Runs the full case audit and prints the printable `case_packet.html` path.

## Bundle safety
- `scripts/validate_case_bundle.py --bundle-dir <bundle_dir>`  
  Verifies bundle manifest hashes/bytes (detects tampering/missing files).
- `run_case_audit.sh` now verifies the bundle automatically.

## Turn unknowns into questions
- `scripts/unknowns_to_questions.py --unknowns <ledger.jsonl> --format md|json`  
  Converts unknowns ledger into plain-English questions to answer.

## Case folder index
- `scripts/make_case_index.py --case-dir <folder>`  
  Creates `INDEX.md` listing files and next-step checklist.

## Next steps from receipt
- `scripts/case_next_steps.py --receipt <receipt.json>`  
  Reads receipt status and prints clear next actions.

## Deadline quick calculator
- `scripts/deadline_quick.sh --profile medicaid_fair_hearing --notice-date 2026-07-10 --presumed-received`  
  Friendly wrapper for PA appeal deadline calculator.

## Existing core tools (still use these)
- `scripts/run_case_audit.sh` — full audit + packet + bundle
- `scripts/export_case_packet.py` — printable HTML/MD packet
- `scripts/pa_appeal_deadlines.py` — full deadline engine
- `scripts/verify_pa_source_digests.py` — source digest verification

---
**Navigation:** [Home](Home.md) · [For Peepaw & Meemaw](For-Peepaw-and-Meemaw.md) · [Quick Start](Quick-Start.md) · [Printable Report](Printable-Report.md) · [PA Action Steps (EN/ES)](PA-Health-Action-Steps-EN-ES.md)

**Safety note:** Educational use only. Not medical, legal, or billing advice. Do not paste private info (SSN/full DOB/account numbers) into public places. Verify dates/deadlines against your actual notice.

**Sources / APA-style references:** See linked official PA/CMS/eCFR sources on briefing pages. Last reviewed: 2026-12-26.
