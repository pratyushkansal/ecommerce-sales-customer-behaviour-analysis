# Dataset Reference and Cleaning Notes

## Dataset

- **Source:** UCI Online Retail Dataset
- **Source page:** https://archive.ics.uci.edu/dataset/352/online+retail
- **Original file:** `Online Retail.xlsx`
- **Original rows:** 541,909
- **Cleaned rows:** 524,878

## Column-name standardisation

The official UCI column names were kept conceptually unchanged, but three names were made easier to read in the notebook:

- `InvoiceNo` → `Invoice`
- `StockCode` → `ProductCode`
- `CustomerID` → `Customer ID`

## Cleaning decisions

The original dataset was preserved separately. The cleaned analysis file was created by:

1. Converting `InvoiceDate` to datetime.
2. Removing exact duplicate rows.
3. Identifying cancelled invoices where `Invoice` starts with `C`.
4. Excluding cancelled invoice lines from sales analysis.
5. Excluding rows where `Quantity <= 0`.
6. Excluding rows where `UnitPrice <= 0`.
7. Excluding rows with invalid dates.
8. Excluding rows with missing product descriptions.
9. Retaining missing `Customer ID` values for product, country and sales analysis. These rows are not used for customer-level analysis.

## Derived columns

- `Revenue = Quantity × UnitPrice`
- `Month` from `InvoiceDate`
- `Weekday` from `InvoiceDate`
- `Hour` from `InvoiceDate`

## Important checks

- Unique orders in cleaned data: 19,962
- Unique customers with an ID: 4,338
- Missing Customer ID rows retained: 132,186
- Date range in cleaned data: 2010-12-01 to 2011-12-09

The cleaning follows the instructor's basic Pandas workflow: inspect, identify data-quality issues, document the decision, and then create an analysis copy.
