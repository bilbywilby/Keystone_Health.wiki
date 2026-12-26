# How To Read an EOB (Plain English)

An EOB is **not a bill**. It explains what insurance did.

## Look for these boxes
- **Service/date**: what care and when.
- **Billed**: what provider charged.
- **Allowed**: amount plan uses for pricing.
- **Paid**: what plan paid.
- **Patient responsibility / You owe**: what you may owe (copay, deductible, coinsurance).
- **Remark/denial code**: reason code (example CO-29, CO-197).

## Quick checks
- Do names/dates match your bill?
- Is "you owe" more than you expected?
- Is there a denial code? Write it down.
- Is it marked out-of-network?
- Was it paid $0? Ask for the reason.

## Next step
Put the numbers into a safe copy/template and run:
```sh
sh scripts/check_my_file.sh YOUR_FILE.json
```
