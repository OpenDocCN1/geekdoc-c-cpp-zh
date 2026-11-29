assigned a unique name, but there is no requirement that an index name be unique in a library or SAS session.

In the next example a DESCRIBE statement issued for the *orders* table indicates that a composite index based on the order date, product code, and invoice is associated with the table. If we decide that we require a new composite index based on the same columns but with a different column order, the existing index may be dropped. The column order is important because a composite index is used only if the first column in the index is included in a WHERE clause criterion.

```
```
LIBNAME bluesky "C:\\mydata\\bluesky bookstore\\";

DESCRIBE table bluesky.orders;
```
```

# SAS log:

```
```
create table BLUESKY.ORDERS( bufsize=8192 )
   (
   PRODCODE char(6),
   ORD_DATE num format=DATE. informat=DATE.,
   QUANTITY num,
   TOTSALE num,
   CURRENCY char(3),
   DELCODE char(3),
   CLIENTNO num,
   INVOICE char(10)
   );

create unique index ORDPROD on
   BLUESKY.ORDERS(ORD_DATE, PRODCODE, INVOICE);
create index CLIENTNO on BLUESKY.ORDERS(CLIENTNO);
create index ORD_DATE on BLUESKY.ORDERS(ORD_DATE);
```
```

In the next example the original *ordprod* index is dropped and a new index using the same columns in a different order is created. The DESCRIBE statement confirms that the original composite index was dropped and the new index created.

> > **Tip:** Either the ON or FROM keyword can be used in the DROP INDEX statement. My preference is the ON keyword because it is consistent with the CREATE INDEX statement.