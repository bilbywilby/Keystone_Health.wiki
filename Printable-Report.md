# Printable Report

## Best option: one-command case packet (PDF-ready)
```sh
sh scripts/run_case_audit.sh Health/fixtures/claim_fixtures_nsa_oon.json --out-dir /tmp/case_out
```
Then open `/tmp/case_out/case_packet.html` and click **Print / Save as PDF**.

## Make a report (command line)
```sh
sh scripts/make_report.sh Health/fixtures/claim_fixtures_nsa_oon.json my-report.md
```

## Make a report (app)
1. Open `app/index.html`.
2. Load a claim JSON file.
3. Click **Download report (.md)** or **Print this summary**.

## What's in the report
- Claim/date
- Billed/allowed/paid/patient responsibility/amount in question
- Problems found (plain English + what to do next)
- Checklist of what to gather
- Safety note

Keep private info out of shared reports.

---
**Navigation:** [Home](Home.md) · [For Peepaw & Meemaw](For-Peepaw-and-Meemaw.md) · [Quick Start](Quick-Start.md) · [Printable Report](Printable-Report.md) · [PA Action Steps (EN/ES)](PA-Health-Action-Steps-EN-ES.md)

**Safety note:** Educational use only. Not medical, legal, or billing advice. Do not paste private info (SSN/full DOB/account numbers) into public places. Verify dates/deadlines against your actual notice.

**Sources / APA-style references:** See page links and the repo’s cited authorities (e.g., PA DHS, CMS, Pennie/PHIEA, IRS, eCFR, PA Code). Last reviewed: 2026-12-26.
