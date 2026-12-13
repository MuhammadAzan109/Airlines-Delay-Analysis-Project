# Reproducibility and Setup

## Suggested repository layout
```text
Airline-Delay-Analysis/
├── README.md
├── notebooks/
│   └── Airline_Delay_Data_Cleaning.ipynb
├── sql/
│   └── AIRLINE_DELAYS_QUERIES.sql
├── dashboard/
│   └── Airline_Delay_Dashboard.pbix
├── data/
│   └── README.md
├── screenshots/
└── docs/
    ├── DATA_DICTIONARY.md
    ├── DATA_CLEANING_METHODOLOGY.md
    ├── SQL_ANALYSIS_GUIDE.md
    ├── POWER_BI_DASHBOARD_GUIDE.md
    ├── FINDINGS_AND_LIMITATIONS.md
    └── REPRODUCIBILITY.md
```

## Python environment
Install the notebook dependencies:
```bash
pip install pandas numpy matplotlib scipy seaborn jupyter
```

A matching `requirements.txt` can contain:
```text
pandas
numpy
matplotlib
scipy
seaborn
jupyter
```

## Run the notebook
1. Place the source CSV in the agreed `data/` folder.
2. Update the notebook's hard-coded Windows path to a relative path that matches the repository.
3. Start Jupyter:
   ```bash
   jupyter notebook
   ```
4. Open `notebooks/Airline_Delay_Data_Cleaning.ipynb`.
5. Run the cells in order and review the outputs.
6. If the cleaned dataframe is required by SQL Server, add and document an explicit export/import step. The supplied notebook does not currently export `df_no_outliers`.

## Run the SQL analysis
1. Install or access Microsoft SQL Server and a SQL client such as SQL Server Management Studio.
2. Create or select the database `Airline Delay`.
3. Import the cleaned data into a table named `Cleaned_flights$`, or update the script to match your actual table name.
4. Open `sql/AIRLINE_DELAYS_QUERIES.sql`.
5. Execute the queries and validate the output for each question.

## Open the Power BI report
1. Open `dashboard/Airline_Delay_Dashboard.pbix` in Power BI Desktop.
2. If prompted, configure the correct data source and credentials.
3. Refresh the model and check for errors.
4. Verify the report pages, measures and filters.
5. Export screenshots for the repository README.

## Data and licensing
The uploaded files do not establish the dataset's redistribution licence. Before committing the raw CSV or a PBIX containing imported data to a public GitHub repository, verify that the dataset licence permits redistribution. If not, provide the original dataset source and instructions for obtaining it rather than including the data.

## Portability checklist
- [ ] Replace the local Windows path in the notebook.
- [ ] Keep only one of the two identical notebook copies.
- [ ] Confirm the cleaned dataset table name in SQL Server.
- [ ] Verify SQL Server compatibility for all functions used.
- [ ] Confirm delay units and source dataset period.
- [ ] Validate Power BI data connections and measures.
- [ ] Add genuine dashboard screenshots.
- [ ] Add verified numerical findings to the README.
