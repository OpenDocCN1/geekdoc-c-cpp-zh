| Table name: ORDERS |
|---|
| invoice | prodcode | clientno |
|---|---|---|
| 030207-01 | 300456 | 1001 |
| 030506-01 | 300680 | 1001 |
| 030506-01 | 400178 | 1001 |
| 030506-01 | 500120 | 1001 |

| Table name: CLIENT |
|---|
| clientno | Company |
|---|---|
| 1001 | University of Texas |
| 2010 | Chicago State University |
| 3007 | Heffers Booksellers |
| 4008 | National University of Sydney |

![](bbox=[0.09, 0.25, 0.92, 0.34])

| Table name: STOCK |
|---|
| isbn | prodcode |
|---|---|
| 1-7890-1072-1 | 300678 |
| 1-7890-2878-7 | 300456 |
| 1-7890-1256-2 | 300289 |
| 1-7890-5477-x | 300680 |

| Table name: ADDRESS |
|---|
| clientno | address |
|---|---|
| 1001 | 6015 Pine Street |
| 2010 | 951 South King Drive |
| 3007 | 200 Trinity St. |
| 4008 | 6D Lor Ampas |

![](bbox=[0.09, 0.52, 0.92, 0.6])

Often primary to foreign key links are referred to as a parent/child relationship; a value cannot exist in the column of the child table unless a similar value is stored in the parent table.

The following gives an example of SQL statements creating two tables, *orders* and *stock*. The product code (prodcode) column (the PRIMARY KEY constraint in the stock table) is used to enforce the values of the product code column in the orders table through a foreign key. Notice that the columns in both tables that are part of the referential integrity constraint have the same data type.

```
CREATE table stock (
    ISBN char(13),
    title char(50),
    auth_fst char(10),
    auth_lst char(15),
    category char(20),
    reprint char(1),
```