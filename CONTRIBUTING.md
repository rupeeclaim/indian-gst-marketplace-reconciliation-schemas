# Contributing Anonymized Indian Portal Schemas

Contributions adding new anonymized CSV header layouts (for example, updated Seller Central columns, TallyPrime XML/CSV export variants, or new GSTN IMS advisory fields) are welcome:

1. Scrub real GSTINs, PANs, buyer phone numbers, and proprietary SKU names before opening a pull request.
2. Run `python3 scripts/validate_samples.py` to confirm UTF-8 CSV/JSON formatting.
3. Verify compatibility against the corresponding client-side parser on [RupeeClaim.in](https://rupeeclaim.in).
