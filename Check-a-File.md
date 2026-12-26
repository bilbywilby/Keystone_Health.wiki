# Check a File

## One command
```sh
sh scripts/check_my_file.sh YOUR_FILE.json
```

## What it does
1. Validates the JSON structure (for audit-output files).
2. Prints a plain-English summary.

## Supported file shapes
- **Audit-output JSON** (has `schema_version`, `claim_summary`, `findings`) — full structural validation + plain summary.
- **Raw claim fixture JSON** (simple claim record) — plain summary; structural validator may report "unsupported shape" (that is expected for raw format).

## Examples
```sh
sh scripts/check_my_file.sh Health/fixtures/claim_fixtures_timely_filing.json
sh scripts/check_my_file.sh Health/fixtures/claim_fixtures_nsa_oon.json
sh scripts/check_my_file.sh Health/fixtures/claim_fixtures.json
```

---
**Navigation:** [Home](Home.md) · [For Peepaw & Meemaw](For-Peepaw-and-Meemaw.md) · [Quick Start](Quick-Start.md) · [Printable Report](Printable-Report.md) · [PA Action Steps (EN/ES)](PA-Health-Action-Steps-EN-ES.md)

**Safety note:** Educational use only. Not medical, legal, or billing advice. Do not paste private info (SSN/full DOB/account numbers) into public places. Verify dates/deadlines against your actual notice.

**Sources / APA-style references:** See page links and the repo’s cited authorities (e.g., PA DHS, CMS, Pennie/PHIEA, IRS, eCFR, PA Code). Last reviewed: 2026-12-26.
