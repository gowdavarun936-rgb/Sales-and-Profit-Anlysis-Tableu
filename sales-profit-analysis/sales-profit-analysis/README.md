# Sales and Profit Analysis (Tableau)

A Tableau workbook analysing sales, cost and profit by year, product category and sales channel.

## Charts

### Sales By Year
![Line Graph](images/Line_Graph.png)

### Sales Vs Cost By Year
![Bar in Bar Chart](images/Bar_in_Bar_Chart.png)

### Product Category By Cost
![Donought Chart](images/Donought_Chart.png)

### Sales By Product Category
![Lolipop Chart](images/Lolipop_Chart.png)

### Cost Vs Profit By Product Category
![Stacked Column Chart](images/Stacked_Column_Chart.png)

### Sales Vs Profit By Channel
![Side By Side Column Chart](images/Side_By_Side_Column_Chart.png)

## Dashboard

![Dashboard 1](images/Dashboard_1.png)

## Data

The workbook uses a packaged data extract built from five joined tables: Sales Orders, Products, Customers, Regions and Category.

Calculated field: `Profit = [Total Sales] - [Total Cost]`

## Repository Structure

```
.
├── Sales_and_Profit_Analysis.twbx   # Tableau packaged workbook (data included)
├── images/                          # Chart and dashboard images saved in the workbook
└── README.md
```

## How to Open

1. Install Tableau Desktop or Tableau Public.
2. Download `Sales_and_Profit_Analysis.twbx`.
3. Open the file. The data is packaged inside it.
