# Indian Statutory, GST, TDS & Marketplace Reconciliation Formula Reference (FY 2026-27)

> Reference cheat sheet for ERP developers, Chartered Accountants, and e-commerce finance teams building local-first audit pipelines. Interactive zero-upload browser implementations for every formula below are hosted at **[RupeeClaim.in](https://rupeeclaim.in)**.

## 1. CGST Section 16(4) Input Tax Credit Cut-Off
- **Outer Time Limit:** Earlier of **November 30** following the end of the financial year to which the invoice or debit note pertains, or the **actual filing date of GSTR-9** Annual Return.
- **Reconciliation Delta:**
  `Unclaimed_Eligible_ITC = max(0, GSTR2B_Available_ITC - Books_Claimed_GSTR3B_ITC)` (excluding rows marked `itcavl = "N"` or blocked under Sec 17(5)).
- **Live Browser Auditor:** [GSTR-2B Lost ITC Scanner](https://rupeeclaim.in/gst-itc-audit) | [SOP Guide](https://rupeeclaim.in/blog/gstr-2b-offline-itc-matching-16-4)

## 2. Income Tax Section 43B(h) MSME Year-End Disallowance (15 / 45-Day Rule)
- **Covered Vendors:** Udyam-registered **Micro** and **Small** enterprises engaged in manufacturing or services (Medium enterprises are excluded from Sec 43B(h)).
- **Credit Limit (MSMED Act Sec 15):**
  - **15 days** where no written agreement on payment terms exists.
  - Up to **45 days** maximum where a written agreement exists (clauses exceeding 45 days are statutorily capped at 45 days).
- **Cash Tax Disallowance Exposure across March 31:**
  `FY_Cash_Tax_Exposure = Overdue_Micro_Small_Principal_INR * (Effective_Tax_Rate_Pct / 100)`
- **Live Browser Auditor:** [MSME Section 43B(h) Cliff Calculator](https://rupeeclaim.in/msme-43bh-cliff) | [SOP Guide](https://rupeeclaim.in/blog/msme-section-43bh-45-day-rule)

## 3. Automated GST Notices: Form DRC-01B (Rule 88C) & Form DRC-01C (Rule 88D)
- **DRC-01B:** Triggered when outward tax liability in GSTR-1/IFF exceeds tax declared in GSTR-3B beyond prescribed portal thresholds.
- **DRC-01C:** Triggered when ITC availed in GSTR-3B exceeds auto-populated GSTR-2B ITC beyond prescribed thresholds.
- **7-Day Statutory Action Window:** Reply in Part-B with invoice-level reason schedules and/or discharge differential tax + Sec 50 interest via Form DRC-03 within **7 days** to avoid Rule 59(6) outward GSTR-1 blocks.
- **Live Browser Auditor:** [GST DRC-01B & DRC-01C Rescue Kit](https://rupeeclaim.in/gst-notice-rescue) | [SOP Guide](https://rupeeclaim.in/blog/gst-drc-01b-01c-reply-sop)

## 4. CGST Rule 37 & Rule 37A Time-Bar-Exempt ITC Re-Claims
- **Rule 37 (180-Day Vendor Payment):** ITC reversed due to non-payment of supplier consideration + tax within 180 days becomes eligible for re-claim in the tax period of actual payment, without being blocked by the Section 16(4) November 30 cut-off.
- **Rule 37A (Supplier GSTR-3B Non-Filing):** ITC reversed by November 30 because a supplier failed to file GSTR-3B by September 30 can be re-claimed once the supplier subsequently files that pending GSTR-3B.
- **Live Browser Auditor:** [Rule 37 & 37A ITC Re-Claim Tracker](https://rupeeclaim.in/gst-rule-37-37a)

## 5. Marketplace & Quick-Commerce Variance Formulas
- **Amazon Flat-File V2 Overcharge:** `max(0, Charged_Weight_Or_Referral_Fee - Expected_Slab_Fee) + Pending_Warehouse_Lost_Damaged_Reimbursement` -> [Amazon V2 Auditor](https://rupeeclaim.in/amazon-audit)
- **Quick-Commerce Short-GRN (Blinkit / Zepto / Instamart):** `max(0, ASN_Dispatched_Qty - GRN_Accepted_Qty) * Unit_Landing_INR + Disputed_SLA_Debit_Note_INR` -> [Q-Com Short-GRN Auditor](https://rupeeclaim.in/qcom-deduction-audit)
- **3PL Courier Volumetric vs Dead Weight:** `Volumetric_Kg = (Length_cm * Breadth_cm * Height_cm) / 5000`; dispute typically due within **7 calendar days** -> [Courier Weight-Dispute Scanner](https://rupeeclaim.in/courier-weight-audit)

*Note: Statutory deadlines, turnover thresholds, and marketplace policies depend on applicable government notifications and partner agreements; verify formal tax filings with a qualified Chartered Accountant.*
