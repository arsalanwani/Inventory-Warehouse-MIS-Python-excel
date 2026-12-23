# Inventory & Warehouse MIS — Python + Advanced Excel

Inventory and warehouse operations analysis project. Python (Pandas) is used for
data cleaning and calculations, and Advanced Excel for PivotTables, KPI cards,
slicers and the dashboard.

![Inventory and Warehouse MIS Dashboard](Excel-Dashboard/warehouse_mis_dashboard.png)

## Data Source

Kaggle Logistics Warehouse Dataset by ziya07 (3,204 records, 2024).
The original Kaggle data is clean. Errors were introduced on purpose into
`Raw_Data/Warehouse_Raw_Messy.csv` for Python data-cleaning practice
(missing values, duplicates, inconsistent categories, text numbers,
currency symbols, mixed date formats and outliers).
Every introduced error is documented in `Documentation/Warehouse_Cleaning_Log.xlsx`.

## What I Did

### 1. Python — Data Cleaning (`PYTHON/Warehouse_Cleaning.ipynb`)
- Inspected the messy data: shape, data types and missing values per column
- Removed blank rows and duplicate records (3,244 → 3,204 rows)
- Cleaned text columns: trimmed spaces, fixed category/zone spellings and cases
- Converted text numbers and currency values to numeric, fixed negative
  stock/stockout values and a 99,999 outlier
- Standardised mixed date formats into proper dates
- Filled remaining missing values so the final data has 0 missing and 0 duplicates
- Added calculated columns: stock value, days of stock, stock status
  (Below Reorder / OK) and reorder quantity
- Grouped analysis by category and zone, plus two checking charts
  (`Documentation/stock_level_distribution.png`,
  `Documentation/total_stock_by_category.png`)
- Exported the cleaned data to Excel (`Excel-Dashboard/Warehouse_Cleaned.xlsx`)
  with Cleaned_Data, Reorder_Alert and Summary_Category sheets

### 2. Advanced Excel — PivotTables and Dashboard
- Created an Excel Table (`WarehouseData`) on the cleaned data
- Built 5 real, editable PivotTables with PivotCharts on the `Pivot_Table` sheet:
  Total Stock by Category, Stock Value by Category, Total Stock by Zone,
  Below Reorder Items by Category and Stockouts by Category
- Built a one-page `Dashboard` sheet with 8 KPI cards, Category and Zone
  slicers connected to all PivotTables, and 4 PivotCharts
- All chart axes start from 0 so the bars show the true scale

## Key Results

| KPI | Value |
|---|---|
| Total Items | 3,204 |
| Total Stock | 844,615 |
| Total Stock Value | ₹89,594,818 |
| Below Reorder Items | 236 |
| Avg Fulfilment Rate | 84.94% |
| Total Stockouts | 14,758 |
| Reorder Qty Needed | 35,195 |
| Top Category | Pharma |

## Insights

- **Pharma** holds the highest stock (183,591 units) and the highest stock
  value (₹19,714,676), so it ties up the most working capital.
- **Zone D** stores the most stock (223,215 units), ahead of Zones A, C and B.
- **236 items** are at or below their reorder point and need a combined
  reorder quantity of **35,195 units**; Automotive has the most such items (51).
- **Automotive** also recorded the most stockouts last month (3,077 of 14,758),
  so its reorder planning needs the most attention.
- Average order fulfilment is **84.94%**, leaving clear room to improve
  availability for the below-reorder items.

## Tools Used

- Python (Pandas) in a Jupyter notebook
- Microsoft Excel: Tables, PivotTables, PivotCharts, slicers, KPI cards

## Project Structure

```
Raw_Data/          Warehouse_Raw_Messy.csv (messy data for cleaning practice)
PYTHON/            Warehouse_Cleaning.ipynb (cleaning + analysis)
Excel-Dashboard/   Warehouse_Cleaned.xlsx (Python export) and dashboard image
Documentation/     Cleaning log and Python checking charts
```

## Project Status

Complete — Python cleaning, analysis and Excel export done; Excel PivotTables,
slicers and one-page dashboard built and verified against the Python totals.
