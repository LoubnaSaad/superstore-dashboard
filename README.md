![Northwind Sales Dashboard banner with key figures](assets/banner.svg)

[![Dashboard tour](assets/btn-tour.svg)](#dashboard-tour) [![All pages](assets/btn-pages.svg)](#pages) [![Insights](assets/btn-insights.svg)](#insights) [![Open the report](assets/btn-open.svg)](#open-the-report)

**How are sales trending, who buys, what sells, who sells it, and how fast does it ship?** This Power BI report answers those five questions on the Northwind Traders database, with seven linked pages, slicers and tooltips.

---

## Dashboard tour

![Animated tour of the seven dashboard pages](assets/dashboard_tour.gif)

## Navigation

![Navigation map from the home page to the six report pages](assets/nav.svg)

Every page has a back button and slicers for country, category, date, employee and supplier.

## Main page, explained

![Main dashboard page with numbered callouts](assets/annotated_main.png)

| # | What it shows |
|---|---|
| 1 | Slicers (country/city, category, date) and navigation buttons |
| 2 | KPI cards: orders, average order value, net profit, average discount |
| 3 | Current-year sales, orders and quantity |
| 4 | Sales by country (USA and Germany lead) |
| 5 | Net profit by category |
| 6 | Sales versus target |
| 7 | Weekday vs. weekend and monthly sales |

## Pages

<details>
<summary><b>Sales Timing</b>: growth, margin and sales over time (click to expand)</summary>

Revenue, quantity and order growth by year, gross margin by quarter, and sales versus profit over time.

![Sales timing page](assets/03_sales_timing.jpg)

</details>

<details>
<summary><b>Customers</b>: retention, lifetime value and top customers (click to expand)</summary>

Retention rate **96.70%**, customer lifetime value **7.14M**, average lifespan **480 days**, A/B/C customer classes and the top 10 customers.

![Customers page](assets/04_customers.jpg)

</details>

<details>
<summary><b>Employees</b>: sales per rep and per job title (click to expand)</summary>

Sales per employee and per job title, with a monthly average per rep.

![Employees page](assets/05_employees.jpg)

</details>

<details>
<summary><b>Products & Categories</b>: demand, stock and top products (click to expand)</summary>

86 products by demand level, a stock-level treemap, the top 5 products and sales by category.

![Products and categories page](assets/06_products.jpg)

</details>

<details>
<summary><b>Shipping & Suppliers</b>: delivery time and freight (click to expand)</summary>

Average **8 days** to ship, freight **64.94K** (4.58% of revenue), 29 suppliers and orders by shipping-cost class.

![Shipping and suppliers page](assets/07_shipping_suppliers.jpg)

</details>

## Insights

![Bar chart of sales per employee](assets/employees.svg)

![Customers by class and products by demand level](assets/insight_customers_products.png)

- **Sales depend on three people:** half of all sales come from the top 3 employees
- **Loyal customer base:** 96.70% retention, and 47% of customers are Class A
- **Half the catalogue is low demand:** 43 of 86 products, a candidate for a stock and pricing review

## Data model

| Table | Content |
|---|---|
| `Orders`, `OrdersDetails` | Order headers and line items (price, quantity, discount) |
| `Products`, `Categories`, `Suppliers` | Product catalogue and its suppliers |
| `CS Data` | Customers |
| `Employees` | Sales team (title, age) |
| `shipdetails` | Shipping information |
| `calender` | Date table for time intelligence |

DAX measures cover sales and profit, growth and targets, customer retention and lifetime value, shipping and freight, and employee performance.

## Next steps

- Connect the report to the source database instead of a static import
- Replace the custom visuals that need a license with native ones
- Publish to Power BI Service with a scheduled refresh

## Open the report

1. Download `sales dashboard and kpis.pbix`
2. Open it in **Power BI Desktop**

**Author:** Loubna Saad · [GitHub](https://github.com/LoubnaSaad) · [LinkedIn](https://linkedin.com/in/loubna-saad-b9bba4279)
