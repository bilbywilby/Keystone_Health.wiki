# For Peepaw & Meemaw (Plain English)

This page is for when a medical bill or insurance letter feels confusing or scary. You are not alone.

## What this is
A helper for medical bills and insurance claim problems. It helps you organize facts and spot common issues.  
**It is not legal or medical advice.**

## The simple plan
1. **Don’t panic.** You do not have to pay today just because a letter sounds urgent.
2. **Gather papers.** Bill, EOB, denial letter, envelope, and notes.
3. **Find dates.** Write down the notice date and any deadline.
4. **Check it.** Use the easy commands below or ask someone to run them.
5. **Ask questions.** Use the [Phone Script](Phone-Script.md).

## Easy buttons (commands)
Open terminal in the project folder.

### 1) Make sure everything is working
```sh
sh scripts/peepaw_meemaw_check.sh
```
You want to see: `ALL CHECKS PASSED`.

### 2) Check one file
```sh
sh scripts/check_my_file.sh YOUR_FILE.json
```
It will tell you if the file is OK and explain it in plain words.

### 3) Make a printable packet (PDF-ready)
```sh
sh scripts/run_case_audit.sh Health/fixtures/claim_fixtures_nsa_oon.json --out-dir /tmp/case_out
```
Then open `/tmp/case_out/case_packet.html` and click **Print / Save as PDF**.

## If a bill looks wrong
1. Save the bill and EOB.
2. Write down claim number, dates, and who you talked to.
3. Ask for the denial reason in writing.
4. Use the checklist: `Health/resources/appeal_checklist_reference.json`.
5. Do not send private info (SSN/full DOB) to public places.

## Safety
- Use copies.
- Keep private info private.
- When in doubt, ask a trusted family member or professional.

---
**Navigation:** [Home](Home.md) · [For Peepaw & Meemaw](For-Peepaw-and-Meemaw.md) · [Quick Start](Quick-Start.md) · [Printable Report](Printable-Report.md) · [PA Action Steps (EN/ES)](PA-Health-Action-Steps-EN-ES.md)

**Safety note:** Educational use only. Not medical, legal, or billing advice. Do not paste private info (SSN/full DOB/account numbers) into public places. Verify dates/deadlines against your actual notice.

**Sources / APA-style references:** See page links and the repo’s cited authorities (e.g., PA DHS, CMS, Pennie/PHIEA, IRS, eCFR, PA Code). Last reviewed: 2026-12-26.
