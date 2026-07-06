# E-Commerce Sales Dashboard (Excel)

## Project Overview

This project is an **Interactive Sales Dashboard** built entirely in Microsoft Excel, using a real-world e-commerce dataset with **805,620 transaction records**. The dashboard provides actionable insights into revenue trends, customer behavior, and country-wise performance.

The goal was to demonstrate proficiency in handling **large datasets**, performing **data cleaning**, and building **professional visualizations** – all within Excel.

---

## Key Features

| Feature | Description |
|---------|-------------|
| **KPI Cards** | Total Revenue (£17.7M), Total Orders (805K), Average Order Value (£22.02), Unique Customers (5,881) |
| **Monthly Revenue Trend** | Line chart showing revenue patterns from Dec 2009 to Oct 2011 |
| **Top 10 Countries** | Bar chart highlighting the highest revenue-generating countries |
| **Interactive Slicers** | Dynamic filters for Year and Country (drill-down capability) |
| **Dynamic Updates** | All charts and KPIs update instantly when filters (slicers) are applied |

---

## Dataset

- **Source:** [Online Retail II UCI](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci) (Kaggle)
- **Time Period:** December 2009 – October 2011
- **Rows:** 1,067,371 → **805,620 after cleaning**
- **Columns:** Invoice, StockCode, Description, Quantity, Price, Date, Customer ID, Country

**Cleaning Steps Applied:**
1. Filtered out cancellations (Invoice numbers starting with 'C')
2. Removed rows with blank Customer IDs
3. Converted data types (Text → Date, Number, Decimal)
4. Added `TotalRevenue` column using Power Query: `= Quantity * Price`

---

## Excel Skills Demonstrated

| Skill | How It Was Used |
|-------|-----------------|
| **Power Query** | Data import, cleaning, filtering, and column creation |
| **Data Model** | Handled 800k+ rows without performance issues |
| **PivotTables** | Created summary tables for KPIs, monthly trends, and country analysis |
| **PivotCharts** | Built dynamic line and bar charts from PivotTables |
| **GETPIVOTDATA** | Used for KPI cards to pull live data from PivotTables |
| **Slicers** | Added interactive filters connected to multiple PivotTables |
| **PivotTable Features** | Used Value Field Settings → Distinct Count for unique customers |
| **Dashboard Design** | Arranged KPI cards, charts, and slicers in a professional layout |

---

## Key Insights

| Insight | Finding |
|---------|---------|
| **Dominant Market** | United Kingdom accounts for **83%** of total revenue (£14.7M out of £17.7M) |
| **Peak Season** | **November 2010** had the highest monthly revenue (£1.17M) |
| **Growth Trend** | Revenue increased steadily from 2010 to 2011 |
| **Top 5 Countries** | UK, EIRE, Netherlands, Germany, France – contribute over 90% of revenue |
| **Customer Base** | 5,881 unique customers generated 805,620 orders |

---

## How to Use This Dashboard

1. **Download the Excel file** from this repository.
2. Open the file – you'll see only the **DASHBOARD** sheet (backend sheets are hidden for a clean user experience).
3. If prompted, click **"Enable Content"** to activate the data connections.
4. Use the **Year** and **Country** slicers at the bottom to filter data.
5. All charts and KPI cards will update automatically.
6. To view the underlying data, unhide sheets (Right-click any sheet → Unhide).

---

## Dashboard Preview

![Dashboard Preview](dashboard_preview.png)

---

## Tools & Technologies

- **Microsoft Excel** (Power Query, PivotTables, Data Model)
- **Kaggle** (Dataset source)
- **GitHub** (Portfolio hosting)

---

## About the Author

This project was completed as part of a hands-on data analytics portfolio. It showcases end-to-end Excel skills – from raw data to an interactive business dashboard.

**Connect with me:**
- LinkedIn: [Vaishnavi Borse](https://www.linkedin.com/in/vaishnavi-borse-13v06n13b)
- GitHub: [Vaishnavi-Borse](https://github.com/Vaishnavi-Borse/)

---

## License

This project uses the **Online Retail II UCI** dataset, which is publicly available on Kaggle. 

---

**⭐ If you found this project useful, please star the repository!**
