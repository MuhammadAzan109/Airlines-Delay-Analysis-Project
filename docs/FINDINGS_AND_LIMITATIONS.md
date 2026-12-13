# Findings Framework and Limitations

## What the supplied files establish
The SQL script is designed to investigate carrier, airport, monthly and yearly differences in flight delays. It includes queries for delay causes, delay percentages, cancellations, diversions, carrier-airport combinations and a scenario-based cost calculation.

The Power BI report contains sections named Navigation page, KPI's, Performance and Delay Cause, Key Contributors, and Time Series Analysis.

The Python notebook performs missing-value inspection and median imputation for selected numeric fields, duplicate inspection, visual outlier inspection, Z-score calculation, outlier counts and row filtering.

## Results not asserted in this documentation
The SQL file contains queries, not their returned result tables. The notebook's visible code cells do not provide a verified final results summary. Therefore, this documentation does not state which carrier or airport is worst, which month has the highest delay percentage, or any numeric KPI. Populate those claims only after running the queries against the actual cleaned dataset and validating the dashboard.

## Limitations to disclose
1. **Data provenance:** the supplied files do not include a complete source citation, dataset release/version or date range. Add these details from the dataset's original source.
2. **Missing values:** median imputation can affect distributions and relationships.
3. **Outlier handling:** a row is excluded if any selected numeric field has an absolute Z-score of 3 or more. This may remove legitimate high-impact events.
4. **Delay units:** confirm the units of all delay fields from the dataset documentation.
5. **Cost assumption:** the $100 multiplier is an illustrative assumption, not a validated economic cost model.
6. **Aggregation:** averages and totals answer different questions. State the denominator and aggregation level for each comparison.
7. **Dashboard validation:** inspect the Power BI visuals, filters, calculations and data model before publishing numerical conclusions.

## Add your verified results here
After running the project, add a concise results section with:
- reporting period and number of records;
- total arriving flights;
- total flights delayed by 15 minutes or more;
- overall delay percentage;
- leading delay cause by total delay measure;
- carrier and airport comparisons;
- month/year trend observations;
- cancellations and diversions;
- any important caveats.
