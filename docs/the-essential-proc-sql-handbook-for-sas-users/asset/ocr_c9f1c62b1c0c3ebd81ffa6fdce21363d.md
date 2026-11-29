# **Using SAS data set options with PROC SQL**

In addition to SAS system options and SQL procedure options, most of the SAS data set options can also be applied to tables and views referenced in an SQL statement. Data set options such as RENAME=, OBS=, KEEP=, and DROP= provide additional functionality within SQL statements.

Data set options are specified immediately following a table on the FROM clause of a SELECT statement. They can also be applied to both stand-alone SELECT statements and those that are used in conjunction with CREATE TABLE or CREATE VIEW statements.

The code below gives an example of a SELECT statement using data set options OBS= and DROP=. The OBS= option is used to limit the number of rows retrieved to three while the DROP= option is used to limit the reported columns.

```
```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";

SELECT *
FROM bluesky.orders(obs=3 drop=delcode);
```
```

| prod_code | ord_date | quantity | tolsale | currency | clientNo | invoice |
|---|---|---|---|---|---|---|
| 100340 | 09JAN03 | 800 | 14400 | CAD | 8003 | 030109-01 |
| 100340 | 12JUN04 | 20 | 360 | CAD | 8003 | 042122-01 |
| 100345 | 10MAR04 | 180 | 11700 | EUR | 7008 | 040310-01 |

**Tip:** The DROP= data set option is great when you want to report all but a few columns from a table with many columns. Without the DROP= option, each column to be included in the report would have to be listed on the SELECT clause.

In the code below, a new orders table is created in the WORK library using the orders table from the BLUESKY library as a source of both structure and data. The OBS data set option limits the number of rows taken from the original table for the new table to ten. The DROP option causes the currency and delivery code (delcode) columns in the original table to be excluded from the new table. Neither of these options has an impact on the original table; only the newly created table is affected.