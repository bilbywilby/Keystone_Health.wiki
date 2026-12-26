# Quick Start

## Requirements
- Python 3 (stdlib only)
- Termux/POSIX shell (or any terminal)

## Easiest path (recommended)
```sh
sh scripts/start_here.sh Health/fixtures/claim_fixtures_nsa_oon.json
```
It runs the check and tells you where the printable packet is. Open `case_packet.html` and click **Print / Save as PDF**.

(You can also use `sh scripts/run_case_audit.sh ...` directly.)

## Check one audit JSON file
```sh
python3 Health/src/validate_audit_json.py --json Health/fixtures/claim_fixtures_nsa_oon.json
python3 Health/src/plain_english_summary.py Health/fixtures/claim_fixtures_nsa_oon.json
```

## Run all checks (developer/operator)
```sh
sh scripts/run_all_checks.sh
```

## Refresh integrity ledger after tracked gate changes
```sh
sh scripts/refresh_manifest.sh
```

---
**Navigation:** [Home](Home.md) · [For Peepaw & Meemaw](For-Peepaw-and-Meemaw.md) · [Quick Start](Quick-Start.md) · [Printable Report](Printable-Report.md) · [PA Action Steps (EN/ES)](PA-Health-Action-Steps-EN-ES.md)

**Safety note:** Educational use only. Not medical, legal, or billing advice. Do not paste private info (SSN/full DOB/account numbers) into public places. Verify dates/deadlines against your actual notice.

**Sources / APA-style references:** See page links and the repo’s cited authorities (e.g., PA DHS, CMS, Pennie/PHIEA, IRS, eCFR, PA Code). Last reviewed: 2026-12-26.
