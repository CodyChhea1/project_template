# Predicting Census Tract Disability Rates from Socioeconomic Indicators

DS 3001 Semester Project, Group 9

## Project information

- **Project title:** Predicting Census Tract Disability Rates from Socioeconomic Indicators
- **Team members:** [Names]
- **Repository URL:** [URL of your fork]

## Overview

We predict the share of residents with a disability in each U.S. census tract from socioeconomic indicators in the 2019–2023 American Community Survey (ACS) 5-year estimates. We compare OLS, Ridge, and Random Forest models. Each model is fit with the five core predictors and with all nine, and evaluated on held-out counties.

## Repository structure

All files are in the main folder.

| File | Description |
|---|---|
| `README.md` | This file |
| `notebook.ipynb` | Full analysis: data cleaning, EDA, modeling, evaluation, and figures. It runs from top to bottom and reproduces every result in the report. |
| `final_report.docx` | Final report |
| `[data file name(s)].csv` | ACS tract-level data used by the notebook (see Data below) |

## Data

Source: U.S. Census Bureau, ACS 5-year estimates (2019–2023), census tract level, from [data.census.gov](https://data.census.gov).

Tables used:
- S1810: Disability characteristics (target)
- S0101: Age and sex
- S1701: Poverty status
- S1501: Educational attainment
- S2301: Employment status
- S2701: Health insurance coverage
- S1901: Income
- DP05: Demographic and housing estimates (race/ethnicity)

To download them again: on data.census.gov, search for each table ID, set Geography to "All Census Tracts within United States", choose the 2023 ACS 5-Year Estimates, and download the CSV. Save the `-Data.csv` files in the same folder as the notebook. The notebook merges them on `GEO_ID`.

## How to run

1. Clone the repository.
2. Install the requirements: `pip install pandas numpy scikit-learn matplotlib seaborn statsmodels`
3. Open `notebook.ipynb`, choose **Restart Kernel and Run All**.

Random Forest tuning takes a few minutes. Every random step uses `RANDOM_STATE = 42`, so the results are reproducible.

