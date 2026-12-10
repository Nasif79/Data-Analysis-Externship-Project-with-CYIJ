# CIYJ Data Analysis Externship

This repository contains my work from a structured data analysis externship using the CIYJ juvenile justice facility dataset. The program is project-based. Each project builds on the last, from understanding the raw data to running statistical analyses.

## What This Project Covers

- **Data exploration:** Mapped the five CIYJ files and identified related variables across them.
- **Data pipeline:** Loaded multiple Excel files, reshaped the Outcome Measures data from long to wide format with `pivot_table()`, and merged everything on `RespondentId` and `CollectionPeriod` into one clean dataset.
- **Exploratory data analysis (EDA):** Used `value_counts()`, `nunique()`, and `describe()` to understand distributions, spot skewed variables, and check data quality.
- **Regression analysis:** Built a linear regression with `statsmodels.OLS()` to examine whether staff sanctions are related to assault rates on staff.

## Key Variables

- **Staff sanctions:** The number of staff sanctions related to youth in the last six months (a right-skewed count variable).
- **Assaults on staff:** Assaults on staff per 100 person-days (Safety 12 in Outcome Measures).

## Tools Used

- Python
- pandas
- statsmodels
- Google Colab

## Repository Structure

- `merged_dataset.csv`: the cleaned, merged dataset
- Notebooks for the data pipeline, EDA, and regression analysis

## Skills Demonstrated

Data cleaning, reshaping and merging, exploratory analysis, statistical modeling, and interpreting results.
