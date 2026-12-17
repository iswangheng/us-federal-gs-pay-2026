# US federal General Schedule pay, 2026 (every locality, GS-1 to GS-15)

Every 2026 federal General Schedule rate in one file: **58 locality areas plus the national base table, GS-1 to GS-15, steps 1 to 10 — 8,850 rows.**

Machine-readable CSV and JSON, transcribed from OPM's own 2026 pay workbook. No scraping of third-party pay sites, no estimates.

Maintained by [Federal Resume Builder](https://federalresumebuilder.com/data/), which publishes the same figures as HTML tables (one page per grade, one page per city) and keeps a free resume checker for federal announcements.

## Why this exists

OPM publishes the 2026 rates as a multi-sheet Excel workbook. Answering "what does a GS-13 step 1 pay in Denver" then means opening a spreadsheet, finding the right sheet, and reading a cell. This repo is that workbook flattened into one table you can `grep`, sort, chart, or load into a database.

## Files

| File | What it is |
|---|---|
| [`gs-pay-2026.csv`](gs-pay-2026.csv) | one row per table × grade × step, 8,850 rows |
| [`gs-pay-2026.json`](gs-pay-2026.json) | the same data nested by area, as the site loads it |
| [`data-stories.md`](data-stories.md) | four findings worth quoting, with the command to re-check each one |

## Columns

| Column | Example | Notes |
|---|---|---|
| `year` | 2026 | pay year |
| `table_type` | locality | `base` (before locality pay) or `locality` |
| `locality_code` | DCB | OPM area code; the base table is `GS` |
| `locality_name` | Washington-Baltimore-Arlington, DC-MD-VA-WV-PA | OPM's name for the area |
| `locality_pct` | 33.94 | the rate this area's table implies; blank for the base table |
| `grade` | 13 | GS grade 1–15 |
| `step` | 1 | step 1–10 |
| `annual_usd` | 121785 | OPM annual rate |
| `hourly_usd` | 58.35 | OPM hourly rate, 2,087-hour year |
| `biweekly_usd` | 4684.04 | derived: annual ÷ 26 |

Two columns are derived and labelled as such: `biweekly_usd` = annual ÷ 26, and `locality_pct` = the area's GS-12 step 1 ÷ the base table's GS-12 step 1 − 1.

## Quick start

```bash
# GS-13 step 1, highest-paying areas first
python3 -c "import csv;r=[x for x in csv.DictReader(open('gs-pay-2026.csv')) if x['grade']=='13' and x['step']=='1'];r.sort(key=lambda x:-int(x['annual_usd']));[print(x['locality_code'],x['annual_usd']) for x in r[:5]]"

# every cell sitting at the 2026 cap
python3 -c "import csv;print(sum(1 for x in csv.DictReader(open('gs-pay-2026.csv')) if x['annual_usd']=='197200'))"
```

## What this dataset does not contain

- **No 2027 rates.** OPM has not published them. Anything claiming 2027 GS numbers today is a projection.
- **No pay-cap column.** The 2026 cap is **$197,200**. 97 cells sit exactly at it (95 are GS-15 steps, plus San Francisco GS-14 steps 9 and 10). A capped cell is not base + locality arithmetic.
- **No Title 38, SES, or other pay systems.** Physicians, nurses, SES, and senior executive schedules are separate tables with separate rules.

## Source and accuracy

Source: OPM, *2026 General Schedule (GS) pay rates*, <https://www.opm.gov/policy-data-oversight/pay-leave/salaries-wages/2026/2026-general-schedule-pay-rates.xlsx>, read 2026-11-30.

All 58 locality percentages were checked cell by cell against OPM's published 2026 rates, and every value in the rendered site tables was re-computed from this file before publication.

## Citation

> OPM, 2026 General Schedule pay rates, compiled by Federal Resume Builder, accessed 2026-12-11. https://federalresumebuilder.com/data/

```bibtex
@misc{frb_gs2026,
  title  = {2026 General Schedule pay rates, all 58 locality areas},
  author = {{U.S. Office of Personnel Management}},
  year   = {2026},
  note   = {Compiled as CSV by Federal Resume Builder},
  url    = {https://federalresumebuilder.com/data/}
}
```

## License

The underlying rates are U.S. government data and not subject to copyright. The compilation and derived columns are released under CC0. Reuse freely; a link back is welcome but not required.

Not affiliated with OPM, USAJOBS, or any federal agency.
