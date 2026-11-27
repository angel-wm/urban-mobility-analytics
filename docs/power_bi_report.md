# Power BI Report

[🇪🇸 Ver guía en español](es/power_bi_report.md)

The [Power BI project](../powerbi/urban_mobility_analytics.pbip) opens in Power BI
Desktop and imports data from the project's PostgreSQL database.

## Open and refresh

1. Follow [Local Setup and Commands](local_setup.md#full-postgresql-reconstruction) through **Apply query
   optimizations**. Choose which file to load before building the dimensional
   model.

   | Use case | Load command | `ReportSourceFile` |
   | --- | --- | --- |
   | Reproduce the screenshots | `python -m src.ingestion.download_data`, then `python -m src.ingestion.load_month` | `yellow_tripdata_2025-01.parquet` |
   | Quick check with the tracked sample | `python -m src.ingestion.load_sample` | `yellow_tripdata_2025-01_sample.parquet` |

2. Open the `.pbip` file. In **Transform data → Edit parameters**, select
   `ReportSourceFile`. The project defaults to the full January file.
   Set `PostgreSQLServer` and `PostgreSQLDatabase` if your local settings
   differ from `localhost:5433` and `mobility_db`.
3. Apply the parameters and refresh the report. If Power BI prompts for
   credentials, use the PostgreSQL credentials you configured in `.env`.

The model selects the latest completed ingestion of the named file. If the
file has no completed ingestion in the dimensional model, Power Query reports
the missing file and stops the refresh. If you load a file after initial
setup, rerun **Build the dimensional model** before refreshing Power BI.
The default report view spans the source month. Date, vendor, and payment
filters are synchronized across pages.

## Metric definitions

| Measure | Definition |
| --- | --- |
| Total Trips | Fact rows for the selected source file with a pickup in the expected month. |
| Net Recorded Trip Amount | Sum of the source `total_amount` in USD, including negative amounts. |
| Recorded Tips | Sum of the source `tip_amount` in USD. |
| Average Recorded Trip Amount | Net recorded trip amount divided by total trips. |
| Median Trip Distance | Median distance in miles for nonnegative reported distances. |
| Median Trip Duration | Median duration in minutes for trips with a positive duration. |
| Median Trip Speed | Median per-trip speed in mph for trips with positive distance and positive duration. |
| Average Daily Trips | Trips divided by the number of calendar dates in scope. A weekday comparison or heatmap cell divides by the occurrences of that weekday within the selected dates. |
| Quality Flag Rate | Share of trips with at least one tracked quality condition. |
| Negative Transaction Rate | Share of trips with a negative fare or total amount. |

Quality conditions can overlap. **Missing Trip Attributes** covers records
with a missing passenger count, rate code, or store-and-forward value. In
the full January file, the 540,149 records that meet this condition are all
Flex Fare trips. The payment-type chart includes trip counts in its tooltips
to give the rates context. For example, January's Unknown category contains
one trip. See [Data Quality Rules](data_quality_rules.md) for the individual
flags and their scope.

## Full January refresh checks

- Executive Overview shows 3,475,204 trips, US$89,004,415.50 in net recorded
  trip amounts, and a median reported distance of 1.67 mi.
- At 18:00 on Demand Patterns, 267,951 pickups over 31 calendar dates yield
  about 8,644 daily pickups. The weekday and heatmap visuals use each
  weekday's own date count.
- Revenue & Quality shows a 19.41% quality flag rate, a 4.16% negative
  transaction rate, and 540,149 trips with missing attributes.

## Refresh the README screenshots

Refresh the full-month dataset, clear the filters to show all dates, and verify
the three report pages. Export the report from Power BI Desktop using
**File → Export → Export to PDF**. Render the three pages to PNG and crop each
image to the actual 16:9 report canvas, keeping the dark sidebar and light gray
report background flush with the image edges. Replace the matching files in
[`docs/Images`](Images) and verify that the values and labels remain readable
at README width.
