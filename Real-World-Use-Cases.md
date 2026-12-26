# Real-World Use Cases

Step-by-step examples you can copy/paste. Use **de-identified/sample data** only.

## 1) Denied for missing information (CO-16 style)
```sh
sh scripts/peepaw_meemaw_check.sh
python3 Health/src/plain_english_summary.py --file Health/fixtures/claim_fixtures_missing_info_denial.json
sh scripts/make_report.sh Health/fixtures/claim_fixtures_missing_info_denial.json
```
**Use when:** EOB/letter says “missing information”, “incomplete claim”, or asks for records.

## 2) Prior authorization denied
```sh
python3 Health/src/plain_english_summary.py --file Health/fixtures/claim_fixtures_prior_auth_denial.json
sh scripts/make_report.sh Health/fixtures/claim_fixtures_prior_auth_denial.json
```
**Check:** auth number, dates, service/CPT match, who was responsible to obtain auth.

## 3) Medicare + secondary (COB)
```sh
python3 Health/src/plain_english_summary.py --file Health/fixtures/claim_fixtures_medicare_cob_secondary.json
```
**Use when:** two payers are involved; compare primary/secondary EOB amounts.

## 4) Emergency / possible No Surprises Act issue
```sh
python3 Health/src/plain_english_summary.py --file Health/fixtures/claim_fixtures_nsa_emergency.json
```
**Check:** emergency status, OON provider/facility, patient responsibility, NSA protections (confirm with plan/official sources).

## 5) Make a case folder
```sh
sh scripts/make_case_folder.sh "my-claim-2026" Health/fixtures/claim_fixtures_sample.json
```
Creates `cases/my-claim-2026/` with input/notes/summary.

## 6) Offline app (no internet)
```sh
sh scripts/open_app.sh
```
Then: Load Sample / Open JSON → Make Plain-English Summary → Download .md report.

## 7) Maintainer full gate
```sh
PYTHONDONTWRITEBYTECODE=1 sh scripts/run_all_checks.sh
```

## 8) MPFS/GPCI/NCCI pack diff (advanced)
```sh
python3 scripts/verify_mpfs_gpci_ncci_pack_diff.py \
  --old Health/fixtures/packs_mpfs/prev \
  --new Health/fixtures/packs_mpfs/current \
  --out /tmp/pack_diff_report.json
```
Exit codes: `0` pass, `1` violations (report written), `2` integrity/input error.

## Safety
- No PHI. No medical/legal/coverage advice.
- Money in JSON is integer cents (`*_cents`).
- Treat exit `2` / FAIL as “fix input/integrity”.

---
**Navigation:** [Home](Home.md) · [For Peepaw & Meemaw](For-Peepaw-and-Meemaw.md) · [Quick Start](Quick-Start.md) · [Printable Report](Printable-Report.md) · [PA Action Steps (EN/ES)](PA-Health-Action-Steps-EN-ES.md)

**Safety note:** Educational use only. Not medical, legal, or billing advice. Do not paste private info (SSN/full DOB/account numbers) into public places. Verify dates/deadlines against your actual notice.

**Sources / APA-style references:** See page links and the repo’s cited authorities (e.g., PA DHS, CMS, Pennie/PHIEA, IRS, eCFR, PA Code). Last reviewed: 2026-12-26.
