# # DROP clause

*General Form:*

```
```sql
ALTER    TABLE <librf>.table-name
DROP     column-name <, column-name ...>;
```
```

The DROP statement can be used to both delete the contents of a column and eliminate it from the structure of a table simultaneously.

**SAS/ACCESS and SQL Pass-Through Facility users:** In some databases, you cannot drop a column that has values. Values within the column must be deleted prior to the removal of the column itself.

In the next example a new table is created from the existing Bluesky *orders* table for orders taken during 2004. In this example, we want the new table to have the same table structure and data as the original *orders* table but without the delivery information. One way to accomplish this task is to generate a new table using all columns and data from the original and then drop the unwanted column.

```
```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

CREATE  table bluesky.ord2004 AS
   (SELECT *
    FROM   bluesky.orders
    WHERE  year(ord_date) = 2004);

ALTER  table bluesky.ord2004
   DROP  delcode;
```
```

Alternatively, the SELECT clause of the CREATE TABLE statement could have listed all of the desired columns as shown in the creation of *ord2004* in the next example.

```
```sql
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

CREATE  table bluesky.ord2004 AS
   SELECT  prodcode, ord_date, quantity, totsale,
           currency, clientno, invoice
   FROM    bluesky.orders
   WHERE   year(ord_date) = 2004;
```
```

Give careful consideration to the effect of the deletion of a column in a table. When a column is dropped, all indexes built on the column are also dropped. This includes composite indexes.