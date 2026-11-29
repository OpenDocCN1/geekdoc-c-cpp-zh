the two columns in which the join is indicated. If a match is found, the two rows are combined or joined together allowing values from columns in either table to be retrieved.

SAS/ACCESS and SQL Pass-Through Facility users: Equijoins are commonly used to join tables using primary and foreign keys. A foreign key relationship is commonly constructed between the primary key of a parent table and the foreign key of a child table; only those values stored in the primary key column of the parent table can occur in the foreign key column child table. As a result, equijoins built on these key columns produce a match between all rows in the two tables.

# FROM-WHERE clause equijoins

+   SELECT
+   INTO
+   FROM
+   FROM
+   WHERE
+   GROUP BY
+   HAVING
+   ORDER BY
+   USING.

```
General

FROM <libref>.<table alias>, <libref>.<table alias>
<,...>

WHERE <table alias>.<column>expression = <table alias>.<column>expression
<LOGICAL OPERATOR condition...>
```

A simple equijoin is included in the SELECT statement shown in the next example. In this example, the client and orders tables are joined using the values in the clientno column to forge a link between the tables and all orders placed in April.

```
LIBNAME bluesky "C:\mdata\bluesky bookstore";
TITLE1 "Product orders by company";
SELECT o.prodcode "Product Code", o.ord_date "Date Ordered",
c.company "Company"
FROM bluesky.client c, bluesky.order o
WHERE c.clientno = o.clientno
and month(o.ord_date) = 4;
```

Tip: Criteria other than those required for the joining process can be added to the WHERE clause. The link between join criteria and other criteria is made with an AND logical operator.