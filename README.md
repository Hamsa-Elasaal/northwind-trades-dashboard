# Northwind Trades — Sales, Products and Shipping Performance

A three-page Power BI report on 830 orders placed by Northwind Traders between July 2013 and May 2015. It covers sales trends, product and customer performance, and shipping and employee workload.

![Overview page of the Power BI report](images/overview-sales-trends.png)

**The question it answers:** where does Northwind's revenue come from, is it growing, and how well is it delivering? The report breaks 1,354,459 in sales down by year, product category, product, customer, country, carrier and sales employee, and tracks on-time delivery.

**Interactive version:** https://hamsa-elasaal.github.io/northwind-trades-dashboard/ — a separate web adaptation of the report, built from the same tables with HTML and Chart.js, with working year and product-category filters. It is not a Power BI Service share and does not run the Power BI file. The year filter applies to every chart; the category filter applies to sales, products, customers and countries, switches the carrier and employee cards to sales, and withdraws the shipping-status card, because an order can contain several categories and order counts cannot be added across them.

**Data source:** the Northwind Traders sample dataset — the fictional training database Microsoft ships with SQL Server and Access. Here it was imported from five CSV files (customers, orders, products, employees, shippers) that sat in a local training folder; the project does not record where those CSVs came from. The rows were checked against Microsoft's published sample database, `instnwnd.sql` in [microsoft/sql-server-samples](https://github.com/microsoft/sql-server-samples/tree/master/samples/databases/northwind-pubs) (MIT licence): all 830 orders and all 2,155 order lines match, with order dates shifted 17 years forward and two derived columns added. Company names, products and people are invented.

**Tools:** Power BI Desktop (data model, relationships, 23 DAX measures, three report pages). The web version: HTML, CSS and Chart.js.

## Key results

1. **1,354,459 in sales across 830 orders**, an average of 1,632 per order, from 89 customers in 21 countries. The figure is gross: freight adds 64,943 (4.8% of sales) and discounts come to another 6.55% of it.
2. **Beverages and Dairy Products carry 39.7% of revenue** (286,527 and 251,331). The single best product, Côte de Blaye, is 11.1% of all sales on its own.
3. **2015 is a part year and the yearly chart hides it.** The data stops on 6 May 2015, so the 469,771 booked in 2015 covers five months against twelve in 2014. January to April 2015 came to 449,873 against 203,579 in the same months of 2014, up 121%. The apparent 29% year-on-year fall is a calendar effect, not a decline.
4. **93.0% of orders shipped on time** (772 of 830). 37 orders were delayed and 21 had not shipped when the data was captured. The original report counts order lines rather than orders, which is why its donut reads 92.34% (1,990 of 2,155 lines); no order mixes statuses, so the two figures describe the same data. United Package handled the most orders (326), then Federal Shipping (255) and Speedy Express (249).
5. **Sales are concentrated in the US and Germany** (263,567 and 244,641, 37.5% of the total together). The three largest customers — QUICK-Stop, Save-a-lot Markets and Ernst Handel — account for 25.6% of sales.

## Repository layout

- `data/` — data dictionary and source notes. No data rows are published.
- `images/` — the report page shown above, printed to PDF from Power BI Desktop and converted to a PNG.
- `index.html` — the web adaptation of the report with year and category filters, served by GitHub Pages.
- `NOTICE.md` — attribution and the MIT licence of the source data.
- `README.md` — this file.

## Not included

The Power BI file and its row-level tables are not published: the source CSVs' licence and redistribution terms are not recorded anywhere in the project, so the release covers the aggregate report, one report image and the data dictionary. The original three-page report also has two pages with rendering problems (a blank country map, a misplaced slicer, a mis-scaled employee axis); only the clean page is shown here, and the web page replaces those visuals with correct charts.

## Licence and attribution

The figures are derived from Microsoft's Northwind sample database, which `microsoft/sql-server-samples` publishes under the MIT licence. The copyright line and the full licence text are in [NOTICE.md](NOTICE.md).
