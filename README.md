# Sales & Customer Dashboards (Tableau)

Two interactive Tableau dashboards that compare a selected year with the previous year, for sales performance and customer behaviour.

## Demo
<!-- Drag your video onto the line below in the GitHub editor -->

https://github.com/user-attachments/assets/1c61ea25-e0bd-4d02-a0e7-885ab3546540




## Dashboards

### Sales Dashboard
![Sales Dashboard](sales_dashboard.png)

- KPIs for total sales, profit and quantity, with % change against the previous year
- Monthly KPI trends with the highest and lowest months marked
- Sales and profit by sub-category, compared with the previous year
- Weekly sales and profit trends, marked above or below average
- Orange dot beside a sub-category whose sales fell from the previous year

### Customer Dashboard
![Customer Dashboard](customer_dashboard.png)

- KPIs for total customers, sales per customer and total orders
- Customer distribution by number of orders
- Top 10 customers by profit, with rank, last order date, sales and order count

## Features
- **Year selector:** 2020 to 2023 (default 2023)
- **Filters:** Category, Sub-Category, Region, State, City
- **Click to filter:** select a mark in a chart to filter the dashboard
- **Navigation:** buttons to switch dashboards and show or hide the filter panel
- **Tooltips:** hover over a chart to see the details

## Key insights (2023 vs 2022)
| Measure | 2023 | Change |
|---|---|---|
| Sales | $733K | +20.4% |
| Profit | $93K | +14.2% |
| Quantity | 12K | +26.8% |
| Customers | 693 | +8.6% |
| Sales per customer | $1,058 | +10.8% |
| Orders | 1,687 | +28.3% |

- Phones had the highest sales, about $105K.
- Copiers earned the most profit, about $25K.
- Tables, Machines, Bookcases and Supplies made a loss. Tables lost the most, about $8K.
- Sales fell from 2022 in Machines, Envelopes and Fasteners.

## Data
Four related tables, covering orders from 2020 to 2023:

| Table | Rows | Main fields | Joins to Orders on |
|---|---|---|---|
| Orders | 9,994 | Order ID, Order Date, Ship Date, Sales, Quantity, Discount, Profit | - |
| Customers | 793 | Customer ID, Customer Name | Customer ID |
| Products | 1,894 | Product ID, Category, Sub-Category, Product Name | Product ID |
| Location | 632 | Postal Code, City, State, Region, Country/Region | Postal Code |

The raw CSV files are in the `data/` folder. The workbook also contains an extract of the data.

## How to open
1. Install Tableau Desktop or Tableau Public (2023.2 or later).
2. Download `Sales_Customer_Dashboards.twbx` from this repository.
3. Open the file and select the **Sales Dashboard** or **Customer Dashboard** tab.

## Repository structure
```
├── data/
│   ├── Orders.csv
│   ├── Customers.csv
│   ├── Products.csv
│   └── Location.csv
├── Sales_Customer_Dashboards.twbx
├── sales_dashboard.png
├── customer_dashboard.png
├── README.md
└── requirements.md
```
