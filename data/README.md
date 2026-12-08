# Project data

All data used in this project is public and is included in this folder.

## Source

- **Provider:** U.S. Census Bureau, American Community Survey (ACS)
- **Dataset:** 2019–2023 ACS 5-Year Estimates, census tract level, all U.S. tracts
- **Source URL:** https://data.census.gov
- **Accessed:** November 2026, downloaded as CSV from data.census.gov

## Files

| File | Census table | Used for |
|---|---|---|
| `disability_S1810.csv` | S1810: Disability Characteristics | Target: % of residents with a disability |
| `age_S0101.csv` | S0101: Age and Sex | % aged 65 and over |
| `poverty_S1701.csv` | S1701: Poverty Status in the Past 12 Months | % below the poverty line |
| `education_S1501.csv` | S1501: Educational Attainment | % with a bachelor's degree or higher |
| `employment_S2301.csv` | S2301: Employment Status | Labor force participation rate |
| `health_insurance_S2701.csv` | S2701: Health Insurance Coverage | % uninsured |
| `income_S1901.csv` | S1901: Income in the Past 12 Months | Median household income (log-transformed) |
| `race_ethnicity_DP05.csv` | DP05: Demographic and Housing Estimates | % Hispanic, % non-Hispanic Black, % non-Hispanic Asian |

Each file is the `-Data.csv` export from data.census.gov, renamed to describe its contents. Every row is a census tract, identified by `GEO_ID`.

## Recreating the data

1. Go to https://data.census.gov and search for a table ID (for example, S1810).
2. Set Geography to **Census Tract > All Census Tracts within United States**.
3. Choose the **2023 ACS 5-Year Estimates** and download the table as CSV.
4. Rename the `ACSST5Y2023.<table>-Data.csv` file to match the names above, and place it in this folder.
5. Repeat for all eight tables.

The notebook merges the eight files on `GEO_ID` and does all the cleaning. It converts unpublished values to missing, and drops tracts with fewer than 100 residents, tracts with missing values, and Puerto Rico.
