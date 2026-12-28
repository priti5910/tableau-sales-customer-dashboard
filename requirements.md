# Requirements

## Software
- Tableau Desktop or Tableau Public, version 2023.2 or later
- No Python packages or database server needed

## Business requirements

### Sales Dashboard
Purpose: show sales performance for a selected year against the previous year.

1. Show total sales, profit and quantity with year-over-year change.
2. Show monthly trends for each KPI and mark the highest and lowest months.
3. Compare sales by sub-category with the previous year, alongside profit or loss.
4. Show weekly sales and profit, marked above or below the weekly average.
5. Mark sub-categories whose sales fell from the previous year.

### Customer Dashboard
Purpose: show customer behaviour and identify the most profitable customers.

1. Show total customers, sales per customer and total orders with year-over-year change.
2. Show monthly trends for each KPI and mark the highest and lowest months.
3. Show the distribution of customers by number of orders.
4. List the top 10 customers by profit with rank, last order date, profit, sales and orders.

### Interactivity (both dashboards)
1. Allow the user to select any year from 2020 to 2023.
2. Filter by category, sub-category, region, state and city.
3. Use charts as filters.
4. Navigate between the two dashboards.
5. Show or hide the filter panel.
6. Show details in tooltips on hover.

## Data requirements
- Orders, Customers, Products and Location tables
- Order history for at least two years, needed for year-over-year comparison
