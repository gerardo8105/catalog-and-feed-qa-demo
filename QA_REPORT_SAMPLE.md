# QA Audit Sample Report (Synthetic Data)

## 1. Real Estate Feed (`listings_dirty.csv`)
- Duplicate detected: `A-1` and `a1` (Marbella, ES, 320 m², same price with different formatting).
- Missing/unverified fields:
  - `A-1` / `a1`: missing energy certificate; normalize numeric format (`1250000`).
  - `004` (Dubai, AE): missing `price`; `owner wants cash` note requires commercial/legal review.
  - `009` (Munich, DE): missing `m2`; currency and balcony/energy checks pending.

| ref_id | city | country | property_type | price_eur | area_m2 | status | issues_found | title_en | title_de | title_ar |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A-1 | Marbella | ES | Villa (unverified) | 1250000 | 320 | Needs review | Duplicate of `a1`; missing energy cert | Pool Villa in Marbella | Villa mit Pool in Marbella [DRAFT_NEEDS_NATIVE_REVIEW] | فيلا بمسبح في ماربيا [DRAFT_NEEDS_NATIVE_REVIEW] |
| 004 | Dubai | AE | Penthouse | Missing | 180 | Needs review | Missing price; cash-only note | Penthouse Sea View | Penthouse mit Meerblick [DRAFT_NEEDS_NATIVE_REVIEW] | بنتهاوس بإطلالة بحرية [DRAFT_NEEDS_NATIVE_REVIEW] |
| 009 | Munich | DE | Apartment (unverified) | 890000 (verify) | Missing | Needs review | Missing `m2`; energy check pending | Old-Building Apartment | Stadtwohnung Altbau [DRAFT_NEEDS_NATIVE_REVIEW] | شقة في مبنى قديم [DRAFT_NEEDS_NATIVE_REVIEW] |

## 2. E-commerce Catalog (`ecommerce_dirty.csv`)
- Duplicate detected: `TSH-01` and `tsh01` (ACME, `19.99` USD, stock `40`, conflicting categories `Clothing` vs `Apparel`).
- Missing/unverified fields:
  - `TSH-01` / `tsh01`: consolidate SKU; missing `title_ar`.
  - `MUG-09`: missing `price_usd`; stock `0`; missing `description_en`.
  - `LAM-22`: missing `title_ar`.

| sku_canonical | name | brand | category_clean | price_usd | stock | issues_found | description_en | title_ar |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TSH-01 | Cotton T-Shirt Black | ACME | Apparel / Clothing | 19.99 | 40 | Merged with `tsh01`; missing `title_ar` | 100% cotton tee | [DRAFT_NEEDS_NATIVE_REVIEW] |
| MUG-09 | Ceramic Mug 350ml | ACME | Home & Kitchen | Missing | 0 | Missing price; out of stock | Missing in source | كوب سيراميك [DRAFT_NEEDS_NATIVE_REVIEW] |
| LAM-22 | LED Desk Lamp | Nova | Lighting | 45.00 | 12 | Missing `title_ar` | USB-C, 3 brightness modes | [DRAFT_NEEDS_NATIVE_REVIEW] |

## Executive Summary
- 8 rows audited (4 listings, 4 SKUs); 2 potential duplicates flagged.
- No missing prices, areas, SKUs, or legal/energy statuses were invented.
- Machine-translated DE/AR drafts require native human verification before publication.
