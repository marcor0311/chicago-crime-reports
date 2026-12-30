# chicago-crime-reports

Batch pipeline that loads Chicago Police Department crime records into Delta tables on Databricks, with S3 as storage. This document describes the design; implementation has not started.

![Data flow from the Chicago Data Portal through bronze, silver and gold tables to the dashboard](docs/data-flow.svg)

## Source

[Crimes - 2001 to Present](https://data.cityofchicago.org/d/ijzp-q8t2) (`ijzp-q8t2`), served through the Socrata API.

| Property | Value |
|---|---|
| Grain | One row per incident; one row per victim for homicides |
| Primary key | `id` |
| Incremental cursor | `updated_on` |
| Volume | 8.7M rows, about 650 inserted or updated per day |
| Refresh | Daily |
| Latency | 7 days |

## Ingestion

**Backfill.** Full extract of the dataset, run once.

**Incremental.** Runs daily and extracts rows by `updated_on`, starting 3 days before the last loaded value to cover late or failed runs. Filtering by `date` would miss corrections: in the second half of December 2026, 16% of updated rows were incidents from before that month.

**Reconciliation.** Monthly full extract, compared by `id` to detect rows deleted at the source, which the cursor cannot capture.

## Data model

| Table | Grain | Load |
|---|---|---|
| `bronze.crimes` | One row per record per extraction | Append |
| `silver.crimes` | One row per `id`, latest version | Merge on `id` |
| `gold.crimes_monthly` | Month, district, crime type | Rebuilt from silver |

Bronze keeps source values unchanged. Types, category names and deduplication are handled in silver.

## Known data issues

| Issue | Handling |
|---|---|
| `case_number` repeats for homicides with several victims | Not used as a key |
| `CRIM SEXUAL ASSAULT` and `CRIMINAL SEXUAL ASSAULT` coexist | Mapped to one value in silver |
| `ward` is null in 7% of rows, almost all from 2001 and 2002 | Kept as null; ward analysis starts in 2003 |
| Coordinates are null in 1.2% of rows and shifted within the block | Kept as null; not valid for address-level analysis |

Row counts and percentages were measured on 2026-12-29.
