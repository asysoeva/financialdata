# Mutual Fund Performance Analysis

## Project Overview
This data wrangling project analyzes 23,783 mutual fund records using Python to explore historical investment performance.

## Research Questions
1. What data quality issues exist in the dataset?
2. Which mutual fund categories have the highest five-year returns?
3. Do funds with lower expense ratios generate higher returns?
4. How have mutual fund returns changed from 2010 to 2020?

## Data Wrangling Techniques
- Missing value and duplicate detection
- Data cleaning and transformation
- Data type conversion
- Feature engineering
- Filtering and aggregation
- Wide-to-long data transformation
- Data visualization

## Key Findings
- 28.90% of the original data was missing.
- Technology funds had the highest average five-year return of 23.10%.
- Expense ratios had a weak negative correlation with returns (-0.0764).
- 2019 had the highest average annual return of 19.36% during the analyzed period.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook, VS Code, and GitHub.

## How to Run
Install the required libraries and run all cells in `mutual_fund_analysis.ipynb` in sequential order.

## Data Source

The dataset used in this project is MutualFunds.csv,
containing 23,783 mutual fund records and 298 variables.
The original dataset is included in this repository
for reproducibility.