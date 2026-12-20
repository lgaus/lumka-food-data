# LUMKA food data (Open Food Facts selection)

This repository publishes the Open Food Facts data that the LUMKA app uses, as required by the
Open Database License (ODbL 1.0, section 4.6).

**Download:** the newest release ([Releases](../../releases/latest)) contains
- `off-products.csv.gz` — the database (CSV, UTF-8, comma separated, header row),
- `offProducts.ts` and `run-import.mjs` — the exact method used to build it from the Open Food Facts export.

## Source and license

Contains information from [Open Food Facts](https://world.openfoodfacts.org), which is made available here under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
Individual contents are under the [Database Contents License (DbCL) 1.0](https://opendatacommons.org/licenses/dbcl/1-0/).
This selection is a derivative database and is available under the same licenses.

No product images are included.

## Changes compared to Open Food Facts

- **Selection:** products sold in Germany (`countries_tags` contains `en:germany`) with a German product name
  (`product_name_de`), a valid barcode (GTIN check digit, no in-store codes) and energy, protein, fat and
  carbohydrates per 100 g; taken from the JSONL export; the most scanned products by
  `unique_scans_n`. Once selected, a product stays in the selection.
- **Skipped as implausible:** more than 900 kcal per 100 g, protein + fat + carbohydrates above 105 g per 100 g, or any
  nutrient outside 0–100 g per 100 g.
- **Derived values:** kcal from kJ (÷ 4.184) when kcal is missing; salt from sodium (× 2.5) when salt is missing;
  only the first brand; labels reduced to vegan / vegetarian / organic.
- **Corrections:** values reported by LUMKA users and checked by the maintainer replace the Open Food Facts value.
- **Additions:** `search_keys` (extra search terms), `name_en` / `name_ru` (translations, when present).
- **Not published:** products hidden by the maintainer after review.
- Text cells that start with `=`, `+`, `-` or `@` get a leading `'` so spreadsheets don't run them as formulas.

## Columns

`barcode, name_de, brand, quantity, package_grams, stores, allergens, labels, countries, energy_kcal_100g, protein_100g, fat_100g,
carbo_100g, sat_fat_100g, mono_fat_100g, poly_fat_100g, sugar_100g, lactose_100g, fiber_100g, salt_100g,
portion_grams, name_en, name_ru, search_keys, off_modified_at`

Nutrients per 100 g; empty = unknown. Lists (`stores`, `allergens`, `labels`, `search_keys`) are comma separated.

## Disclaimer

Provided as is, without warranty. The data is collected by volunteers and may be wrong or incomplete; it is for
information only and not for medical purposes.
