# Fixtures and Resources

## Fixtures (`Health/fixtures/`)
Example claim files used for tests and practice. Includes raw claim fixtures and audit-output fixtures.

Verify:
```sh
python3 Health/src/fixtures_manifest_tool.py verify --json
sh scripts/validate_all_fixtures.sh
```

## Resources (`Health/resources/`)
Reference data (not legal advice):
- PA/federal references (`pa_reference_data.json`)
- CPT/modifier, POS, CARC/RARC, NCCI PTP examples
- Denial scenarios/rules (`payer_denial_scenarios.json`, `health_audit_rules.json`)
- Appeal/checklist/case intake (`appeal_checklist_reference.json`, `case_intake_template.json`, `dispute_letter_template.md`)
- Appeal timeline reference (`appeal_timeline_reference.json`)
- Call log template (`insurance_call_log_template.json`)
- Financial assistance / 501(r) checklist (`financial_assistance_501r_checklist.md`)
- Denial playbook (`denial_playbook.md`)
- Plain-English common words and sample walkthrough
- Golden regression matrix (`golden_claim_matrix.json`)
- Project profile/status (`project_profile.json`)

All JSON resources are checked by `Health/tests/test_resources_integrity.py`.

---
**Navigation:** [Home](Home.md) · [For Peepaw & Meemaw](For-Peepaw-and-Meemaw.md) · [Quick Start](Quick-Start.md) · [Printable Report](Printable-Report.md) · [PA Action Steps (EN/ES)](PA-Health-Action-Steps-EN-ES.md)

**Safety note:** Educational use only. Not medical, legal, or billing advice. Do not paste private info (SSN/full DOB/account numbers) into public places. Verify dates/deadlines against your actual notice.

**Sources / APA-style references:** See page links and the repo’s cited authorities (e.g., PA DHS, CMS, Pennie/PHIEA, IRS, eCFR, PA Code). Last reviewed: 2026-12-26.
