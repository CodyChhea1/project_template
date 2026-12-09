# Predicting Census Tract Disability Rates from Socioeconomic Indicators

DS 3001 Semester Project, Group 9

## Project information

- **Project title:** Predicting Census Tract Disability Rates from Socioeconomic Indicators
- **Team members:** Ayesha Habib, Cody Chhea, Leyton Allen, Roshan Mahesh 
- **Repository URL:** https://github.com/CodyChhea1/project_template.git

## Overview

We predict the share of residents with a disability in each U.S. census tract from socioeconomic indicators in the 2019–2023 American Community Survey (ACS) 5-year estimates. We compare OLS, Ridge, and Random Forest models. Each model is fit with the five core predictors and with all nine, and evaluated on held-out counties.

## Repository structure
```text
.
├── README.md
├── notebook.ipynb
├── final_report.docx
└── data/
    ├── README.md
    ├── disability_S1810.csv
    ├── age_S0101.csv
    ├── poverty_S1701.csv
    ├── education_S1501.csv
    ├── employment_S2301.csv
    ├── health_insurance_S2701.csv
    ├── income_S1901.csv
    └── race_ethnicity_DP05.csv
```
    
| File | Description |
|---|---|
| `README.md` | This file |
| `notebook.ipynb` | Full analysis: data cleaning, EDA, modeling, evaluation, and figures. It runs from top to bottom and reproduces every result in the report. |
| `final_report.docx` | Final report |
| `data` | ACS tract-level data used by the notebook (see Data below) |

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

## How to run
- The notebook.ipynb file should show all the outputs 
- If that doesn't work, this Google colab link should work, https://colab.research.google.com/drive/1URfA-m6hbFoFRVGZe6NQ1BQe0387PRJr. The first cell downloads the datasets for the user, so you don't have to download any datasets before opening. 
