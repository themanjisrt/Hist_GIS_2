# Data entry guide

One decree = one row in `petitioners`, plus rows in the other tables, all with
the **same `decree_id`**. Leave the ID columns other than `decree_id` blank;
they are auto-numbered.

- **`petitioners` (exactly 1 row):** `decree_id`, `petitioner_name`,
  `petitioner_title`, `petitioner_gender` (`male` / `female` / `group`),
  `complaint_subject`, `month` and `year`.
- **`locations` (1 or more rows, one per place):** `decree_id`,
  `location_name` (modern place/country), `receiver_location` (Ottoman name),
  `lat` and `long` (decimal degrees, e.g. `37.8746`, `32.4932`).
- **`receivers` (1 or more rows):** `decree_id` and `receiver_title`.
- **`defendants` (1 row):** `decree_id`, `defendant_name`,
  `defendant_category` and `defendant_status`.
- **`financial_claims` (1 row):** `decree_id`, `amount_gurus`, `amount_akce`,
  `claim_type` and `quantification`. Leave `normalized_gurus` blank to
  calculate it (1 guruş = 80 akçe). Use `0` for unquantified claims.
- **`admin_hierarchy` (1 row):** `decree_id`, `eyalet`, `sancak`, `kaza` and
  `karye_or_nefs`.
- **`resolutions` (1 row):** `decree_id`, `directive_type`,
  `directive_summary` and `target_authority`.

## Rules of thumb

- **Column names must not change.** You can add extra columns for your own
  notes; the portal ignores them.
- **Keep spelling consistent.** `defendant_status`, `defendant_category`,
  `eyalet` and `claim_type` feed the filters and charts. A typo creates a new
  category. Reuse existing values and copy from earlier rows.
- **Coordinates** use `.` for decimals and no degree signs. Rows without valid
  coordinates stay in the tables but do not appear on the map.
- **Check the result.** After syncing, open `/api/status` (Flask) or run
  `python scripts/export_data.py`. Warnings list problems such as
  `defendants: no row for decree_id [57]` or
  `decree_id 99 has no matching row in petitioners`.
