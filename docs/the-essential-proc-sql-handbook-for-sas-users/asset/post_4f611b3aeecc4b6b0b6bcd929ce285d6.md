
**Tip:** Assigning a SAS date format using SASDATEFMT ensures that dates are handled properly by the database. When working with date values, test your INSERT statements to ensure accurate results. Consider setting DBCOMMIT to a value that prevents the changes from being made permanent until after you have reviewed the new rows. A SELECT statement may be issued after the INSERT statement to view the newly inserted rows even though they are not yet committed. In the above example, the changes are not committed to the database until the QUIT statement is executed.

## ROLLBACK and COMMIT

The ROLLBACK and COMMIT statements are not supported by PROC SQL. In order to use these statements, you must submit them to a DBMS via a SQL Pass-Through Facility EXECUTE statement.

The next example shows some of the differences between SAS/ACCESS and SQL Pass-Through Facility. In this example a connection is made to an Oracle database as the user *scott* to create a new *orders* table in his schema and add rows to that table. Notice that the CREATE TABLE statement includes data types such as VARCHAR2 and NUMERIC that are specific to Oracle. In addition the INSERT statement includes the order date in a format understood by Oracle; there is no need to add a SASDATEFMT option. The first row is inserted and a COMMIT is executed; a second row is then inserted followed by a ROLLBACK.

```sql
PROC SQL;
CONNECT to oracle as orablue(user=scott password=tiger
      path=master);

EXECUTE( CREATE table neworder (
    prodCode    varchar2(10) ,
    ord_date    date,
    quantity    numeric,
    totsale     numeric,
    currency    varchar2(3),
    delCode     varchar2(3),
    clientNo    numeric,
    invoice     varchar2(10))
  ) by orablue;

EXECUTE( INSERT into neworder
values('200145','12apr2004',700,39375,'USD','EXE',2010,'0404
12-01')
) by orablue;
EXECUTE( COMMIT) by orablue;

EXECUTE( INSERT into neworder
values('200507','08apr2004',20,1490,'SGD','EXP',4008,'040408
-01')
) by orablue;

EXECUTE( ROLLBACK) by orablue;

SELECT *
FROM CONNECTION TO orablue
(SELECT *
FROM neworder);

DISCONNECT from orablue;
```

The output of the SELECT statement is shown following. Only the first row is in the table because the second INSERT statement was rolled back. The rollback affected only the second INSERT statement because a rollback undoes only the statements issued since the last COMMIT statement.

| PRODCODE | ORD_DATE | QUANTITY | TOTSALE | CURRENCY | DELCODE | CLIENTNO | INVOICE |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 200145 | 12APR2004:00:00:00 | 700 | 39375 | USD | EXE | 2010 | 040412-01 |

**Tip**: The UNDO_POLICY option provides some of the functionality of the ROLLBACK statement when errors occur during table updates. Refer to Chapter 2, "Working with PROC SQL," for more information on PROC SQL options.

## VALIDVARNAME option

In previous versions, database column names greater than 8 characters in length were automatically truncated. However, since SAS Version 8 variable names of up to 32 characters have been allowed. If you are using PROC SQL statements written for SAS Version 6 or 7, referencing variable names of more than 8 characters stored with the view are not interpreted correctly in SAS Version 9.

The VALIDVARNAME option is used to control the SAS version variable naming rules that are to be applied to SQL statements used in SQL Pass-Through Facility during the session.

*General form:*

```
options VALIDVARNAME= V7 | V6 | UPPERCASE | ANY
```

The V7 setting is the default for all versions of SAS since SAS Version 7. This setting maps column names in database tables accessed through the SQL Pass-Through Facility to a valid SAS Version 7 name. The rules applying to names in SAS Version 7 are described as follows:

- Up to 32 alphanumeric characters and the underscore (_) are allowed in names.
- Mixed case is allowed.
- Names must begin with either a character or an underscore.
- Any non-SAS characters are mapped to underscores (_).
- If truncation results in two or more identical column names, each of the duplicated names is appended with a counter (0,1,2,...) to create a unique name.

### VALIDVARNAME=UPPERCASE

This setting causes all column names referenced in SQL statements to be converted to uppercase when passed to the database.

### VALIDVARNAME=ANY

The ANY setting allows the SQL Pass-Through Facility statements to reference column names that do not conform to the SAS naming conventions. DBMS column names incorporating symbols other than the underscore are interpreted by SAS as valid names when this setting is applied.

**Tip:** If you encounter problems processing a view created in a previous version, use a DESCRIBE VIEW statement. The PROC SQL statements originally used to create the view will be displayed, allowing you to easily recreate the view.

## Optimizing PROC SQL performance

Certain operations are passed directly to a DBMS for processing in order to optimize performance of the SQL procedure. When the DBMS processes the SQL statement, only the resulting rows, rather than the entire table, are passed to the SAS session.

Tip: Use the SASTRACE=',,,D' system option to obtain information on whether all or part of an SQL statement was processed by SAS or passed to the DBMS for processing. The trace information can be directed to a file with the SASTRACELOC=filename option:

```
OPTIONS sastrace=',,,D' sastraceloc=dblog
```

If a libref referencing a DBMS is established on a LIBNAME statement or a USING clause is included in an SQL statement, processing may pass to the DBMS. The conditions under which either the DBMS or SAS takes control of processing are summarized as follows:

- All DBMS-specific statements submitted through the SQL Pass-Through facility are processed by the DBMS and not by SAS.
- If SAS/ACCESS can translate a SAS statement into DBMS-specific SQL, the statement is processed by the DBMS.
- A SELECT statement containing an INTO clause is processed by SAS.
- If the DISTINCT operator is specified in a SELECT clause, it is processed by the DBMS. The unique rows are returned to SAS for further processing.
- WHERE clause processing is done by SAS whenever possible.
- If a PROC SQL statement includes data set options, SAS processes the statement.
- If a SELECT statement is written such that it requires remerging of summary statistics, SAS will process the statement.
- UNION joins are processed by SAS.
- Truncated comparisons are processed by SAS.
- If some but not all functions included in a SELECT statement with a USING clause can be passed to a DBMS for processing, the remaining functions may be translated into DBMS-specific functions in order to allow all functions to be passed to the DBMS.

**Tip:** Review your results carefully if one or more of the columns in your DBMS tables contain NULL values. A DBMS may ignore NULL values when a WHERE clause is processed whereas SAS does not. Refer to the section above on NULL values for more information.

## Passing functions to a DBMS

All ANSI-standard functions, such as MAX, COUNT, and MEAN can be passed to a DBMS directly by SAS. In some cases, SAS can translate a SAS-only function into an equivalent function known to the DBMS. For example, a SAS UPCASE function is translated into an UCASE function in DB2 and an UPPER function in Oracle.

**Tip:** A summary of the ANSI-standard functions versus SAS functions is included earlier in this appendix. For details on functions that can be translated into DBMS-specific functions, refer to the Base SAS documentation for your database.

## Passing joins to a DBMS

Performance can be improved when two or more table joins are processed by a DBMS and only the results are passed to the SAS session. Only those rows in the joined tables that meet the join criteria are returned to the session rather than all rows in each of the tables.

Inner joins between two or more tables residing in a DBMS can be processed by the DBMS. Outer joins, on the other hand, must either support ANSI outer join syntax or meet the conditions described in the table below.

| DBMS | Conditions for outer join |
| --- | --- |
| Informix | Outer joins between only two tables |
| SQL Server and ODBC | Query containing outer joins between two or more tables does not also include inner joins |
| Sybase | Query containing outer joins between two or more tables does not also include a WHERE clause |
