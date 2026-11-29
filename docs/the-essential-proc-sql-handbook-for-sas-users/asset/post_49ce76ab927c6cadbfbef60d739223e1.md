
## Data Step Example

```sas
DATA BLUESKY.STKORD;
MERGE bluesky.ord_stat bluesky.stock (in=in1);
by prodcode;
```

```sas
* include only orders with matching records in the stock table;
if in1;

if qtycnt > 1 then
  ord_qty=qtysum;
else
  ord_qty= quantity;

qtymean= round(qtymean);

if qtymean ge stock*.75 then
do;
  if ord_qty ge (stock*.9) then check=90;
  else
  if ord_qty ge (stock*.75) then check = 75;
  else
  if ord_qty ge (stock*.5) then check=50;
  else
    check = 0;
    output;
end;
```

```sas
PROC PRINT noobs label;
TITLE 'Product Stock Check Report';
var title prodcode stock qtycnt ord_qty qtymean check;
LABEL title = 'Title'
  prodcode = 'Prodcode'
  stock = 'Stock'
  qtycnt = '# of Orders'
  ord_qty = 'Order size'
  qtymean = 'Avg. Order'
  check = '% of Stock';
RUN;
```

### Product Stock Check Report

| Title | Prodcode | Stock | # of Orders | Order size | Avg. Order | % of Stock |
|:-----|:-----|:-----|:-----|:-----|:-----|:-----|
| Geology: Volcanos | 100140 | 400 | 2 | 820 | 410 | 90 |
| Managing Water Resources | 200578 | 6000 | 1 | 5000 | 5000 | 75 |
| The Ultimate Philosophy | 300456 | 100 | 3 | 405 | 135 | 90 |
| The Underground Economy | 300680 | 1000 | 2 | 3050 | 1525 | 90 |
| Medical Education in School | 400100 | 300 | 3 | 675 | 225 | 90 |
| Unconventional treatments | 400102 | 1000 | 1 | 1500 | 1500 | 90 |
| National Library of Medicine | 400178 | 35 | 2 | 510 | 255 | 90 |
| Medications and Maintenance | 400345 | 30 | 1 | 25 | 25 | 75 |
| New User's Guide to Computers | 500127 | 350 | 1 | 324 | 324 | 90 |
| The Maestro | 600125 | 100 | 4 | 1062 | 266 | 90 |

A table may be constructed to hold the summary information, which eliminates the need to rerun the entire query in order to report some of the summary information. Once created, simplified SELECT statements can then be issued against the new table. The summary table must only be recreated when new summary information is required. Such a solution would work well in an environment where summary information changes infrequently.

Alternatively, a virtual table or view may be constructed from such queries. Views are referenced in SELECT statements in the same fashion as tables. They are updated with the current information in the source tables each time they are accessed. Only the query used to construct the view is stored, and it is rerun when the view is referenced in a SELECT statement. They are often an ideal solution when information must be current but complex queries are required to generate routine reports.

> Tip: Views are generated when they are referenced in a SELECT statement, so they always contain the most current information.

In the next example, a view called stats is created from the stock and orders tables including the stock details as well as summary information. The SELECT statement enclosed in brackets completes the same tasks as the DATA step in the preceding example providing the columns and rows for the view. A nested CASE expression has been added to generate the values of the check variable. Each time the SELECT statement is issued against the view, the view is generated using the current stock and orders tables.

## Chapter 6 Creating and Managing Tables and Views

```sas
PROC SQL;
LIBNAME bluesky "C:\mydata\bluesky bookstore";
```

```sas
CREATE VIEW bluesky.stats AS
(SELECT  title 'Title' format=$30.,
    stock.procode 'Procode', stock 'Stock',
    round(mean(quantity)) as qtymean 'No. of Orders',
    sum(quantity) as ord_qty 'Order size',
    count(quantity) as qtycnt 'Avg. Order',
    CASE when (CALCULATED qtymean GE stock*.75) then
        CASE when (CALCULATED ord_qty GE stock*.9)
           then 90
    when (CALCULATED ord_qty GE stock*.75)
        then 75
    when (CALCULATED ord_qty GE stock*.5)
        then 50
    END
    ELSE 0
    END as check '% of Stock'
    FROM    bluesky.stock, bluesky.orders
    WHERE   stock.procode = orders.procode
    GROUP BY stock.procode, title, stock
    HAVING  qtymean >= (stock*.75)
);
```

```sas
SELECT *
FROM    bluesky.stats;
```

### Product Stock Check Report

| Title | Procode | Stock | No. of Orders | Order size | Avg. Order | % of Stock |
| --- | --- | --- | --- | --- | --- | --- |
| Geology: Volcanos | 100340 | 400 | 2 | 820 | 410 | 90 |
| Managing Water Resources | 200678 | 6000 | 1 | 5000 | 5000 | 75 |
| The Ultimate Philosophy | 300456 | 100 | 3 | 405 | 135 | 90 |
| The Underground Economy | 300680 | 1000 | 2 | 3050 | 1525 | 90 |
| Medical Education in School | 400100 | 300 | 3 | 675 | 225 | 90 |
| Unconventional treatments | 400102 | 1000 | 1 | 1500 | 1500 | 90 |
| National Library of Medicine | 400178 | 35 | 2 | 510 | 255 | 90 |
| Medications and Maintenance | 400345 | 30 | 1 | 25 | 25 | 75 |
| New User's Guide to Computers | 500127 | 350 | 1 | 324 | 324 | 90 |
| The Maestro | 600125 | 100 | 4 | 1062 | 266 | 90 |

**Tip:** The CALCULATED keyword was added in the above example to allow the alias of each of the summary functions to be included in the CASE expression. The CALCULATED keyword eliminates the need to repeat an expression if you want to use it more than once in a SELECT statement. When the CALCULATED keyword and an alias are encountered, the expression in the SELECT clause associated with the alias is automatically substituted during processing.

Views are also useful when you need to create subsets of a table for different groups of users. With a view, it is possible to control both the columns and rows that a user can access but to still draw current information from the table.

UPDATE and DELETE statements issued against the view act on only the rows in the underlying table that are included in the view. The rows affected by UPDATE and DELETE statements are also limited to those represented in the view. INSERT statements add new data only to the columns that are part of the view.

**Tip:** When working with views, the user is still working with the underlying tables; data can be added to the tables and existing values can be modified through the view.

**Caution:** A DELETE statement issued against a view will delete rows in the underlying tables even if only selected columns of the table are included in the view.

In the next example a view is created for the individual at the Bluesky Bookstore responsible for printing books in the arts category. The view includes only the arts category books and does not include any of the sales information related to the orders. When a report is required, a simple SELECT statement is issued against the view and up-to-date information is displayed. Notice that the column labels in the report are those assigned in the CREATE VIEW statement.

**Tip:** Labels, aliases, and formatting associated with a column at the time a view is created are stored. If you require different formatting or labels for groups of users, consider creating views for each group that includes their preferences.

```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

CREATE VIEW bluesky.arts AS
  (SELECT    title 'Title' format=$25.,
             stock.prodcode 'Prodcode', stock 'Stock',
             quantity 'Order Qty', ord_date 'Order Date'
     FROM      bluesky.stock, bluesky.orders
     WHERE     stock.prodcode = orders.prodcode
       and category = 'arts');

SELECT *
FROM   bluesky.arts
ORDER  BY title;
```

| Title | Prodcode | Stock | Order Qty | Order Date |
|---|---|---|---|---|
| Decorative Arts | 300678 | 1500 | 275 | 09JAN03 |
| Democracy in America | 300289 | 55 | 30 | 12JUN04 |
| The Ultimate Philosophy | 300456 | 100 | 55 | 10APR04 |
| The Ultimate Philosophy | 300456 | 100 | 300 | 07FEB03 |
| The Ultimate Philosophy | 300456 | 100 | 50 | 07FEB03 |
| The Underground Economy | 300680 | 1000 | 2900 | 20OCT03 |
| The Underground Economy | 300680 | 1000 | 150 | 06MAY03 |

**Tip:** A view acts much like a mask on a table because it controls the columns and rows that can be accessed through a SELECT statement.

Views can be very useful when you want to hide rows and/or columns in a table from your users or to automate calculations. For example, you might want to create a view for users that limits the e-mail addresses and phone numbers to nonmanagement staff only (restricted rows) and protect salaries from view (hidden column). The view might also automate the calculation of staff ages from stored birthdate information.

## Creating tables

When creating a table, three options are available. First, a table can be defined in its entirety with column names and data types indicated. Second, new tables can have a structure based on an existing table. Third, the structure of a new table can be based on
