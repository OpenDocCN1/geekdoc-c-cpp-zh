**Tip:** Consider creating an index for a table that is often involved in joins if that table is not frequently updated. It allows the SQL optimizer to consider an index look-up to optimize processing of the join.

It is not necessary to create indexes for the joined column(s) in all of the tables. If at least one index is available, the SQL optimizer can assess the advantage of index usage. It is best to create indexes for a table that will not frequently change to avoid the performance cost of checking for and/or updating the index with data changes.

In the next example a SELECT statement that joins two tables together and limits the report to rows that meet a criterion built on a correlated subquery is shown. The client number (clientno) column of the *orders* table and the product code (procode) column of the *stock* table have been indexed. However, the optimizer uses both indexes in the execution of the query.

```
```sql
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';

PROC SQL;
OPTIONS msglevel=I;
CREATE INDEX procode ON bluesky.stock(procode);
CREATE INDEX clientno ON bluesky.orders(clientno);

TITLE1 'Above-average Orders by Client';

SELECT o.procode, o.invoice, s.title, s.yrpubl
FROM bluesky.stock s, bluesky.orders o
WHERE s.procode = o.procode
      and o.totsale > (SELECT mean(o1.totsale)
                       FROM bluesky.orders o1
                       WHERE o1.clientno=o.clientno
                       GROUP BY o1.clientno);
```
```