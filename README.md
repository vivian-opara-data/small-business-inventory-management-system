# Small Business Inventory Management System

An automated, Excel-based inventory management system designed to help small businesses manage products, purchases, sales, stock levels and business performance efficiently.

## Project Overview

This project is a reusable inventory management solution built with Microsoft Excel 2016 and VBA (Visual Basic for Applications).

It simplifies inventory operations by automating transaction recording, stock calculations and performance monitoring, reducing the need for manual record-keeping.

## Key Features

- **Product Management:** Maintain product IDs, names, categories, units, unit costs and selling prices.
- **Purchase Management:** Record purchases and automatically increase available stock.
- **Sales Management:** Record sales and automatically deduct sold quantities from inventory.
- **Automated Stock Tracking:** Calculate opening stock, total purchases, total sales and closing stock.
- **Low-Stock Alerts:** Identify products that require restocking and products that are out of stock.
- **Inventory Valuation:** Calculate the value of available inventory.
- **Business Dashboard:** Monitor key performance indicators, sales revenue, purchase costs, gross profit estimates and stock status.
- **Business Settings:** Customize business name, business type, currency, product categories and measurement units.
- **Data Validation:** Use dropdown lists and input restrictions to improve data accuracy.
- **VBA Automation:** Use dedicated buttons to record sales and purchases directly from their respective entry forms.

## Screenshots

### 1. Dashboard — Key Performance Indicators

![Dashboard KPIs](Dashboard%20KPI%20sst.png)

### 2. Dashboard — Charts and Visual Reports

![Dashboard Charts](Dashboard%20charts%20sst.png)

### 3. Inventory Management

![Inventory Management](Inventory%20sst.png)

### 4. Purchase Entry Form

![Purchase Entry](Purchase%20entry%20sst.png)

### 5. Sales Entry Form

![Sales Entry](Sales%20entry%20sst.png)

## Tools and Technologies

- Microsoft Excel 2016
- VBA (Visual Basic for Applications)
- Excel formulas and functions
- Data validation
- Excel tables
- Charts and dashboards

## Workbook Structure

| Worksheet | Purpose |
|---|---|
| Products | Stores product details, categories, units and pricing. |
| Transactions | Maintains the history of recorded purchases and sales. |
| Suppliers | Stores supplier information. |
| Inventory | Calculates stock balances, stock status and inventory value. |
| Dashboard | Displays business performance indicators and visual reports. |
| Business Settings | Contains customizable business information, categories, units and currency. |
| Sales Entry | Provides a form for recording sales. |
| Purchase Entry | Provides a form for recording purchases. |

## How to Use

1. Download the Excel workbook from this repository.
2. Open it using the desktop version of Microsoft Excel.
3. Enable macros when prompted, provided you trust the workbook.
4. Customize the Business Settings worksheet.
5. Add or update product and supplier information.
6. Use the Purchase Entry form to record incoming stock.
7. Use the Sales Entry form to record outgoing stock.
8. Monitor stock levels and business performance through the Inventory and Dashboard worksheets.

## Testing and Validation

The system was practically tested using purchase and sales transactions.

Successful tests confirmed that:

- Purchase transactions are recorded automatically.
- Sales transactions are recorded automatically.
- Purchased quantities increase available stock.
- Sold quantities decrease available stock.
- Transactions are assigned unique transaction IDs.
- Inventory calculations update automatically.
- Dashboard figures reflect recorded transactions.
- Sales exceeding available stock are rejected.

## Compatibility

- Designed for Microsoft Excel 2016 and compatible desktop versions that support VBA.
- Requires macros to be enabled for automated transaction buttons.
- VBA automation is not supported by Excel Online or mobile spreadsheet applications.

## Project Objective

The objective of this project was to develop a practical, customizable and reusable inventory management system that helps small businesses improve stock control, transaction tracking and operational visibility.

---

**Project Category:** Excel Automation | Inventory Management | Business Intelligence

**Developer:** Vivian Opara
