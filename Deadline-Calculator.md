# Deadline Calculator (Appeals / Time Limits)

Use this to estimate common appeal deadlines. **Always confirm with the date on your notice and the official program rules.**

## What it does
- Calculates deadlines from a notice/received date (local, deterministic, no network)
- Handles month-end roll-forward and PA business-day/holiday roll-forward where configured
- Shows notes (mailing presumption, proof-of-mailing, etc.)

## Example (command line)
```sh
python3 scripts/pa_appeal_deadlines.py \
  --profile medicaid_fair_hearing \
  --notice-date 2026-07-10 \
  --presumed-received
```

## Common profiles (examples)
- `medicaid_fair_hearing`
- `chip_fair_hearing`
- `marketplace_internal_appeal`
- `marketplace_external_review`

(List available profiles by reading `Health/resources/appeal_deadline_reference.json` or running the script help if supported.)

## Tips
- Use the date on the letter/envelope.
- If you’re not sure when you received it, keep the envelope and use the presumed-receipt option if appropriate.
- Save a screenshot/printout of the result in your case folder.

## References (APA-style hyperlinks)
- Pennsylvania Department of Human Services. (n.d.). *COMPASS / myCOMPASS PA and Medical Assistance information*. https://www.pa.gov/agencies/dhs/resources/compass
- Pennsylvania Insurance Department. (n.d.). *Consumer help / appeal a decision*. https://www.pa.gov/agencies/insurance/consumer-help (verify current appeal/external-review page).
- Centers for Medicare & Medicaid Services. (n.d.). *No Surprises Act*. https://www.cms.gov/nosurprises
- U.S. Government Publishing Office. (n.d.). *45 C.F.R. Part 149*. https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-B/part-149

*Last reviewed: 2026-12-26. Verify with your notice and official rules.*

---
**Navigation:** [Home](Home.md) · [For Peepaw & Meemaw](For-Peepaw-and-Meemaw.md) · [Quick Start](Quick-Start.md) · [Printable Report](Printable-Report.md) · [PA Action Steps (EN/ES)](PA-Health-Action-Steps-EN-ES.md)

**Safety note:** Educational use only. Not medical, legal, or billing advice. Do not paste private info (SSN/full DOB/account numbers) into public places. Verify dates/deadlines against your actual notice.

**Sources / APA-style references:** See links above (official PA/CMS/eCFR sources). Last reviewed: 2026-12-26.
