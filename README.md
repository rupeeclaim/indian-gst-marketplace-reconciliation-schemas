# Indian GST, Income Tax & Marketplace Reconciliation Schemas & Sample Datasets (2026–2027)

[![License: MIT](https://img.shields.io/badge/License-MIT-emerald.svg)](LICENSE)
[![Zero-Upload Browser Scanners](https://img.shields.io/badge/Live_Local_Validators-RupeeClaim.in-047857)](https://rupeeclaim.in)
[![Python 3.8+](https://img.shields.io/badge/Python-Zero_Dependencies-blue.svg)](scripts/validate_samples.py)

Open-source collection of **17 anonymized Indian financial reconciliation CSV/JSON schemas, statutory edge-case datasets, and variance formulas** covering:
- **Indian Marketplaces, Quick-Commerce & D2C Logistics:** Amazon Seller Central Flat-File V2, Flipkart 14-Day SPF, Meesho RTO, Blinkit/Zepto/Instamart Short-GRN, Myntra/Ajio settlements, Swiggy/Zomato restaurant annexures, Shiprocket/Delhivery/BlueDart weight disputes, Shopify Gateway/COD UTR matching, and Sec 194-O TDS / Sec 52 GST TCS credits.
- **GST, Income Tax, TRACES TDS & ICEGATE Exports:** GSTR-2B vs Purchase Register (CGST Sec 16(4)), MSME Sec 43B(h) 15/45-day year-end cliffs, Form GST DRC-01B & DRC-01C 7-day Part-B replies, GST Invoice Management System (IMS) action matrices, RCM self-invoices (Table 3.1(d)), CGST Rule 37 & 37A time-bar-exempt ITC re-claims, GSTR-1 vs IRP E-Invoice parity, Form 26Q TRACES unconsumed challans, and Rule 89(4) Export LUT / ICEGATE RoDTEP scrips.

> **Run Interactive Audits Locally in Browser RAM (Zero File Upload):**
> Every dataset in this repository maps directly to a free, client-side browser scanner on **[RupeeClaim.in](https://rupeeclaim.in)** — built for Indian sellers, CFOs, and Chartered Accountants who want instant CSV/XLSX/JSON variance workpapers without uploading confidential PAN, GSTIN, or SKU margin data to cloud servers.

---

## Directory Structure

```text
.
├── samples/
│   ├── marketplace/          # 8 anonymized Amazon, Flipkart, Meesho, Q-Com, 3PL, Food & Shopify CSVs
│   └── gst_tax_export/       # 9 anonymized GSTR-2B (CSV + official JSON), 43B(h), DRC-01B/C, IMS, TDS & RoDTEP files
├── schemas/
│   └── indian_reconciliation_schemas.json   # Machine-readable column definitions & validator endpoints
├── formulas/
│   └── indian-statutory-rules-reference.md  # Statutory deadlines & arithmetic formulas (Sec 16(4), 43B(h), Rule 88C/88D)
└── scripts/
    └── validate_samples.py                  # Zero-dependency Python CLI test runner
```

---

## Complete Schema & Live Browser Validator Directory (17 Tools)

### A. Marketplace, Quick-Commerce & D2C Recovery Schemas (8 Datasets)

| # | Dataset File | Key Columns | Live Local-RAM Scanner | Step-by-Step Walkthrough |
| :- | :--- | :--- | :--- | :--- |
| 1 | [`01_amazon_india_flat_file_v2_sample.csv`](samples/marketplace/01_amazon_india_flat_file_v2_sample.csv) | `order_id`, `sku`, `expected_fee_inr`, `charged_fee_inr`, `reimbursement_due_inr` | [Amazon V2 Auditor](https://rupeeclaim.in/amazon-audit) | [How-To Guide](https://rupeeclaim.in/blog/how-to-use-amazon-flat-file-v2-auditor) |
| 2 | [`02_meesho_rto_flipkart_14day_spf_sample.csv`](samples/marketplace/02_meesho_rto_flipkart_14day_spf_sample.csv) | `sub_order_id`, `portal`, `days_since_return`, `claim_value_inr`, `spf_status` | [Meesho & Flipkart SPF](https://rupeeclaim.in/meesho-flipkart-audit) | [How-To Guide](https://rupeeclaim.in/blog/how-to-use-meesho-rto-flipkart-spf-scanner) |
| 3 | [`03_quick_commerce_short_grn_blinkit_zepto_sample.csv`](samples/marketplace/03_quick_commerce_short_grn_blinkit_zepto_sample.csv) | `po_number`, `dispatched_qty`, `grn_accepted_qty`, `unit_landing_inr` | [Q-Com Short-GRN Auditor](https://rupeeclaim.in/qcom-deduction-audit) | [How-To Guide](https://rupeeclaim.in/blog/how-to-use-quick-commerce-short-grn-auditor) |
| 4 | [`04_ecom_sec194o_tds_sec52_gst_tcs_sample.csv`](samples/marketplace/04_ecom_sec194o_tds_sec52_gst_tcs_sample.csv) | `portal_gstin_tan`, `deducted_in_settlement_inr`, `credited_in_portal_inr` | [194-O TDS & TCS Matcher](https://rupeeclaim.in/ecom-tcs-tds-audit) | [How-To Guide](https://rupeeclaim.in/blog/how-to-use-194o-tds-gst-tcs-matcher) |
| 5 | [`05_courier_weight_dispute_3pl_sample.csv`](samples/marketplace/05_courier_weight_dispute_3pl_sample.csv) | `awb_number`, `sku_actual_kg`, `billed_kg`, `expected_freight_inr`, `billed_freight_inr` | [Courier Weight Scanner](https://rupeeclaim.in/courier-weight-audit) | [How-To Guide](https://rupeeclaim.in/blog/how-to-use-courier-weight-dispute-scanner) |
| 6 | [`06_myntra_ajio_fashion_settlement_sample.csv`](samples/marketplace/06_myntra_ajio_fashion_settlement_sample.csv) | `packet_id`, `portal`, `expected_net_payout_inr`, `actual_utr_payout_inr` | [Myntra & Ajio Reconciler](https://rupeeclaim.in/myntra-ajio-audit) | [How-To Guide](https://rupeeclaim.in/blog/how-to-use-myntra-ajio-settlement-reconciler) |
| 7 | [`07_swiggy_zomato_restaurant_payout_sample.csv`](samples/marketplace/07_swiggy_zomato_restaurant_payout_sample.csv) | `order_id`, `aggregator`, `expected_kitchen_net_inr`, `settled_net_inr` | [Swiggy & Zomato Auditor](https://rupeeclaim.in/swiggy-zomato-payout) | [How-To Guide](https://rupeeclaim.in/blog/how-to-use-swiggy-zomato-payout-auditor) |
| 8 | [`08_shopify_gateway_cod_remittance_sample.csv`](samples/marketplace/08_shopify_gateway_cod_remittance_sample.csv) | `shopify_order`, `channel`, `order_collectible_inr`, `utr_settled_inr` | [Shopify & COD Auditor](https://rupeeclaim.in/gateway-cod-audit) | [How-To Guide](https://rupeeclaim.in/blog/how-to-use-shopify-gateway-cod-remittance-auditor) |

### B. GST, Income Tax, TDS & Export Statutory Schemas (9 Datasets + Official JSON Mock)

| # | Dataset File | Key Columns | Live Local-RAM Scanner | Step-by-Step Walkthrough |
| :- | :--- | :--- | :--- | :--- |
| 9 | [`09_gstr2b_vs_purchase_register_sec16_4_sample.csv`](samples/gst_tax_export/09_gstr2b_vs_purchase_register_sec16_4_sample.csv) + [`JSON`](samples/gst_tax_export/09b_official_format_gstr2b_mock.json) | `supplier_gstin`, `invoice_no`, `gstr2b_itc_inr`, `books_claimed_itc_inr` | [GSTR-2B Lost ITC Scanner](https://rupeeclaim.in/gst-itc-audit) | [How-To Guide](https://rupeeclaim.in/blog/how-to-use-gstr-2b-lost-itc-scanner) |
| 10 | [`10_msme_sec43bh_15_45_day_aging_sample.csv`](samples/gst_tax_export/10_msme_sec43bh_15_45_day_aging_sample.csv) | `udyam_category`, `has_written_agreement`, `days_outstanding_mar31`, `unpaid_principal_inr` | [MSME Sec 43B(h) Cliff](https://rupeeclaim.in/msme-43bh-cliff) | [How-To Guide](https://rupeeclaim.in/blog/how-to-use-msme-section-43bh-cliff-calculator) |
| 11 | [`11_gst_drc01b_drc01c_notice_variance_sample.csv`](samples/gst_tax_export/11_gst_drc01b_drc01c_notice_variance_sample.csv) | `return_period`, `notice_form`, `portal_reference_inr`, `filed_gstr3b_inr` | [DRC-01B & 01C Rescue Kit](https://rupeeclaim.in/gst-notice-rescue) | [How-To Guide](https://rupeeclaim.in/blog/how-to-use-gst-drc-01b-01c-notice-rescue-kit) |
| 12 | [`12_gst_rcm_self_invoice_table31d_sample.csv`](samples/gst_tax_export/12_gst_rcm_self_invoice_table31d_sample.csv) | `voucher_no`, `expense_head`, `taxable_expense_inr`, `rcm_rate_pct`, `rcm_paid_inr` | [RCM Self-Invoice Validator](https://rupeeclaim.in/gst-rcm-self-invoice) | [How-To Guide](https://rupeeclaim.in/blog/how-to-use-gst-rcm-self-invoice-validator) |
| 13 | [`13_gst_ims_inward_action_matrix_sample.csv`](samples/gst_tax_export/13_gst_ims_inward_action_matrix_sample.csv) | `supplier_gstin`, `doc_no`, `doc_type`, `ims_tax_inr`, `recommended_ims_action` | [GST IMS Action Guard](https://rupeeclaim.in/gst-ims-reconciler) | [How-To Guide](https://rupeeclaim.in/blog/how-to-use-gst-ims-bulk-action-guard) |
| 14 | [`14_cgst_rule37_rule37a_itc_reclaim_sample.csv`](samples/gst_tax_export/14_cgst_rule37_rule37a_itc_reclaim_sample.csv) | `supplier_gstin`, `earlier_reversed_itc_inr`, `trigger_cleared`, `reclaim_eligible_inr` | [Rule 37 & 37A Re-Claimer](https://rupeeclaim.in/gst-rule-37-37a) | [How-To Guide](https://rupeeclaim.in/blog/how-to-use-gst-rule-37-37a-itc-reclaim-tracker) |
| 15 | [`15_gstr1_vs_irp_einvoice_parity_sample.csv`](samples/gst_tax_export/15_gstr1_vs_irp_einvoice_parity_sample.csv) | `sales_inv_no`, `irn_status`, `erp_tax_inr`, `gstr1_auto_tax_inr` | [GSTR-1 vs E-Invoice](https://rupeeclaim.in/gstr1-einvoice-audit) | [How-To Guide](https://rupeeclaim.in/blog/how-to-use-gstr1-irp-einvoice-auditor) |
| 16 | [`16_bulk_tds_26q_traces_challan_sample.csv`](samples/gst_tax_export/16_bulk_tds_26q_traces_challan_sample.csv) | `deductee_pan`, `section`, `tds_required_inr`, `tds_booked_inr`, `unconsumed_challan_inr` | [Bulk TDS & TRACES](https://rupeeclaim.in/tds-traces-validator) | [How-To Guide](https://rupeeclaim.in/blog/how-to-use-bulk-tds-traces-challan-validator) |
| 17 | [`17_export_lut_rule89_4_icegate_rodtep_sample.csv`](samples/gst_tax_export/17_export_lut_rule89_4_icegate_rodtep_sample.csv) | `shipping_bill_no`, `fob_value_inr`, `unclaimed_lut_itc_inr`, `rodtep_scrip_inr` | [Export LUT & RoDTEP](https://rupeeclaim.in/export-refund-rodtep) | [How-To Guide](https://rupeeclaim.in/blog/how-to-use-export-lut-refund-rodtep-finder) |

---

## Direct Excel, TallyPrime & Income-tax Act, 2025 Workflow Calculators (10 Long-Tail Tools)

Following the **Income-tax Act, 2025** (effective **1 April 2026** for Tax Year 2026–27), several high-frequency Indian reconciliation checks carry updated statutory section and form numbers alongside their 1961 Act equivalents:

- [GSTR-2B vs TallyPrime Purchase Register Excel Reconciliation Tool](https://rupeeclaim.in/gstr-2b-vs-tally-purchase-register-excel-reconciliation)
- [MSME Section 37(2)(g) [Earlier Sec 43B(h)] & Form No. 26 45-Day Payment Disallowance Calculator](https://rupeeclaim.in/msme-section-37-2-g-43bh-45-day-payment-disallowance-calculator)
- [Form GST DRC-01C Part-B Reply Format & GSTR-3B vs GSTR-2B Excess ITC Calculator](https://rupeeclaim.in/gst-drc-01c-part-b-reply-format-gstr-3b-vs-2b-reconciliation)
- [GST IMS vs Purchase Register Pre-14th Deemed Acceptance Excel Reconciler](https://rupeeclaim.in/gst-ims-vs-purchase-register-excel-reconciliation-14th-cutoff)
- [Form No. 140 [Earlier Form 26Q] & Sec 393 PAN TDS Rate + TRACES Challan Checker](https://rupeeclaim.in/form-26q-form-140-tds-rate-pan-validator-traces-challan-excel)
- [E-Commerce Sec 393(1) [Earlier 194-O] 0.1% TDS & CGST Sec 52 0.5% TCS vs Form 168 / 26AS Matcher](https://rupeeclaim.in/ecommerce-section-393-194o-tds-gst-tcs-26as-form-168-reconciliation)
- [Amazon India Easy Ship & FBA Weight Handling Fee Overcharge Calculator (Settlement V2 CSV)](https://rupeeclaim.in/amazon-india-easy-ship-fba-weight-handling-fee-overcharge-calculator)
- [Meesho Courier RTO, Wrong Return & Flipkart 14-Day SPF Payment Reconciliation Excel Tool](https://rupeeclaim.in/meesho-rto-wrong-return-flipkart-spf-payment-reconciliation-excel)
- [Shiprocket & Delhivery Weight Discrepancy Volumetric Calculator (Bulk AWB Excel)](https://rupeeclaim.in/shiprocket-delhivery-weight-discrepancy-volumetric-calculator-excel)
- [Blinkit, Zepto & Swiggy Instamart PO vs GRN Short-Supply Reconciliation Excel Tool](https://rupeeclaim.in/blinkit-zepto-instamart-po-vs-grn-short-supply-reconciliation-excel)

---

## Quick Start (Local CLI Validation)

Verify all 17 CSV schemas and the mock GSTR-2B JSON locally with Python 3 (no external `pip` packages needed):

```bash
python3 scripts/validate_samples.py
```

---

## Architectural Comparisons & Statutory Deep Dives

- [RupeeClaim vs Cloud GST Suites (ClearTax, Zoho Books & Cloud GSPs)](https://rupeeclaim.in/blog/rupeeclaim-vs-cleartax-zoho-gst-reconciliation)
- [RupeeClaim vs Enterprise OMS Reconciliation Platforms (eVanik, EasyEcom & Unicommerce)](https://rupeeclaim.in/blog/rupeeclaim-vs-cloud-oms-marketplace-reconciliation)
- [RupeeClaim vs Single-Aggregator 3PL Weight Panels (Shiprocket / 3PL Dashboards)](https://rupeeclaim.in/blog/rupeeclaim-vs-shiprocket-3pl-weight-dispute-tools)
- [RupeeClaim vs Manual Excel VLOOKUPs & Public AI Chatbot Uploads](https://rupeeclaim.in/blog/rupeeclaim-vs-excel-vlookup-manual-ca-audits)
- [Full Statutory SOP & Guide Library (27 Guides)](https://rupeeclaim.in/blog/)

## Disclaimer & License

All GSTINs, PANs, Order IDs, AWBs, and vendor names in `samples/` are synthetic test records created for software testing and accounting workflow education. Statutory rules vary by notification and case facts; verify formal tax filings with a Chartered Accountant. Released under the [MIT License](LICENSE).
