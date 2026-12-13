# SQL Analysis Guide

## Environment and source table
The supplied script uses T-SQL and begins with:
```sql
USE [Airline Delay];
SELECT * FROM Cleaned_flights$;
```
It expects a table named `Cleaned_flights$` in the `Airline Delay` database. The table appears to be the cleaned dataset used by the analysis.

## Analysis areas covered

### 1. Carrier comparisons
The script ranks the top five carriers by summed carrier-attributed delay counts and calculates each carrier's percentage of the total carrier-attributed delay count. A second query compares average delay measures by cause for the top carriers ordered by average carrier delay.

### 2. Airport comparisons
The script identifies the five airports with the highest average `arr_del15` value and compares average delay measures by cause across airports.

### 3. Monthly and yearly patterns
The queries:
- aggregate weather-attributed delay counts by airport and month;
- compare summed delay measures for July;
- aggregate delay causes by year;
- calculate delay percentage by year and month;
- rank months by total weather-attributed delay counts;
- identify month/year combinations with the largest number of delayed flights.

### 4. Carrier delay duration
A query compares carriers using average `carrier_delay`.

### 5. Operational performance
The script calculates total flights and delayed flights by carrier, cancellations by carrier, diversions by carrier, and the ten carrier-airport combinations with the highest delay percentage. The carrier-airport query excludes combinations with 20 or fewer flights.

### 6. Scenario-based cost estimate
The query calculates:
```sql
SUM(arr_delay) * 100 AS EstimatedCost
```
This assumes a cost of $100 for each unit represented by `arr_delay`. Confirm that `arr_delay` is measured in minutes and that the assumed rate is appropriate before describing this as a financial estimate.

### 7. Dominant delay cause
A common table expression compares summed delay measures by cause for each carrier, assigns the largest cause, and counts carriers by their assigned dominant cause.

### 8. Overall KPIs
The final queries calculate:
- total arriving flights;
- total flights delayed by 15 minutes or more;
- overall delay percentage.

## SQL techniques demonstrated
- `SELECT`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`
- Aggregate functions such as `SUM`, `AVG`, `COUNT`
- `ROUND`, `FORMAT`, `DATEFROMPARTS`, `NULLIF`
- Common table expressions (`WITH`)
- Window functions (`OVER`, `ROW_NUMBER`)
- `CASE` expressions
- Ranking and percentage calculations

## Validation points before publication
- Check whether `carrier_ct` and `arr_del15` represent counts with compatible aggregation levels.
- For delay percentages, use decimal arithmetic (for example, `100.0 * ...`) to avoid integer division.
- In the supplied final overall percentage query, `100*SUM(arr_del15)/SUM(arr_flights)` may perform integer arithmetic depending on the underlying data types. Consider `100.0 * SUM(arr_del15) / NULLIF(SUM(arr_flights), 0)`.
- `FORMAT` returns text. For chronological month sorting, group/order by the numeric `month` field and use the formatted month name only for display.
- The July query aggregates delay measures but does not itself compare July against every other month. Use the all-month aggregation to substantiate a claim that July is the highest.
- The query for the top carrier-airport combinations ranks delay percentage, not total number of delayed flights.
- `GREATEST` is used in the dominant-cause query. Confirm that the SQL Server version supports it; otherwise use an equivalent `CASE` expression.
