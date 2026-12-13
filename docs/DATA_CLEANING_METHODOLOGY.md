# Data Cleaning Methodology

## Notebook
The supplied notebook is titled `Airline Delay Data Cleaning.ipynb`. A second uploaded copy, `Airline Delay Data Cleaning (1).ipynb`, contains the same 14 cells and the same workflow. Keep one clearly named copy in the repository to avoid duplication.

## Libraries Used
- `pandas` for loading and manipulating tabular data
- `numpy` for numerical operations
- `matplotlib.pyplot` and `seaborn` for visual inspection
- `scipy.stats` for Z-score calculations

## Workflow in the Notebook

### 1. Load the source CSV
The notebook reads `Airline_Delay_Cause.csv` with pandas `read_csv`, using the Python parser engine and `on_bad_lines='warn'`.

The original notebook uses a machine-specific Windows path:
`C:\\Users\\lenovo\\Desktop\\Airlines_Dataset\\Airline_Delay_Cause.csv`

For portability, replace this with a relative path, for example:
```python
from pathlib import Path
data_path = Path("../data/Airline_Delay_Cause.csv")
df = pd.read_csv(data_path, on_bad_lines="warn", engine="python")
```
Adjust the relative path to match the final repository layout.

### 2. Inspect the data
The notebook:
- previews the dataset with `head()`;
- checks column data types with `dtypes`;
- counts missing values with `isnull().sum()`;
- calculates descriptive statistics with `describe().T`.

### 3. Impute selected numeric missing values
The notebook defines a list of numeric flight and delay columns and fills missing values in each listed column with that column's median.

This is a simple median-imputation strategy. It can reduce the influence of extreme values compared with mean imputation, but it may also change distributions. Record the number of missing values before and after imputation when reporting the results.

### 4. Inspect duplicates
The notebook checks duplicate rows using `duplicated()` and displays rows marked as duplicates with `duplicated(keep=False)`. It does not drop duplicates in the supplied code.

### 5. Inspect potential outliers
For each selected numeric column, the notebook draws a boxplot with a stripplot overlay. This provides a visual way to inspect extreme observations.

### 6. Calculate Z-scores
The notebook calculates Z-scores for the selected numeric columns using `scipy.stats.zscore`, with `nan_policy='omit'`, and stores the resulting scores in a separate dataframe.

### 7. Count and filter outliers
The notebook uses an absolute Z-score threshold of 3 to count potential outliers. It then creates `df_no_outliers` by retaining rows for which every selected numeric column has an absolute Z-score below 3.

**Important:** this is a row-wise filter across all listed columns. A row is removed if it is flagged in any one of those columns. This may remove valid but unusual operational events. Outliers in flight operations are not automatically errors; investigate them before exclusion.

## Methodological Cautions
- Median imputation should be justified for each field; missingness may have a meaningful operational cause.
- Z-score filtering assumes a distribution where standard-deviation distance is informative. Highly skewed count and delay variables may not meet that assumption.
- The notebook creates `df_no_outliers` in memory but does not show an export step that saves the cleaned dataframe to a CSV file.
- The notebook does not show a final validation report comparing row counts, missing values, duplicates and distributions before and after cleaning.
- The supplied notebook contains a local file path that must be changed before another person can run it.
