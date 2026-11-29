
```sas
LIBNAME bluesky "C:\\mydata\\bluesky bookstore\\";

DROP INDEX ordprod ON bluesky.orders;
CREATE INDEX prodord ON
bluesky.orders(prodcode,ord_date,invoice);

DESCRIBE table bluesky.orders;
```

**SAS log:**

```text
create table BLUESKY.ORDERS( bufsize=8192 )
(
  prodCode char(6),
  ord_date num format=DATE. informat=DATE.,
  quantity num,
  totsale num,
  currency char(3),
  delCode char(3),
  clientNo num,
  invoice char(10)
);
create unique index prodord on BLUESKY.ORDERS(prodCode,ord_date,invoice);
create index ord_date on BLUESKY.ORDERS(ord_date);
create index clientNo on BLUESKY.ORDERS(clientNo);
```

**Tip:** A view or index built on a table can be dropped without also dropping the associated table.

## Dropping tables associated with constraints

A table cannot be dropped if it has integrity constraints associated with it. Each of the constraints must first be removed using a series of ALTER TABLE statements before a DROP TABLE statement can be issued. Moreover, if a foreign key in another table references the table to be dropped, the FOREIGN KEY constraint must be deleted before the reference table can be dropped.

The next example includes the CREATE statements used earlier in this chapter to create the *newreprint* and *newstock* tables. A description of each of the tables generated using the DESCRIBE statement is included in the “Constraints” section earlier in this chapter. If a DROP statement is issued against either of the tables, an error message is written to the SAS log as shown in the second example following. The tables are linked through a FOREIGN KEY constraint on the reprint column. As a result, neither table can be dropped without first dropping the constraint.

```sas
CREATE table newreprint
    (reprint char(1) primary key,
     cutoff    num
    );
```

```sas
CREATE table newstock
    (isbn          char(13) primary key,
     title         char(50),
     auth_fst      char(10),
     auth_lst      char(15),
     category      char(20),
     reprint       char(1) references work.newreprint
                   on update cascade on delete set null
                   message="Violates Foreign Key - check
                   reprint value. "
                         msgtype=user,
     stock         num check ((yrpubl > 1990 and stock >=25)
                   or (yrpubl <= 1990 and stock >=10)),
     yrpubl        num check(yrpubl > 1900),
     procode       char(6) unique,
     price         num not null
    );
```

**SAS log:**

```text
1665 DROP table newreprint;
ERROR: A rename/delete/replace attempt is not allowed for a data set
       involved in a referential integrity constraint.
       WORK.NEWREPRINT.DATA
WARNING: Table WORK.NEWREPRINT has not been dropped.
1666 DROP table newstock;
ERROR: A rename/delete/replace attempt is not allowed for a data set
       involved in a referential integrity constraint. WORK.NEWSTOCK.DATA
WARNING: Table WORK.NEWSTOCK has not been dropped.
```

The next example includes the statements needed to drop the newreprint and newstock tables created earlier in this chapter. The FOREIGN KEY constraint is first dropped from the newstock table allowing both the newstock and the newreprint tables to be dropped.

```sas
PROC SQL;
ALTER table newstock
   DROP constraint _FK0001_;

DROP table newreprint;
DROP table newstock;
```

## Putting it all together

The next example includes many of the statements and concepts discussed in this chapter. Several tables are created using the various forms of the CREATE TABLE statement. A new table called *stock_new* takes its structure and rows from the existing *stock* table. It is altered to add column modifiers to the title column and a PRIMARY KEY constraint. The *currency_new* table, on the other hand, takes only the structure from the existing *currency* table. The ALTER statement is used to create a primary key on the table and to specify column modifiers. Rows are then added to the *currency_new* table using the INSERT statement.

Each column of the *orders_new* table is defined in a CREATE TABLE statement. Several constraints using out-of-line syntax are also specified in the CREATE TABLE statement.

The *shipping_new* table is constructed using a series of steps designed to create a table that provides labels and rates for each delivery code and validates incoming delivery codes for entries in the *orders_new* table. A *shipping_new* table with a single column delcode is created and populated with unique values from the delcode column of the *orders_new* table. Next the *shipping_new* table is altered, adding two columns for a delivery type description (*deltypes*) and delivery rates (*charge*). An UPDATE statement is used to populate the delivery type column with descriptions assigned to each delivery code using a CASE expression. Delivery rates are then associated with each delivery code using a WHERE expression to assign different rates to selected codes.

A primary key is next added to the *shipping_new* table to prepare it for the foreign key relationship. An ALTER statement is then issued against the *orders_new* table to add a FOREIGN KEY constraint, linking its delivery code to the delivery code column of the *shipping_new* table. Each of the constraints associated with the *orders_new* table has a user message associated with it, overriding the SAS error message normally generated when the constraint is violated. The primary keys in the *shipping_new* and *stock_new* tables must be created before the FOREIGN KEY constraints in the *orders_new* table can be generated.

From this point on, the delivery code for every order entered into the *orders* table is checked against the *shipping_new* table. Only those rows that contain a delivery code that is in the *shipping_new* table will be added to the *orders_new* table. The foreign key relationship between the *orders* and *currency_new* tables serves to validate the currency code of an order. Only currency codes currently in the *currency_new* table can be specified on incoming rows to the *orders_new* table.

**Tip:** The steps used to create the shipping_new table can be applied to tables used to simulate the PROC FORMAT procedure. The shipping_new table associates a label with each delivery code in the orders_new table in the same fashion as PROC FORMAT.

This strategy can also be applied to data warehouse ETL processes. For example, tables can be created to remap codes, store formulae for modifying values, or calculating segments. Table joins are then used to transform source data to a common form for loading into data warehouse tables.

Next an index is created for the orders_new table and a view called neworders is built to join all of the tables. The view takes the descriptive information relating to the delivery code from the shipping_new table, rather than reporting the code itself. The view contents are included in the second example in this section. Notice that the labels and formatting specified when the tables were created or in an ALTER statement are used in the view report.

The shipping_new table is modified to remove one of the entries in the shipping_new table, and the entries in the stock_new table are updated. The delCode column of the shipping_new table is part of a foreign key relationship. As a result, the orders table is updated automatically when the changes are made to the shipping_new table.

The foreign key relationship between shipping_new and orders_new in the delivery code column prevents a new order with a delivery code that does not exist in the shipping_new table to be entered. When the foreign key was created, a user message was attached to it. The user message is displayed in the SAS log when the INSERT statement fails. The portion of the SAS log with the INSERT statement and the message is shown in the third example in this section.

The orders_new table is shown in the fourth example after the changes to the shipping_new table were applied. The delCode value in the orders_new table for the book entitled Unconventional Treatments, with a product code (prodcode) 400102, has been set to null. The null value replaces GRN because the GRN value was deleted from the shipping_new table. In addition, the delCode value for product code 200145, Space Sciences, reflects the change from EXE to EX2 made to the shipping table.

The view after all updates have been applied is shown in the fifth example. Notice that the entry for product code 400102, Unconventional Treatments, is missing from the view. An outer join is required to retrieve rows in the orders table whose delCode column values do not match the shipping_new table. The view must be dropped and recreated using a different join expression in order to retrieve the row associated with product code 400102. However, each of the changes made to the tables, including the new title in the stock_new table, are included in the view. Views are regenerated when they are queried, taking the current data from each of the tables involved in the view.
