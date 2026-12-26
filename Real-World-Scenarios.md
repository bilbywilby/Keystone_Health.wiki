# Real-World Scenarios

These are safe example files you can practice with.

| Scenario | File | What it shows |
|---|---|---|
| Timely filing / late claim (CO-29) | `Health/fixtures/claim_fixtures_timely_filing.json` | Claim sent late; check deadline/proof/tolling. |
| Duplicate denial (CO-18) | `Health/fixtures/claim_fixtures_duplicate_denial.json` | Same claim sent again; check original claim/remit. |
| Missing authorization (CO-197) | `Health/fixtures/claim_fixtures_auth_denial.json` | Missing prior auth; check retro-auth/urgency/docs. |
| NSA OON emergency balance bill | `Health/fixtures/claim_fixtures_nsa_oon.json` | Possible No Surprises Act balance-billing issue. |
| 501(r) ECA/FAP timing | `Health/fixtures/claim_fixtures_501r_eca.json` | Collection action before financial assistance process completed. |
| PA Act 252 / IDR escalation | `Health/fixtures/claim_fixtures_pa_act252_idr.json` | Unresolved OON dispute; prepare IDR packet. |
| PA SB1071 coinsurance mismatch | `Health/fixtures/claim_fixtures_sb1071_coinsurance.json` | Coinsurance math may be higher than expected. |
| FDCPA scenario | `Health/fixtures/claim_fixtures_fdpa_scenario.json` | Time-barred collection behavior risk. |
| Zero-payment documented | `Health/fixtures/claim_fixtures_zero_payment_doc.json` | $0 paid but denial reason must be clear. |
| COB/multiline scenarios | `Health/fixtures/claim_fixtures_multiline*.json` / `claim_fixtures_advanced_cob.json` | Coordination of benefits and line-level reconciliation. |
| Non-covered denial (CO-96) | `Health/fixtures/claim_fixtures_noncovered_denial.json` | Service denied as non-covered; verify plan exclusion/coding/appeal route. |
| Missing info denial (CO-16) | `Health/fixtures/claim_fixtures_missing_info_denial.json` | Claim missing info/modifier/documentation; correct and resubmit/appeal. |
| Medicare COB secondary (reconciled) | `Health/fixtures/claim_fixtures_medicare_cob_secondary.json` | Medicare primary + secondary coordination reconciles to patient responsibility. |
| Clean pass (no issues) | `Health/fixtures/claim_fixtures_clean_pass.json` | Example where amounts reconcile and no findings are listed. |

## Try one
```sh
python3 Health/src/plain_english_summary.py Health/fixtures/claim_fixtures_auth_denial.json
```

## Supporting resources
- `Health/resources/denial_playbook.md` — what to check/do next for common denials.
- `Health/resources/appeal_timeline_reference.json` — general filing/appeal timeline reference (verify plan-specific deadlines).
- `Health/resources/insurance_call_log_template.json` — track calls/reference numbers.
- `Health/resources/financial_assistance_501r_checklist.md` — charity care / 501(r) checklist.

## Validate all fixtures
```sh
sh scripts/validate_all_fixtures.sh
```

---
**Navigation:** [Home](Home.md) · [For Peepaw & Meemaw](For-Peepaw-and-Meemaw.md) · [Quick Start](Quick-Start.md) · [Printable Report](Printable-Report.md) · [PA Action Steps (EN/ES)](PA-Health-Action-Steps-EN-ES.md)

**Safety note:** Educational use only. Not medical, legal, or billing advice. Do not paste private info (SSN/full DOB/account numbers) into public places. Verify dates/deadlines against your actual notice.

**Sources / APA-style references:** See page links and the repo’s cited authorities (e.g., PA DHS, CMS, Pennie/PHIEA, IRS, eCFR, PA Code). Last reviewed: 2026-12-26.
