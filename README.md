# Mutual Fund Performance Analysis

## Project Overview
This data wrangling project analyzes 23,783 mutual fund records using Python to explore historical investment performance.

## Project Files
- [mutual_fund_analysis.qmd](mutual_fund_analysis.qmd): Quarto document
- [mutual_fund_analysis.ipynb](mutual_fund_analysis.ipynb): Jupyter notebook with all outputs and charts
- [MutualFunds.csv](MutualFunds.csv): original dataset
- [cleaned_mutual_funds.csv](cleaned_mutual_funds.csv): cleaned dataset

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
- Across all funds, expense ratios had a weak correlation with returns (-0.0764), but within each fund category lower-cost funds earned higher returns (all 52 categories negative, average about -0.35).
- 2019 had the highest average annual return of 19.36% during the analyzed period.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook, VS Code, and GitHub.

## How to Run
Install the required libraries and run all cells in `mutual_fund_analysis.ipynb` in sequential order, or render `mutual_fund_analysis.qmd` with Quarto.

## Data Source

The dataset used in this project is MutualFunds.csv,
containing 23,783 mutual fund records and 298 variables.
The original dataset is included in this repository
for reproducibility.

---

## Full Analysis

### Project Objective

For this project, I wanted to explore mutual fund data
and better understand how fund categories and investment
costs relate to historical returns.

I used Python to clean the dataset, organize the data,
and visualize the results.

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_csv("MutualFunds.csv", low_memory=False)

print("Dataset dimensions:", df.shape)
df.head()
```

### 1. Data Exploration

I started by looking at the size of the dataset,
the available columns, data types, and summary
statistics to understand what I was working with.

```python
# Examine the dataset structure
df.info()
```

```python
# Identify available variables
df.columns.tolist()
```

```python
# Examine numerical variables
df.describe().T
```

```python
print("Number of records:", df.shape[0])
print("Number of columns:", df.shape[1])
print("Unique fund symbols:", df["fund_symbol"].nunique())
print("Data types:")
print(df.dtypes.value_counts())
```

### 2. Data Quality Assessment

### Question 1: What data quality issues exist in the dataset?

Before analyzing the data, I checked for duplicates
and missing values.

```python
# Check duplicates and missing values
print("Duplicate rows:", df.duplicated().sum())

print("Duplicate fund symbols:",
      df["fund_symbol"].duplicated().sum())

print("Total missing values:",
      df.isna().sum().sum())

print("Missing data percentage:",
      round(df.isna().mean().mean() * 100, 2), "%")
```

```python
# Create a missing data summary
missing_summary = pd.DataFrame({
    "Missing Count": df.isna().sum(),
    "Missing Percentage": df.isna().mean() * 100
})

missing_summary = missing_summary.sort_values(
    "Missing Percentage",
    ascending=False
)

missing_summary.head(15)
```

```python
# Visualize the 15 columns with the most missing data
plt.figure(figsize=(12, 7))

sns.barplot(
    data=missing_summary.head(15).reset_index(),
    x="Missing Percentage",
    y="index",
    color="steelblue"
)

plt.title("Top 15 Variables with Missing Data")
plt.xlabel("Missing Values (%)")
plt.ylabel("Variable")
plt.xlim(0, 100)
plt.tight_layout()
plt.show()
```

### Findings

The dataset contains 23,783 records and 298 columns.
There are no duplicate rows or fund symbols, but
28.90% of the data is missing.

I noticed that older historical returns have a lot
of missing values. This could be because some funds
did not exist during those years.

Instead of dropping every row with missing data,
I decided to exclude rows only when they were missing 
values needed for a particular question.

### 3. Data Cleaning and Transformation

Since the dataset has 298 columns, I selected the
20 that were most useful for my analysis.

I cleaned the text columns, converted the dates,
checked the numerical data types, and converted
returns, expenses, and stock allocations into
percentages to make them easier to read.

```python
# Select historical return columns
years = [f"fund_return_{y}" for y in range(2010, 2021)]

# Select relevant financial variables
columns = [
    "fund_symbol",
    "fund_category",
    "fund_family",
    "returns_as_of_date",
    "fund_return_5years",
    "fund_annual_report_net_expense_ratio",
    "fund_stdev_5years",
    "morningstar_overall_rating",
    "asset_stocks"
] + years

# Create a separate dataset for analysis
clean_df = df[columns].copy()

print("Original dataset:", df.shape)
print("Selected dataset:", clean_df.shape)

clean_df.head()
```

```python
# Remove duplicate records
clean_df = clean_df.drop_duplicates()

# Standardize text columns
text_columns = [
    "fund_symbol",
    "fund_category",
    "fund_family"
]

for col in text_columns:
    clean_df[col] = clean_df[col].str.strip()

# Convert date column
clean_df["returns_as_of_date"] = pd.to_datetime(
    clean_df["returns_as_of_date"],
    errors="coerce"
)

# Convert financial variables to numeric format
for col in columns[4:]:
    clean_df[col] = pd.to_numeric(
        clean_df[col],
        errors="coerce"
    )

clean_df.info()
```

```python
# Convert decimal values into percentages
clean_df["return_pct"] = (
    clean_df["fund_return_5years"] * 100
)

clean_df["expense_pct"] = (
    clean_df["fund_annual_report_net_expense_ratio"] * 100
)

clean_df["stock_pct"] = (
    clean_df["asset_stocks"] * 100
)

clean_df[
    ["fund_symbol", "return_pct", "expense_pct", "stock_pct"]
].head(10)
```

```python
# Review missing information in selected variables
cleaning_summary = pd.DataFrame({
    "Missing Count": clean_df.isna().sum(),
    "Missing Percentage": clean_df.isna().mean() * 100
})

cleaning_summary.round(2)
```

```python
print("Cleaned dataset dimensions:", clean_df.shape)

print("Duplicate fund symbols:",
      clean_df["fund_symbol"].duplicated().sum())

print("Unique fund categories:",
      clean_df["fund_category"].nunique())

print("Valid five-year returns:",
      clean_df["return_pct"].count())

print("Valid expense ratios:",
      clean_df["expense_pct"].count())
```

### Data Cleaning Summary

After cleaning, the dataset has 23,783 records
and 23 columns across 119 fund categories.

There are 17,023 available five-year returns and
23,573 available expense ratios. I kept all the
original records so that I could use as much
available data as possible in each analysis.

### 4. Financial Analysis

### Question 2: Which mutual fund categories have the highest average five-year returns?

```python
category_performance = (
    clean_df.groupby("fund_category")["return_pct"]
    .agg(["mean", "count"])
)

top_categories = (
    category_performance[category_performance["count"] >= 100]
    .sort_values("mean", ascending=False)
    .head(10)
)

display(top_categories.round(2))

top_categories["mean"].sort_values().plot(
    kind="barh", figsize=(10, 5), color="steelblue"
)

plt.title("Top 10 Fund Categories by Five-Year Return")
plt.xlabel("Average Five-Year Return (%)")
plt.ylabel("Fund Category")
plt.tight_layout()
plt.show()
```

Technology funds had the highest average five-year
return at 23.10%, followed by Large Growth at 17.55%
and Mid-Cap Growth at 15.82%.

It was interesting to see that growth-oriented funds
were among the top performers. I only included
categories with at least 100 available returns
to make the comparison more meaningful.

### Question 3: Do funds with lower expense ratios generate higher returns?

```python
expense_data = clean_df[
    ["expense_pct", "return_pct"]
].dropna()

print("Valid observations:", len(expense_data))
print("Correlation:", expense_data.corr().iloc[0, 1].round(4))

plt.figure(figsize=(9, 5))

sns.regplot(
    data=expense_data,
    x="expense_pct",
    y="return_pct",
    scatter_kws={"alpha": 0.2},
    line_kws={"color": "red"},
    ci=None
)

plt.title("Expense Ratio vs. Five-Year Return")
plt.xlabel("Expense Ratio (%)")
plt.ylabel("Five-Year Return (%)")
plt.tight_layout()
plt.show()
```

```python
# Compare expense vs. return within each category
within = (
    clean_df.dropna(subset=["expense_pct", "return_pct"])
    .groupby("fund_category")
    .filter(lambda x: len(x) >= 100)
    .groupby("fund_category")
    .apply(lambda x: x["expense_pct"].corr(x["return_pct"]))
)

print("Categories analyzed:", len(within))
print("Average within-category correlation:", round(within.mean(), 3))
print("Share of categories with negative correlation:", (within < 0).mean())
```

I expected funds with lower expenses to have higher
returns. Across all funds, the correlation was very
weak at -0.0764.

However, this mixes very different types of funds.
For example, bond funds are cheap but earn less, while
stock funds cost more but earn more. When I compared
funds within the same category, all 52 categories had
a negative correlation, with an average of about -0.35.

This means that among similar funds, lower-cost funds
tended to earn higher returns.

### Question 4: How have mutual fund returns changed from 2010 to 2020?

```python
# Transform data from wide to long format
historical_data = clean_df.melt(
    id_vars="fund_symbol",
    value_vars=years,
    var_name="year",
    value_name="annual_return"
).dropna()

historical_data["year"] = (
    historical_data["year"].str[-4:].astype(int)
)

historical_data["annual_return"] *= 100

annual_performance = (
    historical_data.groupby("year")["annual_return"]
    .mean()
)

display(annual_performance.round(2))

annual_performance.plot(
    figsize=(10, 5),
    marker="o",
    color="steelblue"
)

plt.axhline(0, color="gray", linestyle="--")
plt.title("Average Mutual Fund Returns: 2010–2020")
plt.xlabel("Year")
plt.ylabel("Average Annual Return (%)")
plt.xticks(range(2010, 2021), rotation=45)
plt.tight_layout()
plt.show()
```

Looking at returns from 2010 to 2020, the best year
was 2019 with an average return of 19.36%, while
2018 had the lowest average return of -6.34%.

One thing to keep in mind is that the number of
funds with available returns changes each year,
which could affect the comparison.

### 5. Conclusion

This project helped me better understand mutual fund
performance while applying the data wrangling
techniques covered in class.

I found that growth-oriented funds generally had
higher historical returns, and that lower expense
ratios were linked to higher returns when comparing
funds within the same category.

The biggest challenge was working with missing data,
especially for older historical returns. Cleaning
and reshaping the dataset made it much easier to
analyze and compare the results.

With more complete and recent data, I would be
interested in exploring how risk and asset allocation
also affect fund performance.

```python
clean_df.to_csv("cleaned_mutual_funds.csv", index=False)
```
