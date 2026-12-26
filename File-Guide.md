# File Guide

Quick map of what each important file/folder is for.

## Start here
- `START_HERE.md` — simplest entry point
- `docs/USE_CASES.md` — real-world copy/paste examples
- `scripts/peepaw_meemaw_check.sh` — one-command safe check
- `app/index.html` — offline app (no internet)

## Common scripts
| Script | Purpose |
|---|---|
| `scripts/check_my_file.sh` | Validate + plain-English summary for one JSON file |
| `scripts/make_report.sh` | Make printable Markdown report |
| `scripts/make_case_folder.sh` | Create a case folder (input/notes/summary) |
| `scripts/validate_all_fixtures.sh` | Validate all fixtures (`OK` / `OK(raw)`) |
| `scripts/run_all_checks.sh` | Full maintainer gate before push |
| `scripts/verify_manifest_gate.sh` | Fixture manifest gate (read-only) |

## Core code
- `Health/src/` — audit engine / validators / report tools (stdlib-only)
- `Health/fixtures/` — sample fixtures + `fixtures_manifest.json`
- `Health/resources/` — denial playbooks, templates, references
- `Health/tests/` — unittest suites

## Advanced pack verifiers
- `scripts/verify_pack_diff.py` — generic JSON pack diff (`MANIFEST.sha256` per pack)
- `scripts/verify_mpfs_gpci_ncci_pack_diff.py` — MPFS/GPCI/NCCI PTP pack diff (`pack.manifest.json`)

See also: [Real-World Use Cases](Real-World-Use-Cases.md) and [Project Map](Project-Map.md).

---
**Navigation:** [Home](Home.md) · [For Peepaw & Meemaw](For-Peepaw-and-Meemaw.md) · [Quick Start](Quick-Start.md) · [Printable Report](Printable-Report.md) · [PA Action Steps (EN/ES)](PA-Health-Action-Steps-EN-ES.md)

**Safety note:** Educational use only. Not medical, legal, or billing advice. Do not paste private info (SSN/full DOB/account numbers) into public places. Verify dates/deadlines against your actual notice.

**Sources / APA-style references:** See page links and the repo’s cited authorities (e.g., PA DHS, CMS, Pennie/PHIEA, IRS, eCFR, PA Code). Last reviewed: 2026-12-26.
