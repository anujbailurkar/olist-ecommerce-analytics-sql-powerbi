# Olist Brazilian E-Commerce Sales & Delivery Analysis

## Project Overview
End-to-end data analytics project analyzing ~100,000 real-world Brazilian e-commerce orders (2016–2018) to uncover revenue trends, top product categories, payment behavior, regional demand, and delivery SLA performance.

## Tech Stack
- **SQL Server (SSMS):** Data cleaning, SQL Views (`vw_clean_products`, `vw_clean_geolocation`), and 10 business analysis queries.
- **Power BI:** Star Schema data modeling, DAX measures, calculated columns (full Brazilian state names), and interactive executive dashboard.

## Dashboard Preview
![Olist Dashboard]((https://github.com/anujbailurkar/olist-ecommerce-analytics-sql-powerbi/blob/main/dashboard_screenshot.png.png))

## Key Metrics
- **Total Orders:** ~96K Delivered (~99K Total)
- **Total Sales (GMV):** ~$13.22M Delivered (~$13.59M Total)
- **On-Time Delivery Rate:** 91.9%
- **Average Review Score:** 4.16 / 5.0 (Delivered)

## Key Insights & Recommendations
1. **Delivery SLAs Protect Ratings:** ~91.9% of delivered orders arrive on time; reducing the remaining ~8% late deliveries is the fastest way to boost star ratings.
2. **Regional Focus:** São Paulo (42K), Rio de Janeiro (13K), and Minas Gerais (12K) generate the bulk of orders.
3. **Payment Mix:** Credit cards lead at 78.3% of payment value, with Boleto Bancário at 17.9%.
4. **Top Categories:** Health & Beauty ($1.26M), Watches & Gifts ($1.21M), and Bed Bath & Table ($1.04M) are the top revenue drivers.

## Repository Contents
- `Olist_SQL_Analysis.sql` — Data cleaning views and 10 business SQL queries.
- `Olist_Dashboard.pbix` — Interactive Power BI dashboard file.
- `dashboard_screenshot.png` — High-resolution dashboard snapshot.
