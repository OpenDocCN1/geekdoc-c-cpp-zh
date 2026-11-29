the table is dropped. When a SELECT statement is executed against the view an error message will occur indicating that the table does not exist.

**Tip:** An error message indicating that a table does not exist may be the result of a DROP statement. However, such messages also occur when the table name is misspelled or an incorrect libref is specified. Check your table name and LIBNAME statements carefully before assuming the worst.

The next example illustrates the results of a DROP statement issued against a table that is used as a source for a view. The query used to create the ordrpt view is reported using the DESCRIBE statement. The view is built in part on the stock table for the Bluesky Publishing Company. The stock table is dropped and the DESCRIBE statement is reissued. The view still exists and continues to reference the dropped table. An error message is only reported when a SELECT statement is issued against the view.

```
```sql
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';

CREATE VIEW bluesky.ordrpt as
    SELECT s.prodcode, s.title, o.invoice, o.ord_date
    FROM   bluesky.orders o JOIN bluesky.stock s
    ON     s.prodcode=o.prodcode
    WHERE  ord_date between DATE() and DATE()-356;

DROP TABLE bluesky.stock;

SELECT *
FROM   bluesky.ordrpt;
```
```

# **SAS log:**

```
```text
513  DROP TABLE bluesky.stock;
NOTE: Table BLUESKY.STOCK has been dropped.

514  select *
515 FROM   bluesky.ordrpt;
ERROR: File BLUESKY.STOCK.DATA does not exist.
```
```

**Tip:** It is best to drop all views associated with a table immediately after dropping the table to prevent problems.

It is often necessary to drop and recreate indexes and views due to changes to reporting requirements. The DROP statement for views is identical to the one used to drop a table. However, the DROP statement for an index must include the name of the associated table as well as the name of the index. Each index associated with a specific table must be