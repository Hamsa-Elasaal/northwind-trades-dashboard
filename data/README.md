# Data dictionary

The report is built on the Northwind Traders sample dataset, held inside the Power BI model as imported tables. No CSV files, row-level tables or the Power BI file itself are published in this repository.

## Where the data came from

Power Query in the project loads five CSV files from a folder on the author's own machine:

| Table | File | Rows | Grain |
| --- | --- | --- | --- |
| `Fact Order` | orders.csv | 2,155 | one row per order line (order × product) |
| `customers` | customers.csv | 91 | one row per customer |
| `products` | products.csv | 77 | one row per product |
| `employees` | employees.csv | 9 | one row per sales employee |
| `shippers` | shippers.csv | 3 | one row per carrier |
| `Date` | generated in Power Query | 1,095 | one row per day, 1 Jan 2013 to 31 Dec 2015 |

Where those CSVs were downloaded from, and under what licence, is not recorded in the project. The rows themselves were checked against Microsoft's published sample database, `instnwnd.sql` in [microsoft/sql-server-samples](https://github.com/microsoft/sql-server-samples/tree/master/samples/databases/northwind-pubs), which that repository licenses under the MIT licence:

- all 830 orders match on order ID, customer, employee, carrier, freight and order date;
- all 2,155 order lines match on order ID, product, unit price, quantity and discount.

Two changes were made to the original: every order date is shifted 17 years forward (the source runs 4 July 1996 to 6 May 1998; this model runs 4 July 2013 to 6 May 2015), and two columns were added, `Gross sales` and `Shipping Status`.

The four dimension tables match the sample apart from small edits, which are listed here so anyone comparing the two files is not surprised:

- 5 customer rows: city renamed from `México D.F.` to `Mexico City`.
- 2 category names: `Grains/Cereals` and `Meat/Poultry` rewritten with `&`.
- 5 product names: accents simplified or removed (`Knäckebröd`, `Guaraná`, `Lakkalikööri`, `grüne`), and one non-breaking space in `NuNuCa Nuß-Nougat-Creme`.
- 9 employee rows: five cities set to `New York`, two job titles changed (`Vice President, Sales` and `Inside Sales Coordinator`), and three employees' manager changed from employee 2 to employee 8.

The data is fictional: company names, people and products are invented.

## Columns

**Fact Order** — `orderID`, `customerID`, `employeeID`, `orderDate`, `requiredDate`, `shippedDate`, `shipperID`, `freight` (per order), `order_details.productID`, `order_details.unitPrice`, `order_details.quantity`, `order_details.discount`, `Gross sales` (unit price × quantity, before discount), `Shipping Status` (On Time / Delayed / Not Shipped).

**customers** — `customerID`, `companyName`, `contactName`, `contactTitle`, `city`, `country`.

**products** — `productID`, `productName`, `quantityPerUnit`, `unitPrice`, `discontinued`, `categoryID`, `categories.categoryName`, `categories.description`.

**employees** — `employeeID`, `employeeName`, `title`, `city`, `country`, `reportsTo`.

**shippers** — `shipperID`, `companyName`.

**Date** — `Date`, `Year`, `Month`, `Month Name`, `Quarter`, `Day`, `Day Name`.

Only aggregate figures are published. Customer contact names and titles exist in the model but are not reproduced anywhere in this repository.

## Definitions used in the report

- **Total sales** — sum of `Gross sales` over order lines. This is gross: discounts are reported separately, not deducted.
- **No. orders** — distinct count of `orderID`.
- **Total freight** — sum of `freight`, taken once per order, not once per line.
- **% discounts** — total discounts (order line sales × discount rate) divided by total sales (6.55%).
- **Shipping status** — recorded per order line: 1,990 of 2,155 lines are On Time (92.34%), 92 Delayed (4.27%), 73 Not Shipped (3.39%). No order mixes statuses, so the same data also gives 772 of 830 orders on time (93.0%).
- **LY sales** — `SAMEPERIODLASTYEAR` on the `Date` table, so at year level it compares whole calendar years. This is why 2015 looks down: 2015 has five months of data, 2014 has twelve.

## Currency

The project does not name a currency. The report displays plain numbers, and this repository follows it.
