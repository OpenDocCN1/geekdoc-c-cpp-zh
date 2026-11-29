> **Tip:** A correlated subquery can return only a single column of values; only one column or a summary function can be included in the SELECT clause. The column used in the WHERE clause to establish a relationship between the rows returned by the outer query and the values of the subquery is also implicitly retrieved.

The next example shows a correlated subquery that is based on a query shown in the preceding example. In the previous query, a single average order quantity and value for all orders placed at Bluesky Publishing was calculated by the subquery. This average value was then compared to the order quantities for each row in turn from the `orders` table. The subquery was executed only once, and it was completely independent from the outer or main query.

In the next example, on the other hand, the inner query returns an average value and sale amount for each client. Each row in the `orders` table is still compared to the average order quantity, but now the average changes for each client. In order to process this SQL statement, the subquery must be executed several times. The average value and sale amount is recalculated in the subquery for each client number read from a row in the `orders` table.

> **Tip:** Column correlation must be specified in a WHERE clause. An ON clause requires a FROM clause with a JOIN keyword between two tables. Adding the table to the FROM clause of the inner subquery generates a new join within the subquery. However, the function of a subquery is to join or correlate columns in a table referenced in the outer query with a table in the inner query.

```
LIBNAME bluesky "C:/mydata/bluesky bookstore";
TITLE1 'Order details for above-average order size or sale amount' ;
TITLE2 'by Customer';

SELECT clientno "Client", invoice "Invoice#", 
       ord_date "Date" format=date9., quantity "Qty" format=comma8.,
       totalsale "Sale Total" format = dollar12.2
FROM   bluesky.orders
WHERE  quantity GE (SELECT round(avg(quantity))
                    FROM  bluesky.orders
                    WHERE  orders.clientno = ord.clientno )

OR totalsale GE (SELECT round(avg(totalsale))
                 FROM  bluesky.orders
                 WHERE  orders.clientno = ord.clientno )
ORDER BY clientno ;
```