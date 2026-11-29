
Oracle, which does not support ANSI-standard outer join syntax, is an exception; outer joins between two or more tables can be passed to an Oracle database for processing. The Oracle-specific syntax for the outer join is generated from the PROC SQL query when it is passed to the database.

Even if your join meets the guidelines, it may not be processed by the DBMS. A DBMS may reject the SQL syntax generated for one or more reasons, not all of which are obvious. The LIBNAME statement prevents successful processing. Transfers to a DBMS may fail for reasons such as the following:

- A join between tables stored in different databases cannot be passed to the database for processing. If your query includes librefs from more than one LIBNAME statement referencing a DBMS, the connection parameters such as server and user ID must be the same.
- LIBNAME statements that include options that affect controls such as locking also prevent the query from passing to the DBMS. Give careful consideration to the performance impact before specifying controls.
- Joins will also not pass to a DBMS for processing if data set options are specified in your query, because such options are foreign to a database.

**Tip:** If your query is not passed to the DBMS for processing despite meeting all of the conditions, add %PUT %SYSDBRC and %PUT %SUPERQ(SYSDBMSG) into your program to obtain the DBMS error return code and its meaning. Although %PUT &SYSDBMSG can also be used, %SUPERQ masks any special characters that might be returned from the DBMS. More information on macro variables is included in Chapter 7, “Building Interactive Applications.”

## DIRECT_SQL option

The LIBNAME option DIRECT_SQL can be set to prevent all or parts of SQL statement processing from passing to a DBMS. By default, DIRECT_SQL=YES results in PROC SQL attempting to pass SQL statements to the database for processing. Settings available for this option are summarized in the following table.

| DIRECT_SQL setting | Effect |
| :--- | :--- |
| NO | SQL joins are not passed to the DBMS; however, other SQL statements can be passed to the DBMS. |
| NONE | All SQL is processed by SAS. |
| NOFUNCTIONS | SAS handles all functions; other operations or clauses in the SQL statement may be passed to the DBMS for processing. |
| NOMULTIOUTJOINS | SAS handles outer joins involving more than 2 tables; outer joins with two tables are passed to the DBMS for processing. |
| NOGENSQL | SAS handles the entire SQL statement. |
| NOWHERE | SAS handles the WHERE clause of the SQL statement; other clauses may be passed to the DBMS for processing. |
| YES | DEFAULT; joins that meet the conditions discussed above are submitted to the DBMS for processing. |

In many cases the DIRECT_SQL setting is used to prevent PROC SQL from attempting to pass queries to a DBMS that cannot be processed by that DBMS. For example, DIRECT_SQL=NOMULTIOUTJOINS might be used to allow outer joins between two tables to be passed to Informix but not outer joins between more than two tables. If you recall from the table preceding the one above, Informix will reject outer joins involving more than two tables.

The DIRECT_SQL option might also be set to NOWHERE if indexes that would improve the performance of a WHERE clause are available locally but not in the database.

## DBINDEX, DBKEY and MULTI_DATASRC_OPT options

If a join cannot be passed to a DBMS for processing, individual queries for each of the tables involved in the join are run by SAS when it processes the join. By default, SAS reads an entire DBMS table before it processes a join between a DBMS table and a SAS data set. For large DBMS tables, the DBKEY, DBINDEX and MULTI_DATASRC_OPT options cause a subset of the DBMS data to be retrieved for the join. As a result, they may improve performance for joins between large DBMS tables and smaller SAS tables.

**Tip:** The default value for DBINDEX is database specific. DBINDEX is not available for DB2 OS/390.

If DBINDEX=YES is specified as a LIBNAME, data set, or PROC SQL option, a search is made for all indexes in the tables joined in the query. SAS evaluates each index to determine if it is suitable. If an index with the same attributes as the join column(s) exists, it is used by PROC SQL.

**Tip:** If an appropriate index is known to exist, it can be specified directly with DBINDEX='index-name'.

The DBKEY data set option specifies a key column in a join table in the FROM clause. SAS checks the DBMS table for values matching the key column and only those rows are returned to SAS for processing. The DBKEY data set option is best applied to a small table with an index associated with the key column.

**Caution:** DBINDEX and DBKEY can degrade performance. Both should be used only when indexes are available. DBKEY is preferred over DBINDEX because DBINDEX must access the system tables to locate all available indexes. Consider using MULTI_DATASRC_OPT rather than DBKEY as it may provide better performance.

The MULTI_DATASRC_OPT = IN_CLAUSE option creates an IN clause from the unique values in the smaller table. The values in the IN clause are then used to restrict the rows retrieved from the DBMS.

The DBINDEX and DBKEY options are mutually exclusive; DBKEY takes precedence over DBINDEX. If MULTI_DATASRC_OPT and DBKEY are both specified, MULTI_DATASRC_OPT overrides DBKEY. The DBCONDITION option overrides all of these options.

## DBCONDITION option

This option causes selection criteria in a CREATE VIEW statement to be passed to the DBMS for processing. The WHERE clause of the SELECT statement associated with the view is specified as the value of DBCONDITION.

In the example following a view is created from the *orders* table created in the SQL Server database Bluesky in an earlier example. The WHERE clause specified on the DBCONDITION option is passed directly to the database for processing. The database is also directed to translate the order date (ord_date) into a SAS date format.

```sql
PROC SQL;
CREATE VIEW recent_orders as
    SELECT prodcode "Product Code" , ord_date "Order Date" ,
           quantity "Quantity", totsale "Total Sale", currency
           "Currency",
           delcode "Delivery Code" ,clientno "Client Number"
    FROM   sqlsrvr.orders
           (DBCONDITION= "WHERE ord_date > '01JAN2004'"
            sasdatefmt=(ord_date='date9.'))
    USING LIBNAME sqlsrvr ODBC datasrc='bluesky' user=wayne
           password=john;

    SELECT *
    FROM   recent_orders;
```

| Product Code | Order Date | Quantity | Total Sale | Currency | Delivery Code | Client Number |
|---|---|---|---|---|---|---|
| 600125 | 10MAR2004 | 100 | 1250 | SGD | EXP | 4008 |
| 200507 | 08APR2004 | 20 | 1490 | SGD | EXP | 4008 |
| 300456 | 10APR2004 | 55 | 797.5 | EUR | EXP | 6090 |
| 200145 | 12APR2004 | 700 | 39375 | USD | EXE | 2010 |

**Tip:** If DBCONDITION is specified, both DBINDEX and DBKEY are ignored.

## Chapter 2: Working with PROC SQL

### PROC SQL concepts

- PROC SQL can be used to create, maintain, and report from tables and other objects such as views stored in either SAS permanent or work libraries or within a relational database.
- When working within a database, users require appropriate database privileges.

### Table structure

- Tables are defined with one or more columns and hold rows of data. They are synonymous with SAS data sets.
- Indexes and constraints can be applied to one or more columns in a table.
- Tables may be created in an RDBMS or in a SAS permanent or WORK library. Tables are accessed through PROC SQL, Base SAS, and other SAS procedures. To create and access RDBMS tables, the user must have appropriate authority.

### Constraints

- There are several types of constraints that can be applied to one or more columns in a table. PROC SQL can be used to build constraints on tables stored in an RDBMS or in a SAS permanent or work library. In order to apply constraints to an RDBMS table, the user must have appropriate authority.
- A primary key is composed of one or more column values that uniquely identify a row in a table.
- A foreign key enforces a relationship between common column values in two or more tables. If a foreign key relationship is built between two columns stored in different tables, then only values that occur in that column in each of the tables are allowed.
- A UNIQUE constraint can be added to a column in a table to prevent the occurrence of duplicate values in that column.
- A CHECK constraint is used to check incoming column values against a criterion.
- A NOT NULL constraint prevents null or missing values from being input into a column.

### PROC SQL versus SAS DATA step

- PROC SQL accomplishes many of the same tasks of traditional SAS DATA steps and procedures. However, the number of statements and procedure calls may be significantly reduced.

### PROC SQL naming convention

- The SAS naming convention applies to PROC SQL; however, thought must be given to the ANSI standard reserved words.
- Table names, column names, and aliases can be assigned names of up to 32 characters including alphanumeric characters and the underscore.
- Allowed names for tables, columns, and aliases within a database are impacted by the reserved word list of an RDBMS. The reserved word list depends on how closely the database system adheres to the ANSI standard.
