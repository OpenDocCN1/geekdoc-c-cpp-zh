# Chapter 6 Creating and Managing Tables and Views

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
WHERE orders.prodcode = reorder.prodcode )ne.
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