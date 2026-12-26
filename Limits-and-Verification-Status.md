# Limits and Verification Status

This page explains what Keystone Health does **and does not** prove.

## Verified (in this repo)
- Core tools/gates are **stdlib-only** and designed for **local/no-network** use.
- `sh scripts/run_all_checks.sh` passes in CI/local gate flow (tests, manifest/gate checks, PA briefing checks, wiki validation, etc.).
- PA briefing pipeline includes schema/semantic validation, parity/lifecycle checks, and source-digest manifest verification.
- Case packet export is local/print-ready (HTML/Markdown; “Print / Save as PDF” in browser).

## Not fully verified yet (important)
- **PA `url_digests`:** 8 are `authoritative_offline_capture` (saved HTML/PDF captures of official PA DHS/CMS/Medicare sources, 2026-12-26) and 2 remain `proof_of_flow` (Pennie pages; JS-rendered shells made offline capture low-value). Replace/augment as needed.
- **PA closure calendar is reference-only/minimal** (not an official PA/DHS/CMS/PID closure calendar).
- Deadlines/calculations are helpers — **your notice and official rules control**.
- Outputs are educational/organizational; **not medical, legal, or billing advice**.

## Safety rules
- No PHI in fixtures.
- Do not paste SSN/full DOB/account numbers into public places.
- Verify before any external action (appeal/IDR/payment).

## References (APA-style hyperlinks)
- Pennsylvania Department of Human Services. (n.d.). *COMPASS*. https://www.compass.dhs.pa.gov/
- Centers for Medicare & Medicaid Services. (n.d.). *No Surprises Act*. https://www.cms.gov/nosurprises
- U.S. Government Publishing Office. (n.d.). *45 C.F.R. Part 149*. https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-B/part-149

*Last reviewed: 2026-12-26.*

---
**Navigation:** [Home](Home.md) · [For Peepaw & Meemaw](For-Peepaw-and-Meemaw.md) · [Quick Start](Quick-Start.md) · [Printable Report](Printable-Report.md) · [PA Action Steps (EN/ES)](PA-Health-Action-Steps-EN-ES.md)

**Safety note:** Educational use only. Not medical, legal, or billing advice. Do not paste private info (SSN/full DOB/account numbers) into public places. Verify dates/deadlines against your actual notice.

**Sources / APA-style references:** See links above (official PA/CMS/eCFR sources). Last reviewed: 2026-12-26.
