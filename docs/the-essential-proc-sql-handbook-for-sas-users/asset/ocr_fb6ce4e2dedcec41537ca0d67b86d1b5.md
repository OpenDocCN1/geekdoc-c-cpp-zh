Microsoft SQL Server database. The LIBNAME statements for the Oracle and SQL Server databases include connection parameters appropriate for each database system. The SELECT statement uses the libref assigned in each LIBNAME statement to indicate the location of the table in the FROM clause.

```
LIBNAME oralib ORACLE
   user=scott password=tiger path=master schema=bluesky;

LIBNAME bluesky "C:\mydata\bluesky bookstore\*";

LIBNAME sqlsrv ODBC
   datasrc='bluesky' user=wayne password=john;
```

```
TITLE1 "Sales Information by Product Code and Author";
TITLE2 "January 1, 2004 to May 31, 2004";
TITLE3 "Compared to same period in 2002";

SELECT stock.prodcode "Product Code" format=$15.,
   stock.auth_lst "Author" format=$15.,
   avg(orders.quantity) as mngty2004
   "Average Quantity (2004)" format=comma8.,
   avg(order_2001_2002.quantity) as mngty2002
   "Average Quantity (2002)" format=comma8.,
   avg(stock.price) as mprice "Average Price" format=comma10.2,
   sum(orders.quantity*stock.price) as mprice2004
   "Quantity * Price (2004)" format=comma10.2,
   sum(order_2001_2002.quantity*stock.price) as mprice2002
   "Quantity * Price (2002)" format=comma10.2
FROM oralib.orders, bluesky.stock, sqlsrv.order_2001_2002
WHERE orders.ord_date between '01JAN2004'd and '31MAY2004'd
   and order_2001_2002.ord_date between '01JAN2002'd and
   '31MAY2002'd
   and stock.prodcode = orders.prodcode
   and stock.prodcode=order_2001_2002.prodcode
GROUP BY stock.prodcode, stock.auth_lst;
ORDER BY stock.auth_lst;
```