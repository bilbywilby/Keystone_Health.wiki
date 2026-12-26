# Keystone Health Wiki

Welcome. Keystone Health is a **simple, local, no-network** helper for understanding medical bills and insurance claim problems.

**You do not need to be technical.** If a bill or letter feels confusing, start here.

## If you are worried right now
1. **Find the letter/EOB and envelope.** Keep the dates.
2. **Do not pay in panic.** Check the facts first.
3. **Run the easy check** (or ask someone to help):
   ```sh
   sh scripts/peepaw_meemaw_check.sh
   sh scripts/run_case_audit.sh Health/fixtures/claim_fixtures_nsa_oon.json --out-dir /tmp/case_out
   ```
4. Open `/tmp/case_out/case_packet.html` and click **Print / Save as PDF**.
5. Use the phone notes/checklist before calling.

## Start here (easy)
- [For Peepaw & Meemaw (Plain English)](For-Peepaw-and-Meemaw.md)
- [Quick Start](Quick-Start.md)
- [Quick Reference](Quick-Reference.md)
- [Common Bill Words](Common-Bill-Words.md)
- [How To Read an EOB](How-To-Read-EOB.md)
- [Phone Script](Phone-Script.md)
- [Printable Report (PDF-ready)](Printable-Report.md)
- [Make a Case Folder](Make-a-Case-Folder.md)
- [Sample Case Walkthrough](Sample-Case-Walkthrough.md)
- [Real-World Scenarios](Real-World-Scenarios.md)
- [Troubleshooting](Troubleshooting.md)
- [FAQ](FAQ.md)

## Appeals / disputes
- [Denial Playbook](Denial-Playbook.md)
- [What To Gather for an Appeal](Appeal-Checklist.md)
- [Appeal and IDR Timelines](Appeal-and-IDR-Timelines.md)
- [Notice and Consent Checklist (OON/Surprise Billing)](Notice-and-Consent-Checklist.md)
- [Deadline Calculator](Deadline-Calculator.md)
- [Dispute Letter Template](Dispute-Letter-Template.md)
- [Check a Bill/Claim File](Check-a-File.md)

## PA coverage (EN/ES)
- [PA Health Action Steps (EN/ES)](PA-Health-Action-Steps-EN-ES.md)
- [PA Health Insurance Briefing (2026-12-26)](PA-Health-Insurance-Briefing.md)
- [Primary Sources (Verified Links)](Primary-Sources.md)
- [PA Contacts and Help (Official)](PA-Contacts-and-Help.md)
- [No Surprises / Medical Bill Rights (Real Help)](No-Surprises-Bill-Rights.md)

## More
- [How To Use The Easy App](How-To-Use-The-App.md)
- [Use On Phone (Termux)](Use-On-Phone-Termux.md)
- [Integrity and Safety](Integrity-and-Safety.md)
- [Limits and Verification Status](Limits-and-Verification-Status.md)
- [How to Update This Wiki](How-to-Update-This-Wiki.md)
- [Project Map](Project-Map.md)
- [CLI and Scripts](CLI-and-Scripts.md)

## Safety
- No PHI in fixtures.
- No network in core gates/tools.
- Not legal or medical advice — review outputs before any external action.

---
**Navigation:** [Home](Home.md) · [For Peepaw & Meemaw](For-Peepaw-and-Meemaw.md) · [Quick Start](Quick-Start.md) · [Printable Report](Printable-Report.md) · [PA Action Steps (EN/ES)](PA-Health-Action-Steps-EN-ES.md)

**Safety note:** Educational use only. Not medical, legal, or billing advice. Do not paste private info (SSN/full DOB/account numbers) into public places. Verify dates/deadlines against your actual notice.

**Sources / APA-style references:** See page links and the repo’s cited authorities (e.g., PA DHS, CMS, Pennie/PHIEA, IRS, eCFR, PA Code). Last reviewed: 2026-12-26.
