# Airline Delay Analysis: Data Cleaning, SQL Analysis & Power BI Dashboard

## Project Overview
This project analyses airline arrival delays, delay causes, cancellations and diversions across carriers, airports, months and years. It combines Python-based data preparation, SQL Server analysis and an interactive Power BI dashboard.

The supplied project files show three main stages:
1. **Data cleaning (Python):** inspect data types and missing values, calculate descriptive statistics, impute selected numeric missing values with medians, inspect duplicates and identify statistical outliers using Z-scores.
2. **Exploratory analysis (SQL Server):** aggregate flight and delay measures, compare carriers and airports, examine monthly/yearly patterns, and estimate delay-related costs under an explicitly stated assumption.
3. **Reporting (Power BI):** present the analysis in report sections named Navigation page, KPI's, Performance and Delay Cause, Key Contributors, and Time Series Analysis.

## Repository Contents
```text
Airline-Delay-Analysis/
├── README.md
├── notebooks/
│   └── Airline_Delay_Data_Cleaning.ipynb
├── sql/
│   └── AIRLINE_DELAYS_QUERIES.sql
├── dashboard/
│   └── Airline_Delay_Dashboard.pbix
└── docs/
    ├── DATA_DICTIONARY.md
    ├── DATA_CLEANING_METHODOLOGY.md
    ├── SQL_ANALYSIS_GUIDE.md
    ├── POWER_BI_DASHBOARD_GUIDE.md
    ├── FINDINGS_AND_LIMITATIONS.md
    └── REPRODUCIBILITY.md
```

## Technologies
- Python
- pandas and NumPy
- SciPy
- Matplotlib and Seaborn
- Jupyter Notebook
- Microsoft SQL Server / T-SQL
- Microsoft Power BI

## Main Analytical Questions
- Which carriers contribute the greatest number of carrier-attributed delays?
- Which airports have the highest average number of flights delayed by at least 15 minutes?
- How do delay causes vary by carrier and airport?
- How do delay causes and delay percentages change over time?
- Which months show the largest weather-related delay counts?
- Which carrier-airport combinations have the highest delay percentages?
- How many flights are cancelled or diverted?
- What is the estimated delay cost if each minute is assumed to cost $100?

## Important Interpretation Note
The $100-per-minute cost is a scenario assumption in the SQL query, not a verified industry cost estimate. The supplied SQL also uses average delay measures and aggregate counts in different analyses; read each metric definition carefully before comparing results.

## Getting Started
See [Reproducibility](docs/REPRODUCIBILITY.md) for setup instructions, [Data Cleaning Methodology](docs/DATA_CLEANING_METHODOLOGY.md) for the Python workflow, and [SQL Analysis Guide](docs/SQL_ANALYSIS_GUIDE.md) for the analytical queries.

## Author
**Muhammad Azan**  
Data Science | Data Analytics | SQL | Python | Power BI

[GitHub Profile](https://github.com/MuhammadAzan109)
