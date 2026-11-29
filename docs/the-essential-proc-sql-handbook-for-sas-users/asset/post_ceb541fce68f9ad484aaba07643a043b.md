
```sql
UPDATE BLUESKY.CLIENT
   SET fax='312-861-9871'
   WHERE clientno = 2010;

SELECT clientno, company, phone, fax
FROM bluesky.client;
```

| clientNo | company | phone | fax |
|---|---|---|---|
| 1001 | University of Texas | 512-495-4370 | 512-495-4374 |
| 2010 | Chicago State University | 312-756-7890 | 312-861-9871 |
| 3007 | Heffers Booksellers | 01223-568568 | 01223-354936 |
| 4008 | National University of Singapore | 874-2339 | 61-8-8830-4405 |
| 5005 | University of Adelaide | 61-8-8303-4402 | 61-8-8303-4405 |
| 6090 | Heymann's | 49-30-8252573 | 49-30-8242690 |
| 7008 | Cosmo 2000 | 33-14-362-1899 | 33-14-352-1929 |
| 8003 | Lawrence Books | 604-261-3612 | 604-261-3756 |

**Caution:** A common mistake is to forget to include the WHERE clause and update the column value for all rows in the table rather than the desired few.

The new value for a column can also be set to the outcome of a subquery. The subquery must return a single value that is then used to update the column in the table. If a correlated subquery is used, the updated column value will differ for each value within the correlated column.

**Tip:** Using correlated subqueries to update table columns may be resource intensive. Consider creating a temporary table from the query and then use a join to update the table.

In the next example a new column (reorder) is added to the *stock* table to hold the quantity of books to be reordered to top up inventory. An UPDATE statement is used to add values to the new column based on information stored in the *orders*, *stock*, and *reprint* tables.

Two subqueries are used. The first calculates the total quantity of each book ordered from the *orders* table. Notice that the subquery correlates the product code in the *stock* and *orders* tables to ensure that the appropriate order quantities are used for each book. The second correlated subquery determines the reprint cutoff value for each book by joining the reprint code in the *stock* table to the *reprint* table. A report is generated from the updated table to show the original stock values and the required reorder quantity of each book in the medicine category.

```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

ALTER table bluesky.stock
    add reorder num;

UPDATE bluesky.stock
    SET reorder = abs(stock-
        (SELECT sum(quantity)
         FROM bluesky.orders
         WHERE orders.prodcode =
               stock.prodcode
        )
      + (SELECT cutoff
         FROM bluesky.reprint
         WHERE reprint.reprint =
               stock.reprint));

SELECT title 'Title', prodcode 'Prod Code', stock 'Original Stock',
       reorder 'To be reordered'
FROM bluesky.stock
WHERE category = 'medicine'
ORDER BY title;
```

| Title | Prod Code | Original Stock | To be reordered |
|---|---|---|---|
| Medical Education in School | 400100 | 300 | 385 |
| Medications and Maintenance | 400345 | 30 | 15 |
| National Library of Medicine | 400178 | 35 | 475 |
| The 10% Solution | 400457 | 400 | . |
| Tibetan Medicine | 400128 | 2000 | 1570 |
| Unconventional treatments | 400102 | 1000 | 550 |

If you examine the report above, you will find a missing reorder value for the book with a product code of 400457. The next example includes a query that generates a report that shows the original stock values and the orders for each book in the medicine category. A left outer join is used to ensure that all medical books listed in the stock table are reported, regardless of whether an order for the book has been placed.

> **Tip:** Missing values in a column used to update another column's values can produce unsatisfactory results. Outer joins can be used to obtain the desired report or result set.

The report shows that the original stock value associated with product code 400457 is 400. However, the book has not been ordered. When the expression in the UPDATE statement was processed for this book, the missing value caused the expression to evaluate to missing.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT s.title, s.prodcode, s.stock, sum(o.quantity) 'Orders'
    FROM bluesky.stock s LEFT JOIN bluesky.orders o
    ON stock.prodcode = orders.prodcode
    WHERE s.category = 'medicine'
    GROUP BY s.title, s.prodcode, s.stock
    ORDER BY s.title;
```

| title | prod Code | stock | Orders |
|---|---|---|---|
| Medical Education in School | 400100 | 300 | 675 |
| Medications and Maintenance | 400345 | 30 | 25 |
| National Library of Medicine | 400178 | 35 | 510 |
| The 10% Solution | 400457 | 400 | 1430 |
| Tibetan Medicine | 400128 | 2000 | |
| Unconventional treatments | 400102 | 1000 | 1500 |

> **Tip:** An ORDER BY clause was added to the above SELECT statement to ensure that the report in this example was sorted in the same order as the one shown in the previous example. Although a GROUP BY clause is included in the query, it does not always generate a sorted report. Information on GROUP BY clause processing is provided in Chapter 3, “Understanding the SELECT Statement.”

The goal of the previous UPDATE statement was to retain the current stock value if no orders for the book had been placed. The conditional application of changes to a column can be achieved using a CASE expression. CASE expressions allow you to update a column with one value depending on the outcome of a criterion.

In the next example a new table called *reorder* is created to facilitate the reordering of books. The table structure and data is taken from the existing *stock* table for the Bluesky Publishing Company and altered to include a new column called orders. The UPDATE statement with a CASE expression is then used to conditionally add values to the orders column. If orders for the book have been placed, the column is updated with the total quantity of all placed orders. However, if the book has not been sold, the column is updated with a zero.

## Chapter 6 Creating and Managing Tables and Views

```
LIBNAME bluesky "C:\mydata\bluesky_bookstore";

CREATE table bluesky.reorder AS
SELECT *
FROM bluesky.stock;

ALTER table bluesky.reorder
ADD orders num;

UPDATE bluesky.reorder
SET orders =
CASE
WHEN (SELECT sum(quantity)
FROM bluesky.orders
WHERE orders.prodcode = reorder.prodcode ) ne.
THEN (SELECT sum(quantity)
FROM bluesky.orders
WHERE orders.prodcode = reorder.prodcode )
ELSE 0
END;
```

> **Tip:** Without the ELSE clause in the CASE expression the orders column would contain a missing value for books that are not in the `orders` table.

In the next example, a SELECT statement is issued against the new table to generate a report of the books that must be reprinted. The number of books in stock, less the orders, is compared with the cutoff in the `reprint` table to determine the number of books to be reprinted. The report is included in the example.

```
LIBNAME bluesky "C:\mydata\bluesky_bookstore";
TITLE1 'Books to be reprinted';

SELECT title 'Title' format=$40.,
prodcode 'Product Code', stock 'Original Stock',
orders 'Orders', reprint.cutoff 'Cutoff',
abs(stock-reprint.cutoff-orders) as rpt_amt 'Reprint Amt'
FROM bluesky.reorder, bluesky.reprint
WHERE reorder.reprint = reprint.reprint
AND category='medicine'
ORDER BY title;
```

### Books to be reprinted

| Reprint Title | Product Code | Original Stock | Orders | Cutoff | Amt |
|---|---|---|---|---|---|
| Medical Education in School | 400100 | 300 | 675 | 10 | 385 |
| Medications and Maintenance | 400345 | 30 | 25 | 10 | 5 |
| National Library of Medicine | 400178 | 35 | 510 | 0 | 475 |
| The 10% Solution | 400457 | 400 | 0 | 50 | 350 |
| Tibetan Medicine | 400128 | 2000 | 1430 | 1000 | 430 |
| Unconventional treatments | 400102 | 1000 | 1500 | 50 | 550 |

### DELETE statement

*General form:*

```
DELETE    FROM <libref.>table
   <WHERE   criteria>;
```

The DELETE statement is used to remove one or more rows from a table or view. However, the structure of the table remains intact. All indexes related to the table are automatically updated to exclude the removed values. All of the rows may be removed or only those that meet the conditions set out in the WHERE clause.

**SAS/ACCESS and SQL Pass-Through Facility users:** You must have the appropriate authorization to delete rows from a table. Changes made to a table must be committed before they become permanent. Other users see only the new rows in the table after the action has been committed. Refer to Appendix C, “Information for Database Users,” for more information.

In the next example all of the rows in the ord2004 table are deleted. A DESCRIBE statement issued for the table confirms that the structure of the table is intact. However, the SELECT statement issued against the table does not generate a report.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

DELETE FROM BLUESKY.ORD2004;
DESCRIBE table bluesky.ord2004;

SELECT *
FROM    bluesky.ord2004;
```
