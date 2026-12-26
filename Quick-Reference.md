# Quick Reference

## Easy commands
```sh
sh scripts/peepaw_meemaw_check.sh
sh scripts/check_my_file.sh YOUR_FILE.json
sh scripts/make_report.sh YOUR_FILE.json
sh scripts/open_app.sh
```

## Maintainer
```sh
PYTHONDONTWRITEBYTECODE=1 sh scripts/run_all_checks.sh
sh scripts/validate_all_fixtures.sh
python3 Health/src/fixtures_manifest_tool.py verify --json
```

## Exit codes
| Code | Meaning |
|---|---|
| 0 | OK / pass |
| 1 | Gate/validation failed |
| 2 | Integrity/input/usage error (fail closed) |

## Safety
- No PHI. No medical/legal/coverage advice.
- Money values are integer cents (`*_cents`).

---
**Navigation:** [Home](Home.md) · [For Peepaw & Meemaw](For-Peepaw-and-Meemaw.md) · [Quick Start](Quick-Start.md) · [Printable Report](Printable-Report.md) · [PA Action Steps (EN/ES)](PA-Health-Action-Steps-EN-ES.md)

**Safety note:** Educational use only. Not medical, legal, or billing advice. Do not paste private info (SSN/full DOB/account numbers) into public places. Verify dates/deadlines against your actual notice.

**Sources / APA-style references:** See page links and the repo’s cited authorities (e.g., PA DHS, CMS, Pennie/PHIEA, IRS, eCFR, PA Code). Last reviewed: 2026-12-26.
