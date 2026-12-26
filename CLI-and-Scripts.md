# CLI and Scripts

## Easy / family
- `sh scripts/peepaw_meemaw_check.sh` — friendly health check (manifest + schema + app + wiki + guard).
- `sh scripts/check_my_file.sh YOUR_FILE.json` — validate + plain-English summary.
- `sh scripts/make_report.sh INPUT.json OUTPUT.md` — printable plain-English Markdown report.
- `sh scripts/make_case_folder.sh my-case ./cases` — safe de-identified case folder.
- `sh scripts/open_app.sh` — start local browser app (http://localhost:8080).

## Core (Python)
- `python3 Health/src/fixtures_manifest_tool.py verify --json` — verify fixture manifest/hashes.
- `python3 scripts/verify_pack_diff.py --old OLD --new NEW --file rates.json --key code --numeric rvu` — deterministic generic pack diff (manifest-gated, Decimal-only).
- `python3 scripts/verify_mpfs_gpci_ncci_pack_diff.py --old OLD --new NEW --out report.json` — MPFS/GPCI/NCCI PTP pack diff verifier (pack.manifest.json + jsonl tables).
- `python3 Health/src/validate_audit_json.py --json <audit_json>` — structural audit JSON validation.
- `python3 Health/src/plain_english_summary.py <audit_json>` — plain-English summary.
- `python3 Health/src/make_plain_report.py INPUT.json -o report.md` — Markdown report.
- `python3 -m src.cli_driver appeal-packet ...` — appeal/IDR packet workflow (see `Health/docs/cli_driver.md`).

## Maintenance / integrity
- `sh scripts/verify_manifest_gate.sh` — read-only manifest gate (used by CI).
- `sh scripts/check_action_pins.sh` — verify GitHub Actions are SHA-pinned.
- `sh scripts/verify_manifest_and_leaks.sh` — run manifest/leak guard tests.
- `sh scripts/run_manifest_negative_tests.sh` — fail-closed negative CLI tests for manifest tool.
- `sh scripts/verify_wiki.sh` — validate docs/wiki structure/links.
- `sh scripts/run_all_checks.sh` — manifest gate + full tests + guard + wiki validation.
- `sh scripts/refresh_manifest.sh` — refresh tracked MANIFEST.sha256 after intentional artifact changes.
- `sh scripts/validate_all_fixtures.sh` — validate all audit-output fixtures against schema.

## Wiki sync (maintainers)
- `sh scripts/sync_wiki.sh --validate-only --repo "$PWD"` — validate wiki content only.
- `sh scripts/verify_sync_script.sh` — syntax/smoke checks for wiki sync script.
- `sh scripts/test_branch_detection.sh scripts/sync_wiki.sh` — branch-detection tests.

---
**Navigation:** [Home](Home.md) · [For Peepaw & Meemaw](For-Peepaw-and-Meemaw.md) · [Quick Start](Quick-Start.md) · [Printable Report](Printable-Report.md) · [PA Action Steps (EN/ES)](PA-Health-Action-Steps-EN-ES.md)

**Safety note:** Educational use only. Not medical, legal, or billing advice. Do not paste private info (SSN/full DOB/account numbers) into public places. Verify dates/deadlines against your actual notice.

**Sources / APA-style references:** See page links and the repo’s cited authorities (e.g., PA DHS, CMS, Pennie/PHIEA, IRS, eCFR, PA Code). Last reviewed: 2026-12-26.
