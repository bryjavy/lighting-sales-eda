# Lighting Sales Exploratory Analysis

## Project overview
A cleaning and exploratory analysis of over a million lighting sales transactions from an Australian supplier. Sales values are extremely skewed, so the project shows how outliers change the picture by running each analysis with and without them.

Built for BUSA8000 Techniques in Business Analytics (Master of Business Analytics, Macquarie University). Individual work.

## Tools and stack
Python (pandas, NumPy, Matplotlib). The data has 10 fields, including sales date, customer district, item type, light source and salesperson.

## Key results
- The raw file held 1,037,205 transactions. After dropping rows with missing values, 940,417 rows remained.
- Sales skewness fell from 73.6 to 0.38 after a log transformation with outliers kept. With outliers removed it fell from 1.79 to -0.69.
- Five visualisations compare results with and without outliers. They cover total sales per year, top salespeople, sales distribution and average sales by customer district.

## How to navigate
- `lighting_sales_eda.ipynb` runs from loading and cleaning through skewness treatment and the five visualisations.

## Limits
The notebook shows how outliers affect each view but does not state a single business conclusion. A next step is to investigate whether the largest transactions are genuine bulk orders or data errors.

## Data
The sales file is large and supplied by the unit, so it is not included.
