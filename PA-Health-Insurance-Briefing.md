# Pennsylvania Public Health Insurance Briefing
**Snapshot Date:** December 26, 2026  
**Target Path:** `briefings/pa-health-public/2026-12-26.md` (rolling copy: `latest.md`)  
**Repository Target:** `bilbywilby` (GitHub)  
**Scope:** Medicaid / Medical Assistance (MA), CHIP, Medicare, and Pennie (ACA Marketplace) — eligibility, enrollment windows, managed care, 2027 policy shifts, rate/contract surfaces, and appeals/billing protections.

---

## 1. Program Architecture & Eligibility Matrix

Pennsylvania’s public and publicly subsidized health coverage operates across four distinct tracks governed by different federal/state statutes, enrollment clocks, and delivery networks:

| Program | Administering Body | Enrollment Window | Core Eligibility & Income Basis | Delivery & Network Model |
| :--- | :--- | :--- | :--- | :--- |
| **Medicaid / Medical Assistance (MA)** | PA Dept. of Human Services (DHS) via COMPASS / myCOMPASS PA | **Year-round** | Income-based (including **138% FPL** adult expansion), categorical, pregnancy, disability, and long-term services (LTSS) pathways | Mandatory managed care: **Physical HealthChoices**, **Behavioral HealthChoices**, and **Community HealthChoices** |
| **CHIP** | PA DHS / state-regulated insurers | **Year-round** | Uninsured PA residents under age 19 above MA income thresholds; free or sliding-scale premiums tied to Federal Poverty Income Guidelines (FPIG) | State-regulated insurer and MCO networks with pediatric medical, dental, vision, and Rx benefits |
| **Medicare** | CMS (Federal) / SSA | **IEP** (around age 65), **GEP** (Jan 1–Mar 31), **AEP** (Oct 15–Dec 7 for MA/Part D), **SEPs** | Age 65+, qualifying disability, ESRD, or ALS; qualifying citizenship/immigration status | Original Medicare (Parts A/B), Medicare Advantage (Part C), Medigap supplements, Part D prescription drug plans |
| **Pennie** | PA Health Insurance Exchange Authority (PHIEA) | **Open Enrollment:** Nov 1, 2026–Jan 15, 2027 (Jan 1 start cutoff passed Dec 15 / extended Dec 22, 2026); **SEPs** apply outside OEP | PA residents with qualifying citizenship/immigration status; APTC/CSR tied to household income and federal reconciliation rules | Individual ACA marketplace (Bronze, Silver, Gold, Platinum, Catastrophic) |

### Intake & Contact Anchors
* **PA DHS (MA & CHIP):** COMPASS (`compass.state.pa.us`), myCOMPASS PA mobile app, Consumer Service Center (`1-866-550-4355`). Official DHS renewal packets arrive in **pink envelopes**; DHS outreach uses text (`69217`) and automated calls (`1-877-839-4782`).
* **Pennie (ACA Marketplace):** `pennie.com`, Customer Service (`1-844-844-8040`).
* **Medicare:** `medicare.gov`, `1-800-MEDICARE` (`1-800-633-4227`).

---

## 2. Managed Care & Delivery Architecture

### Medicaid / Medical Assistance Managed Care (HealthChoices)
* **Physical HealthChoices:** Delivers primary, specialty, hospital, and pharmacy services through county-zoned MCOs. Enrollees select an MCO or are auto-assigned if no selection is made.
* **Behavioral HealthChoices:** Carves out mental health and substance use disorder services to county-managed Behavioral Health MCOs (BH-MCOs), requiring distinct prior-authorization and appeal tracking from physical health claims.
* **Community HealthChoices (CHC):** Serves dual-eligible (Medicare + Medicaid) individuals and adults requiring nursing-facility-level care/LTSS.

### CHIP, Medicare Advantage, and Pennie Networks
* **CHIP:** Uses state-regulated commercial carrier networks without requiring an annual open-enrollment window; children falling below CHIP income floors are automatically routed to MA.
* **Medicare Advantage (Part C):** Replaces Original Medicare FFS with regional HMO/PPO/D-SNP plans, shifting prior authorization and Level 1 appeals to the plan before automatic Independent Review Entity (IRE) escalation.
* **Pennie:** Uses ACA-compliant individual market networks (HMO, PPO, EPO) structured around **Summary of Benefits and Coverage (SBC)** documents and actuarial metal tiers.

---

## 3. 2027 Policy Shifts & Operational Cutovers

### Medicaid / Medical Assistance (P.L. 119-21 / H.R. 1 & PA DHS)
* **Work & Community Engagement Requirements:** Begins **January 1, 2027** for non-exempt Medicaid expansion adults (ages 19–64), targeting **80 hours/month** of qualifying work, training, or community engagement (or documented exemption, such as caregivers of children under 14, disability, pregnancy/postpartum, medical frailty/SUD).
  * **Hold-Harmless Phase:** PA DHS opted into a six-month hold-harmless window from **January 1, 2027 through June 30, 2027**; full adverse enforcement/denials begin **July 1, 2027**.
* **Six-Month Redetermination Cycles:** Expansion adults shift from annual renewals to **six-month** renewal cycles following their first 2027 renewal (or six months after post-January 1, 2027 approval).
* **Retroactive Coverage Compression:** Effective **January 1, 2027**, retroactive Medicaid windows tighten from up to 3 months to:
  * **1 month** for expansion adults (ages 19–64).
  * **2 months** for other Medicaid recipients.
* **Non-Citizen Federally Funded MA Limits:** Updated eligibility restrictions took effect **October 1, 2026** per PA DHS Operations Memorandum `#26-09-01` and Medical Assistance Bulletin `99-26-08`.

### CHIP
* **Layered Effective Dates:** Keep **2026 FPIG / income eligibility charts** (effective March 1, 2026) separated from **January 1, 2027** participating insurer CHIP rate updates in any rule engine or audit table.

### Medicare (CY 2027 Rules)
* **Part D Redesign Codification:** IRA of 2022 changes (eliminated coverage gap, lowered annual out-of-pocket cap, removed catastrophic cost-sharing, Manufacturer Discount Program) transition into codified CY 2027 rules.
* **Operational & Rulemaking Shifts:** Under `CMS-4208-F3` / `CMS-4212-F` and *Your Medicare in 2027*, electronic prior-authorization standards begin **January 1, 2027**, alongside updated Medicare.gov identity-proofing options (`ID.me`, `CLEARme.com`, `Login.gov`).
* **2027 Amount-in-Controversy (AIC) Thresholds:**
  * **Level 3 (OMHA / ALJ Hearing):** **$200** (unchanged from 2026).
  * **Level 5 (Federal District Court):** **$2,000** for requests filed on/after **January 1, 2027** (up from $1,960 in 2026).

### Pennie (ACA Marketplace)
* **Non-Citizen APTC/CSR Narrowing:** Effective **January 1, 2027**, Advance Premium Tax Credit (APTC) and Cost-Sharing Reduction (CSR) eligibility for lawfully present non-citizens narrows to **Lawful Permanent Residents (green card holders)**, **Cuban/Haitian entrants**, and **COFA migrants**. Other lawfully present residents remain eligible to purchase full-price coverage.
* **APTC Excess-Repayment Cap Repeal:** Starting with **tax year 2026 reconciliation** under `P.L. 119-21`, the statutory cap on excess APTC repayment is repealed—creating unshielded tax-reconciliation exposure for mid-year income underestimates.
* **Enhanced Subsidy Expiration & Renewal Affirmation:** Expiration of enhanced ACA premium tax credits increases net premiums across multiple income bands. Passive auto-renewal is phasing out, with pre-enrollment affirmation phasing in starting **August 1, 2027** (for 2028 coverage). The monthly `≤150% FPL` subsidized SEP is no longer available under updated rules.

---

## 4. Rate, Contract, & Compliance Surface Context

| Surface | Commercial / Pennie | Medicaid / CHIP | Medicare |
| :--- | :--- | :--- | :--- |
| **Benefit Contract** | Summary of Benefits and Coverage (SBC), Evidence of Coverage (EOC) | MCO Member Handbook, PA DHS state plan & bulletins | Evidence of Coverage (EOC), ANOC, Medicare & You |
| **Rate / Pricing Oversight** | PA Insurance Department (PID) annual individual/small-group rate filings (rating areas RA1–RA9) | DHS capitation payments to MCOs; CHIP insurer rate tables | CMS annual MA/Part D capitation & bid rules |
| **Billing & Transparency Authorities** | No Surprises Act (`45 CFR Part 149`), PA `40 P.S. § 991`, `PA Act 252` disclosures, `PA SB 1071` | Federal/state balance-billing prohibitions for MA beneficiaries | Medicare limiting charge & assignment rules |

---

## 5. Appeals, Fair Hearings, & External Review Deadlines

> **Critical Clock Trap:** Pennsylvania DHS/CAO appeals run from the **date of the written notice (`NOTICE_DATE`)**, whereas Original Medicare appeals run from the **date of receipt (`RECEIPT_DATE_PRESUMED_5D`)**, presumed 5 days after the notice date unless rebutted with evidence.

| Stage | Medicaid / MA | CHIP | Medicare (Original & MA) | Pennie (ACA Marketplace) |
| :--- | :--- | :--- | :--- | :--- |
| **Eligibility / Enrollment Appeal** | **30 days** from notice date (`55 Pa. Code § 275.3(b)`); **60 days** if no notice/inaction; **6 months** if appeal rights omitted or agency error | **30 days** from notice date (`55 Pa. Code § 275.3(b)`) | N/A (handled via SSA/CMS enrollment rules) | **90 days** from final determination (`45 CFR §§ 155.500–155.555`) |
| **Aid Paid Pending (Continuation)** | File **before action effective date** (typically within 10–15 day advance-notice window per notice / `55 Pa. Code § 275.4`) | Per adverse-action notice instructions | Fast-track discharge notices apply for inpatient/SNF/HHA | N/A for carrier billing; eligibility appeals only |
| **Missed Renewal Reopening** | **90 days** post-termination for missed renewal packet (`42 CFR § 435.916(a)(3)(iii)`) | Per PA DHS renewal reconsideration rules | N/A | N/A |
| **Internal Plan / MCO Appeal** | Per MCO denial notice (standard 30d decision / **72h** expedited) | Per CHIP insurer/MCO denial notice | **Original:** **120 days** from receipt to MAC (`42 CFR § 405.942`). **MA:** 30d pre-service / 60d payment / 7d Part B drug / **72h** fast appeal | Per insurer adverse benefit determination notice (must precede external review) |
| **External / Independent Review** | **External Grievance Review Process** via MCO/DHS (**NOT** PID commercial portal) | **External Grievance Review Process** via MCO/DHS (**NOT** PID commercial portal) | **Original (L2):** **180 days** from receipt to QIC. **MA (L2):** Automatic forward to IRE | **4 months** from *Final Adverse Benefit Determination* to **PID** (`40 P.S. § 991.2164e` / PA Act 146 of 2022; **45d** standard / **72h** expedited) |
| **Hearing / Judicial Escalation** | **DHS BHA** fair hearing; **30 days** to **PA Commonwealth Court** | **DHS BHA** (where applicable); **30 days** to **PA Commonwealth Court** | **L3 (ALJ):** 60d (`$200` AIC). **L4 (Council):** 60d. **L5 (Fed. Court):** 60d (**`$2,000`** AIC on/after Jan 1, 2027) | Administrative/judicial review per PA administrative rules (`1 Pa. Code Part II, Ch. 31–35`) |

---

## 6. Data Hygiene: Stable Statutory Ledger vs. Mutable Thresholds

To keep automated audits deterministic across annual updates, isolate codified citations from mutable policy parameters:

* **Stable Statutory & Regulatory Authorities:** `P.L. 119-21`, `40 P.S. § 991`, `40 P.S. § 991.2164e` (PA Act 146 of 2022), `55 Pa. Code §§ 275.3–275.4`, `42 CFR § 405.942`, `42 CFR § 435.916`, `45 CFR § 147.136`, `45 CFR Part 149`, `45 CFR §§ 155.500–155.555`, `29 U.S.C. § 1132`. *(Note: For external review, use `45 CFR § 147.136` / `40 P.S. § 991.2164e`; do not use an unpinned citation.)*
* **Mutable Thresholds (version by `effective_date`):** FPL dollar charts, OEP/SEP cutoffs, 2027 hold-harmless window dates (`2027-01-01` to `2027-06-30`), Medicare Level 5 AIC (`$1,960` vs. `$2,000`), and MCO/carrier directories.

---

## 7. Primary Sources & Verification Ledger (APA-style hyperlinks)

*Citation format note:* Agency/author. (Date/page title as published). *Title*. URL (retrieved/verified 2026-12-26). Use the official source for the controlling rule.

1. PA DHS — Changes Coming to Medicaid in Pennsylvania: `https://www.pa.gov/agencies/dhs/resources/medicaid/medicaid-changes`
2. PA DHS — Medicaid Toolkit (Work Requirements & Six-Month Renewals): `https://www.pa.gov/agencies/dhs/resources/medicaid/medicaid-toolkit`
3. PA DHS — Six-Month Hold-Harmless Opt-In: `https://www.pa.gov/agencies/dhs/newsroom/shapiro-admin-opt-in-to-six-month-hold-harmless-to-help-medicaid`
4. PA DHS — Operations Memorandum `#26-09-01` (Noncitizen MA Eligibility): `https://www.pa.gov/content/dam/copapwp-pagov/en/dhs/documents/docs/publications/oim-pcs-and-ops-memos/ops-26-09-01-changes-for-noncitizen-federally-funded-ma-eligibility-hr1.pdf`
5. PA DHS — Medical Assistance Bulletin `99-26-08`: `https://www.pa.gov/content/dam/copapwp-pagov/en/dhs/documents/docs/publications/documents/forms-and-pubs-omap/mab2026100101.pdf`
6. PA DHS — CHIP Eligibility and Benefits: `https://www.pa.gov/agencies/dhs/resources/chip/eligibility-and-benefits`
7. CMS — Contract Year 2027 Medicare Advantage & Part D Final Rule: `https://www.cms.gov/newsroom/fact-sheets/contract-year-2027-medicare-advantage-part-d-final-rule`
8. Medicare.gov — Your Medicare in 2027: `https://www.medicare.gov/publications/12229-your-medicare-in-2027-whats-new-and-changing.pdf`
9. Pennie — What's New: `https://pennie.com/whats-new/`
10. PHIEA — Open Enrollment Deadline Extended Until Dec 22, 2026: `https://agency.pennie.com/pennies-open-enrollment-deadline-has-been-extended-for-2027-coverage-until-december-22`
11. IRS — Repayment Caps Eliminated for Excess APTC: `https://irs.gov/tax-professionals/eitc-central/repayment-caps-eliminated-for-excess-advance-payments-of-the-premium-tax-credit`
12. PA General Assembly — Act 146 of 2022 (`40 P.S. § 991.2164e`): `https://www.palegis.us/statutes/consolidated/view-statute?SESSYR=2022&SESSIND=0&ACTNUM=0146.&SMTHLWIND=&CHPT=000.&SCTN=007.&SUBSCTN=000.`
13. GovInfo — Public Law 119-21 (H.R. 1): `https://www.govinfo.gov/link/plaw/119/public/21`
14. eCFR — `45 CFR § 147.136` (Internal Appeals & External Review): `https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-B/part-147/subpart-B/section-147.136`
15. eCFR — `45 CFR Part 149` (No Surprises Act): `https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-B/part-149`

## 9. Bilingual Quick-Reference Glossary (EN / ES)

This table translates the core Pennsylvania public health insurance, 2027 compliance, and appeal terms into plain-language Spanish equivalents for households reviewing pink DHS renewal envelopes, MCO denial notices, or Pennie determinations.

| English Term | Spanish Equivalent (*Español*) | Plain-Language Meaning (*Definición sencilla*) |
| :--- | :--- | :--- |
| **Aid Paid Pending** | **Ayuda Pagada Pendiente** (continuación de beneficios) | Keeping current Medicaid/MA coverage active while your appeal is pending. You must file **before** the action effective date listed on the notice. |
| **Hold-Harmless Phase** | **Período de Gracia / Sin Penalización** | The six-month PA DHS transition window (**Jan 1–Jun 30, 2027**) where missed work/community-engagement reporting will not trigger adverse disenrollment. |
| **Work & Community Engagement** | **Requisitos de Trabajo y Participación Comunitaria** | Starting **Jan 1, 2027**, the **80 hours/month** rule for non-exempt Medicaid expansion adults (ages 19–64), with exemptions for caregivers, disability, pregnancy, or medical frailty. |
| **Six-Month Redetermination** | **Renovación / Redeterminación Cada Seis Meses** | Shift from annual to semiannual eligibility renewals for expansion adults following their first 2027 renewal. |
| **Pink Envelope (DHS Renewal)** | **Sobre Rosado (Paquete de Renovación de DHS)** | Official PA DHS renewal notice mailed via USPS; ignoring it risks procedural termination even if you still qualify. |
| **Missed Renewal Reopening** | **Reapertura por Renovación Omitida** | **90-day** window after termination to submit a late renewal packet without filing a brand-new application (`42 CFR § 435.916`). |
| **Notice Date vs. Receipt Date** | **Fecha del Aviso vs. Fecha de Recepción** | PA DHS appeals count from the **written notice date**; Original Medicare appeals presume mail receipt **5 days** after the notice date (`42 CFR § 405.942`). |
| **External Grievance Review** | **Revisión Externa de Quejas** | Independent review process for **Medicaid/MA and CHIP** medical denials via the MCO/DHS (**not** the commercial PID portal). |
| **PID External Review** | **Revisión Externa del Departamento de Seguros (PID)** | Independent review for **Pennie / commercial** plans within **4 months** of a Final Adverse Benefit Determination (`40 P.S. § 991.2164e`). |
| **Special Enrollment Period (SEP)** | **Período Especial de Inscripción (SEP)** | A limited window outside Open Enrollment (typically **60 days**) to enroll in Pennie after losing MA/CHIP or experiencing another qualifying life event. |
| **Advance Premium Tax Credit (APTC)** | **Crédito Fiscal Anticipado para Primas (APTC)** | Up-front federal subsidy lowering monthly Pennie premiums; excess amounts must be reconciled on your federal tax return with **no statutory repayment cap** starting tax year 2026. |
| **Amount in Controversy (AIC)** | **Monto en Disputa (AIC)** | Minimum dollar value required to escalate a Medicare appeal (**$200** for Level 3 ALJ; **$2,000** for Level 5 Federal Court on/after Jan 1, 2027). |

---

## 10. MA / CHIP-to-Pennie Special Enrollment Period (SEP) Handoff

When a household loses Pennsylvania Medicaid (MA) or CHIP coverage—including procedural closures for missed renewals or post-**July 1, 2027** work-requirement disenrollments—the transition to **Pennie** follows a strict **60-day** Special Enrollment Period (SEP) clock:

| Handoff Step | Timeline / Rule | Action Required |
| :--- | :--- | :--- |
| **1. Identify Loss-of-Coverage Trigger** | **60 days before** *or* **60 days after** coverage end date | Confirm the exact **termination effective date** on the PA DHS notice (do not confuse with the notice mail date). Loss of minimum essential coverage qualifies for a Pennie SEP. |
| **2. Verify Automatic Account Transfer** | Within days of DHS closure | PA DHS electronically transmits ineligible MA/CHIP cases to **Pennie**; log in at `pennie.com` or call `1-844-844-8040` rather than waiting for paper mail. |
| **3. Check 90-Day MA Reopening First** | Up to **90 days** post-termination (`42 CFR § 435.916`) | If coverage ended solely because a **pink renewal envelope** was missed, submitting the renewal packet to DHS (`compass.state.pa.us` / `1-866-550-4355`) can reopen MA directly without paying Pennie premiums. |
| **4. Upload Proof & Select Plan** | Within the **60-day** SEP window | If ineligible for MA/CHIP, submit the DHS termination notice to Pennie (if requested), compare **Silver** CSR tiers if income is eligible, and select a plan to avoid a gap. |
| **5. Account for 2027 APTC Rules** | Tax year 2026+ reconciliation | Verify household income conservatively before accepting **APTC**, since excess-repayment caps are repealed under `P.L. 119-21`. Confirm non-citizen eligibility if applicable (limited in 2027 to LPRs, Cuban/Haitian entrants, and COFA migrants). |
| **6. Dual-Track Appeal Safeguard** | **30 days** from DHS notice date | If you believe DHS terminated MA/CHIP in error, file a **DHS Fair Hearing** (and request **Aid Paid Pending** before the effective date) **and** monitor your Pennie SEP clock simultaneously so you do not miss the 60-day backup window. |

### Spanish Quick-Notice Summary (*Resumen Rápido para Familias*)
> **¿Perdió Medicaid (MA) o CHIP en Pensilvania?**  
> * Si perdió cobertura por no entregar su **sobre rosado de renovación**, tiene **90 días** para enviarlo a DHS y reabrir su caso en `compass.state.pa.us` o al `1-866-550-4355`.  
> * Si ya no califica para MA/CHIP, tiene **60 días** antes o después de la fecha en que termina su cobertura para inscribirse en un plan de **Pennie** (`pennie.com` o `1-844-844-8040`).  
> * Si cree que DHS cometió un error, apele dentro de los **30 días** a partir de la fecha del aviso. Para mantener su cobertura activa durante la apelación (*Ayuda Pagada Pendiente*), debe presentarla **antes** de la fecha efectiva de cancelación.

---
**Navigation:** [Home](Home.md) · [For Peepaw & Meemaw](For-Peepaw-and-Meemaw.md) · [Quick Start](Quick-Start.md) · [Printable Report](Printable-Report.md) · [PA Action Steps (EN/ES)](PA-Health-Action-Steps-EN-ES.md)

**Safety note:** Educational use only. Not medical, legal, or billing advice. Do not paste private info (SSN/full DOB/account numbers) into public places. Verify dates/deadlines against your actual notice.

**Sources / APA-style references:** See page links and the repo’s cited authorities (e.g., PA DHS, CMS, Pennie/PHIEA, IRS, eCFR, PA Code). Last reviewed: 2026-12-26.
