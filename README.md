# Online Retail Sales Analysis

Exploratory data analysis of the **Online Retail II** dataset — a real-world UK-based e-commerce transaction log spanning December 2009 to April 2011. The project covers revenue trends, customer behavior, product performance, time-based sales patterns, and a deep dive into returns/data-quality issues.

## Dataset

- **Source:** [Online Retail II — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (also available on Kaggle)
- **Rows:** ~684,000 transactions
- **Columns:** Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country

> The raw CSV (`data/online_retail_II.csv`) is included in this repo for convenience. If it's ever removed, it can be re-downloaded from the source above.

## Project Workflow

### 1. Data Cleaning
- Split transactions into **sales** (`Quantity > 0`) and **returns** (`Quantity < 0`)
- Removed invalid rows (`Price <= 0`) from the sales set
- Converted `InvoiceDate` to proper datetime format
- Calculated `TotalPrice` = `Quantity × Price`

### 2. Revenue Analysis
- **Total revenue:** £13,368,236.80
- **Revenue by country:** United Kingdom accounts for ~85% of total revenue, followed by EIRE, Netherlands, Germany, and France

  ![Revenue by Country](images/revenue_by_country.png)

### 3. Customer Analysis
- Identified top 10 customers by total spend, ranging from ~£80K to ~£394K

  ![Top Customers by Spend](images/top_customers_by_spend.png)

### 4. Monthly Revenue Trend
- Revenue shows clear seasonality, peaking around **October–December** (holiday shopping season) each year

  ![Monthly Revenue Trend](images/monthly_revenue_trend.png)

### 5. Product Performance
- Compared top products by **quantity sold** vs. **revenue generated** — the two rankings differ, since high-volume items aren't always the highest earners (e.g., low-cost novelty items sell more units, while items like the Regency Cakestand earn more revenue per unit)

  ![Top Products: Quantity vs Revenue](images/top_products_quantity_vs_revenue.png)

### 6. Day-of-Week & Hour-of-Day Patterns
- Revenue is concentrated on weekdays (Tuesday and Thursday are strongest); Saturday shows almost no activity due to a data quirk (only one Saturday, Dec 5 2009, appears in the whole dataset)
- Sales activity peaks between **10 AM and 3 PM**

  ![Revenue by Day and Hour](images/revenue_by_day_and_hour.png)

### 7. Returns Analysis
- Overall return rate: **10.00%** of all units sold
- Returns data isn't purely customer returns — it also includes inventory write-offs (`missing`, `damages`, `given away`), unknown losses (`?`), and alternate sales channels (`ebay sales`), all logged the same way as returns
- After filtering out these non-return categories, the real top-returned products were identified

  ![Top Returned Products (Cleaned)](images/top_returned_products.png)

  ![Total Units: Sold vs Returned](images/total_units_sold_vs_returned.png)

**Notable finding:** *MEDIUM CERAMIC TOP STORAGE JAR* — a top-5 best-seller by quantity — showed an exact **100% return rate** (74,215 sold, 74,215 returned). Since organic customer returns essentially never match total sales to the unit, this is almost certainly a data-logging artifact (e.g., a bulk inventory correction or duplicate entry) rather than genuine product dissatisfaction. This highlights the importance of validating outliers instead of taking aggregate numbers at face value.

## Key Takeaways

- The business is heavily UK-concentrated, with strong holiday-season seasonality
- A small number of customers contribute disproportionately to revenue
- "Returns" in this dataset are a mix of genuine customer returns and operational/inventory adjustments — cleaning this distinction was essential for accurate analysis
- Best-seller ≠ best-revenue-generator — the two product rankings tell different stories

## Tools Used
- Python, pandas, matplotlib
- Jupyter Notebook (Google Colab)

## Files in this Repo
| File | Description |
|---|---|
| `notebooks/online_retail_sales_analysis.ipynb` | Full analysis notebook |
| `data/online_retail_II.csv` | Raw dataset |
| `images/*.png` | Exported chart visualizations |
