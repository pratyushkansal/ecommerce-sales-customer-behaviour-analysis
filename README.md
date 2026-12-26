# E-Commerce Sales & Customer Behaviour Analysis using Python

## Project Overview

This project performs Exploratory Data Analysis (EDA) on the UCI Online Retail Dataset. The analysis studies sales performance, product demand, customer purchasing behaviour, country-wise revenue and sales trends.

The project follows a beginner-friendly Pandas, descriptive statistics and data visualisation workflow.

## Business Problem

An online retail company wants to understand:

- Which products generate the highest revenue?
- Which products have the highest quantity sold?
- Which countries contribute the most revenue?
- How sales change over time?
- What is the average order value?
- Which customers contribute the most revenue?
- What proportion of invoices are cancelled?
- Are there unusual transactions or outliers?
- Is there a relationship between unit price and quantity purchased?

## Dataset

- **Dataset:** Online Retail Dataset
- **Source:** UCI Machine Learning Repository
- **Source link:** https://archive.ics.uci.edu/dataset/352/online+retail
- **File:** `Online Retail.xlsx`

The dataset contains invoice number, product code, product description, quantity, invoice date, unit price, customer ID and country.

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## EDA Workflow

The notebook follows the workflow covered in the instructor's EDA and visualisation material:

1. Load the dataset using Pandas.
2. Inspect rows, columns and data types.
3. Study descriptive statistics.
4. Check missing values and duplicate rows.
5. Convert the invoice date to datetime format.
6. Identify cancelled invoices and invalid quantities/prices.
7. Create a documented cleaned analysis dataset.
8. Calculate revenue using `Quantity × UnitPrice`.
9. Analyse numerical distributions using histograms and box plots.
10. Analyse categorical-to-quantitative relationships using bar and count plots.
11. Analyse quantitative-to-quantitative relationships using scatter plots.
12. Study correlations using a correlation heatmap.
13. Analyse product, customer, country and time-based sales patterns.
14. Review outliers and prepare business observations.

## Cleaning Decisions

The original dataset is preserved separately. For the analysis copy:

- Exact duplicate rows are removed.
- Cancelled invoice lines are identified using invoice numbers beginning with `C`.
- Cancelled invoice lines are excluded from positive sales analysis.
- Rows with non-positive quantities are excluded.
- Rows with non-positive unit prices are excluded.
- Invalid invoice dates are excluded.
- Rows without a product description are excluded.
- Missing Customer ID values are retained for overall sales, product and country analysis.
- Missing Customer ID values are excluded only from customer-level analysis because a customer cannot be identified reliably.

## Visualisations

The notebook includes meaningful visualisations rather than charts created only to meet a count requirement:

- Histograms for revenue, quantity and unit price distributions
- Box plots for revenue, quantity and unit price outliers
- Bar charts for top products, countries and customers
- Count plots for weekday and hour-wise transaction patterns
- Monthly and weekly revenue trend charts
- Scatter plots for price-quantity and quantity-revenue relationships
- Correlation heatmap for numerical variables

Every chart includes a title, axis labels and a short interpretation area in the notebook.

## Project Files

```text
e-commerce-sales-analysis/
│
├── data/
│   └── Online Retail.xlsx
├── notebooks/
│   └── ecommerce_sales_customer_behaviour_analysis.ipynb
├── figures/
├── reports/
│   └── generated summary tables
├── outputs/
│   ├── Online_Retail_Cleaned.csv
│   ├── DATASET_REFERENCE.md
│   └── README.md
└── README.md
```

## How to Run

1. Open the notebook in Jupyter Notebook or JupyterLab.
2. Keep the dataset inside the `data` folder.
3. Run the notebook cells from top to bottom.
4. Review the printed tables, charts and generated CSV files.
5. Use only the actual generated results when writing the final report and presentation.

## Limitations

- Missing Customer ID values limit customer-level analysis.
- Revenue is calculated from quantity and unit price and does not include delivery charges, taxes or discounts unless they are present in the dataset.
- Correlation shows association, not causation.
- Outlier treatment is reported separately and is not automatically used to remove every extreme observation.

## Author

Student EDA Project
