
| prod Code | ord_date | quantity | totsale | currency | del Code | clientNo | invoice |
|---|---|---|---|---|---|---|---|
| 400128 | 11APR03 | 200 | 6800 | EUR | UPS | 7008 | 030411-01 |
| 100145 | 10MAR04 | 180 | 11700 | EUR | EXP | 7008 | 040310-01 |
| 600489 | 12APR04 | 25 | 137.5 | EUR | EX | 7008 | 040412-03 |
| 500116 | 23JUL04 | 400 | 13600 | EUR | EXP | 7008 | 040323-04 |
| 500890 | 23NOV04 | | 13000 | EUR | UPS | 7008 | 041123-01 |
| 300678 | 23NOV04 | 300 | 7000 | EUR | UPS | 7008 | 041123-02 |

The UNDO_POLICY=REQUIRED option is in effect for INSERT statements to ensure that partially successful INSERT statements cannot insert a partial row in a table. All successful data is rolled back or deleted from the table when an error in the INSERT statement is encountered.

If we attempt to insert all of the rows in a single INSERT statement, the UNDO_POLICY option causes a different outcome. In the previous example, two of the three INSERT statements were successful. However in the next example none of the rows is inserted because all of the rows are part of the same INSERT statement. All of the data successfully inserted by the first two VALUES clauses is rolled back when an error is encountered in the third VALUES clause.

> **Tip:** In the previous example, the third INSERT statement specified that the VALUES clause defined values for only three of the columns in the ORDERS table. In this example, missing values would have to be included in the VALUES clause for the row to correct the error.

```sql
LIBNAME bluesky 'c:\mydata\bluesky bookstore\';
INSERT into bluesky.orders
VALUES('500890','23Nov2004'D,,13000,'EUR','','7008','041123-01')
VALUES('300678','23Nov2004'D,300,7000,'EUR','UPS',7008,'041123-02')
VALUES('300678','23Nov2004'D,'041123-02');

SELECT *
FROM bluesky.orders
WHERE clientno=7008;
```

SAS log:

```
13788 PROC SQL;
13789    INSERT into blueSky_orders
13790    VALUES ('500890', '23Nov2004'D, , ,13000, 'EUR', '', '7008', '041123-01')
13791    VALUES ('300678', '23Nov2004'D, 300, 7000, 'EUR', 'UPS', '7008', '041123-02')
13792    VALUES ('300678', '23Nov2004'D, '041123-02');
13793    ERROR: VALUES clause 3 attempts to insert fewer columns than specified
         after the INSERT table name.
         ERROR: Value 3 of VALUES clause 3 does not match the data type of the
         corresponding column in the object-item list (in the SELECT
         clause).
```

| prod Code | ord_date | quantity | totsale | currency | del Code | clientNo | invoice |
|---|---|---|---|---|---|---|---|
| 400128 | 11APR03 | 200 | 6800 | EUR | UPS | 7008 | 030411-01 |
| 100145 | 10MAR04 | 180 | 11700 | EUR | EXP | 7008 | 040310-01 |
| 600489 | 12APR04 | 25 | 137.5 | EUR | EX | 7008 | 040412-03 |
| 500116 | 23JUL04 | 400 | 13600 | EUR | EXP | 7008 | 040323-04 |

**Tip:** If an `INSERT` statement is attempting to insert more than one row into a table and an error is encountered, all of the successful inserts are deleted or rolled back. In this example, all of the rows in the existing *stock* table are being inserted into the *newstock* table as part of a single `INSERT` statement. As a result, if even one problem data value is encountered none of the rows is inserted.

Care must be taken when inserting new rows into tables if integrity constraints have been defined for the table or the table is related to another table through a referential constraint.

In the next example an `INSERT` statement for a new book title in the *stock* table is shown together with the SAS log error message. The new entry violates several constraints. First, the stock amount does not meet the minimum set out in the check constraint associated with this column. Second, the `PRIMARY KEY` constraint is violated because the new ISBN value exists in the *newstock* table. Third, the print code of H does not exist in the *newprint* table, resulting in a violation of the `FOREIGN KEY` constraint. Notice that the SAS log reports only the first violation encountered, not all three. In addition, it reports that any inserts that were successfully entered are backed out because the `UNDO_POLICY=REQUIRED` option is set by default.

**Tip:** Only one constraint violation is reported in the SAS log even if several constraints are violated by the INSERT or UPDATE statement.

```sql
insert into newstock
values ('1-7890-1267-8', 'Alternative therapies', 'Brown',
        'Thomas', 'medicine', 'H',
        5, 1980, '123444', 10.0);
```

SAS log:

```
ERROR: Add/Update failed for data set WORK.NEWSTOCK because data value(s) do not comply with integrity constraint _CR0001_
NOTE: This insert failed while attempting to add data from VALUES clause 1 to the data set.
NOTE: Deleting the successful inserts before error noted above to restore table to a consistent state.
```

**Tip:** By default, if an integrity constraint is violated, the entire statement fails and none of the rows specified in the INSERT statement is saved to the table.

In the next example, the same entry is made but with a different ISBN and stock value; the reprint value remains the same. Notice that the SAS log reports the message specified with the MESSAGE= option when the FOREIGN KEY constraint was created rather than the usual error message. Because the message type was set to user, the specified message overrides the entire SAS error message.

```sql
insert into newstock
values ('1-7890-7888-1', 'Alternative therapies', 'Brown', 'Thomas',
        'medicine', 'H',
        10, 1980, '123444', 10.00);
```

SAS log:

```
ERROR: Violates Foreign Key - check reprint value.
NOTE: This insert failed while attempting to add data from VALUES clause 1 to the data set.
NOTE: Deleting the successful inserts before error noted above to restore table to a consistent state.
```

**Tip:** Adding an optional message to an integrity constraint enables a user to understand why an INSERT or UPDATE statement in a table failed. Set MSGTYPE=USER to replace the entire SAS error message with your message. Otherwise, the message associated with the constraint is written to the SAS log together with the usual SAS error message:

```
ERROR: Violates Foreign Key - check reprint value.
Observation was not added/updated because a
matching primary key value was not found for
foreign key _FK0001_.
```

### Insertion of one or more rows from an existing table

*General form:*

```
INSERT INTO <libref>.<table-name> (<column list>)
        <query> ;
```

This form of the INSERT statement adds one or more rows from an existing table to another table. An SQL query is used to select data from an existing table for the columns in the new rows.

**Tip:** If the query does not return any rows, then the INSERT statement will not add any rows to the table; a row of null values cannot be added to a table.

### Guidelines

-   The order of the columns listed in the SELECT clause of the query must match the column order of the table into which the data is inserted.
-   All valid queries can be used; however, the ORDER BY clause cannot be added to the query.
-   Indexes associated with the table are not updated until all new rows have been added.

**Tip:** If you are entering many new rows of data into a table with one or more indexes using the INSERT INTO and VALUES statements you might consider inserting your rows into a temporary table. The new rows can then be added from the temporary table into the final table using an INSERT INTO SELECT statement, delaying index updates until all rows have been entered.

The next example shows the query form of the INSERT statement used to populate a new table called *ordsmy*. The table is first created, and then the INSERT statement adds rows of selected data from the *orders*, *client* and *currency* table. The contents of the new table are included in the example.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
CREATE table bluesky.ordsmry
(company char(25) label='Company',
ord_date date format=DATE9. label='Order Date',
contact varchar(20) label = 'Contact',
totsale num format=dollar10.2 label='Total Sale',
currency char(3) label = 'Currency',
exchrate num format=10.4 label='Exchange Rate');
INSERT into bluesky.ordsmry
SELECT c.company, o.ord_date,
compress(c.cont_fst)||'||'||compress(c.cont_lst),
o.totsale, o.currency, cn.exchrate
FROM bluesky.client c, bluesky.orders o,
bluesky.currency cn
WHERE c.clientno = o.clientno
and o.currency = cn.currency
and month(cn.cur_date) = month(o.ord_date);
SELECT *
FROM bluesky.ordsmry;
```

| Company | Order Date | Contact | Total Sale | Currency | Exchange Rate |
|---|---|---|---|---|---|
| Chicago State University | 12APR2004 | Holee Davis | $39,375.00 | USD | 1.0000 |
| Chicago State University | 12APR2004 | Holee Davis | $41,820.00 | USD | 1.0000 |
| Cosmos 2000 | 11APR2003 | Curtiss Jennings | $6,800.00 | EUR | 0.9208 |
| Heymann's | 10APR2004 | Gary Smith | $797.50 | EUR | 0.9208 |
| Cosmos 2000 | 12APR2004 | Curtiss Jennings | $1,350.00 | EUR | 0.9208 |
| National University of SI | 08APR2004 | John Clements | $1,490.00 | SGD | 1.7771 |
| University of Adelaide | 11APR2003 | Emily Baird | $8,750.00 | AUD | 1.6398 |
| University of Adelaide | 12APR2003 | Emily Baird | $4,450.00 | AUD | 1.6398 |
| University of Texas | 06MAY2003 | Alice Eagleton | $2,175.00 | USD | 1.0000 |
| University of Texas | 06MAY2003 | Alice Eagleton | $32,875.00 | USD | 1.0000 |
| University of Texas | 06MAY2003 | Alice Eagleton | $20,700.00 | USD | 1.0000 |
| Chicago State University | 05MAY2004 | Holee Davis | $8,500.00 | USD | 1.0000 |
| Hoeffers Booksellers | 12MAY2004 | Marge Wallace | $17,940.00 | EUR | 0.8656 |
| National University of SI | 11MAY2004 | John Clements | $2,150.00 | SGD | 1.7357 |
| Chicago State University | 07JUN2004 | Holee Davis | $8,500.00 | USD | 1.0000 |

*continued on the next page*
