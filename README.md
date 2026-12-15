# 📊 SuperStores Sales Dashboard (Power BI)

An interactive Power BI dashboard that analyzes sales, profit, orders, and shipping performance for a retail superstore across the US, with a 15-day sales forecast.

## 🎯 Project Objective

To give business stakeholders a single view of how the store is performing, answering questions such as:

- Which regions, states, categories, and segments drive the most sales and profit?
- How do sales and profit trend month over month and year over year (2019 vs 2020)?
- Which shipping modes and payment methods do customers prefer?
- What are sales likely to look like over the next 15 days?

## 🖼️ Dashboard Preview

### Page 1: Sales Overview
<img width="1030" height="581" alt="Screenshot 2026-12-15 202541" src="https://github.com/user-attachments/assets/e719c204-ceac-4777-9b33-da4c268166b1" />

### Page 2: 15-Day Sales Forecast
<img width="1031" height="581" alt="Screenshot 2026-12-15 202522" src="https://github.com/user-attachments/assets/4979d624-d91a-41c8-8de7-0b5c7590e3f1" />

## 📈 Key Metrics

| Metric | Value |
|---|---|
| Total Profit | 175.26K |
| Total Sales | 1.57M |
| Total Orders | 22K |
| Avg. Ship Days | 3.93 |

## 🔍 Key Insights

- **Profitability:** The store earned 175.26K profit on 1.57M sales, a margin of about 11%, with an average order value of roughly $71 across 22K orders.
- **Segments:** Consumer drives nearly half of sales (48%), followed by Corporate (33%) and Home Office (19%), so there is room to grow the business segments through bulk offers.
- **Regions:** West (33%) and East (29%) together generate about 62% of sales, while South is the weakest at 16% and worth investigating.
- **Categories:** Office Supplies leads (0.64M), followed by Technology (0.47M) and Furniture (0.45M), with the last two fairly close.
- **Sub-categories:** Phones (197K), Chairs (182K), and Binders (175K) are the top performers, with revenue spread evenly across them rather than dominated by one product.
- **Geography:** California alone contributes about 22% of sales, and with New York accounts for roughly a third, which is a concentration risk. Texas, Washington, and Pennsylvania follow.
- **Shipping:** Standard Class dominates by a wide margin, showing customers prefer the cheapest option over speed. Same Day is the least used, and average delivery takes 3.93 days.
- **Payments:** Cash on Delivery is the most common mode (43%), followed by Online (35%) and Cards (22%). The high COD share may mean slower cash collection and higher return risk.
- **Seasonality:** Sales and profit rise sharply in the second half of the year, peaking in Q4 in both years, and 2020 outperforms 2019 in most months.
- **Forecast:** Daily sales are highly volatile (near 0 to about 12K), so the 15-day forecast shows a general level with a wide confidence band rather than precise daily values.

## 🛠️ Tools & Technologies

- **Power BI Desktop** for data modeling and visualization
- **Power Query** for data cleaning and transformation
- **DAX** for calculated measures
- **Power BI Analytics (Forecast)** for the 15-day sales forecast

## 📑 Dashboard Features

- Region slicer (Central, East, South, West) to filter the whole page
- KPI cards for Profit, Sales, Orders, and Ship Days
- Donut charts for Segment, Region, and Payment Mode
- Monthly Profit and Sales area charts with year-over-year comparison
- Sales by Ship Mode, Category, and Sub-Category bar charts
- Map visual showing profit and sales by state
- Forecast page with a 15-day sales projection and a state-wise sales ranking

## 🧮 Sample DAX Measures

```DAX
Total Sales = SUM(Orders[Sales])
Total Profit = SUM(Orders[Profit])
Total Orders = DISTINCTCOUNT(Orders[Order ID])
AvgDelivery = DATEDIFF('SuperStore_Sales'[Order Date], 'SuperStore_Sales'[Ship Date],DAY)
Salesforecast = SUMMARIZE('SuperStore_Sales' , 'SuperStore_Sales'[Order Date ], "Total Sales" , SUM(SuperStore _Sales[Sales]))
```
## 🧹 Data Preparation

- **[e.g. Removed duplicates and null values]**
- **[e.g. Created Order Month and Year columns from Order Date]**
- **[e.g. Created a Date table for time intelligence]**
- **[e.g. Added the Payment Mode column / any derived fields]**

## 📂 Repository Structure

```
├── README.md
├── SuperStore_Dashboard.pbix
├── data/
│   └── superstore.csv
├── images/
│   ├── dashboard_overview.png
│   └── dashboard_forecast.png
└── docs/
    └── Sales_Dashboard.pdf
```

## ▶️ How to Use

1. Download or clone this repository.
2. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. Open `SuperStore_Dashboard.pbix`.
4. If prompted, update the data source path to point to `data/superstore.csv`.

## 📌 Data Source

**[SuperStore_Sales_Dataset || https://rb.gy/6l7bl ]**

## 💡 Recommendations

- Focus marketing on the Consumer segment and the West and East regions, which drive most sales.
- Prepare inventory and staffing ahead of the Q4 peak.
- Review profitability by sub-category and state, not just sales, to find low-margin areas.

## 👤 Author

**[Shreya Girase]**
[LinkedIn](https://www.linkedin.com/in/shreya-girase-4951aa290/) | [GitHub](https://github.com/ShreyaGirase) | [Email](shreyagirase05@gmail.com)
