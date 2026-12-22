# beBee Observed Salary Benchmarks v2 (Explicit Annual Advertised Minimum)

- **Schema version:** `2.0.0-observed`
- **Concept DOI:** `10.5281/zenodo.25495569`
- **License:** CC BY 4.0
- **Cutoff date:** `2026-12-22`
- **Generated at:** `2026-12-22T11:29:58.289Z`
- **Source index:** `jobs_pro`
- **Period:** `year`
- **Salary basis:** `advertised_minimum`
- **Contains fallback/modeled estimates:** `false`
- **Minimum sample size per country/currency:** `20`
- **Portal market coverage (99/99 incl. PT and AO):** `99` countries total (`47` observed, `37` observed in native currency, `46` insufficient sample, `6` no observed data yet).
- **Total observed job postings included:** `191964`

## Methodology
Explicitly sourced annual advertised minimum salaries (remuneration_source in employer/provider_currency_explicit, excluding ai_inferred/country_baseline/bebee_market_data/estimated; remuneration_period annual-only) from active non-expired job postings (end_date>=now; deleted absent, soft_deleted, blocked, and is_duplicate excluded). Zero modeled, imputed, or fallback values. Percentiles (p25/p50/p75) are published only for country_code/currency groups with sampleSize >= 20; smaller or empty markets emit null.

## Data Quality Notes
- `currency_scope` distinguishes each market's native currency (`native`) from postings declared in a foreign currency (`foreign`).
- Values are exported verbatim as declared by the employer or provider (`remuneration_period=year`, `advertised_minimum`) with zero synthetic adjustments, imputations, or fallback formulas; upstream feeds can occasionally contain mislabeled periods (e.g., monthly values tagged as annual) or mislabeled currencies, so downstream consumers should filter by `currency_scope=native` and apply domain sanity checks before ranking.

## Files
- `observed-salaries-by-country-v2.json` — full structured dataset with metadata and coverage status for all 99 portal markets.
- `observed-salaries-by-country-v2.csv` — flat CSV table matching the JSON rows verbatim (empty cells indicate null / insufficient sample).
- `README-v2.md` — this methodology file (auto-generated from dataset metadata so prose and data never diverge).
