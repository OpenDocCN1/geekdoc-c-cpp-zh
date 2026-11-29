
When the query is re-executed, SQLOBS has a value of 6, which is the number of rows returned from the first execution of the statement in the same SQL block. In order to avoid this situation, a SELECT statement against the table should be executed before the assignment of the numbered list of macro variables. In the next example another SELECT statement is added to the query, setting the SQLOBS value correctly for the rest of the program.

**Tip:** To ensure that the correct row count for a table is stored in SQLOBS, issue a SELECT statement against the table immediately prior to the execution of the macro. The NOPRINT option can be added to this SELECT statement to eliminate output.

**Caution:** A QUIT statement terminating the SQL Procedure will reset the SQLOBS value.

```sas
libname bluesky "C:\mydata\bluesky bookstore\";
PROC SQL;

SELECT    count(category)
FROM      bluesky.stock s, bluesky.orders o
WHERE     s.prodcode = o.prodcode
GROUP BY category;

SELECT    category, count(s.category), sum(s.stock),
          sum(o.totsale), sum(o.quantity)
INTO      :cat1 - :cat&sqlobs, :cnt1 - :cnt&sqlobs, :stk1 -
          :stk&sqlobs,
          :sale1 - :sale&sqlobs, :qnty1 - :qnty&sqlobs
FROM      bluesky.stock s, bluesky.orders o
WHERE     s.prodcode = o.prodcode
GROUP BY category;

%macro bookcat;
%let space = *****;
%do i=1 %to &sqlobs;
  %put Category &i= &&cat&i,
  Number of books = &&cnt&i,
  Total stock = &&stk&i;
  %put &space Total sales = $ &&sale&i
  &space Total quantity sold = &&qnty&i;
  %put;
%end;
%mend;

%bookcat
```

### SAS log:

```
Category 1= arts, Number of books = 7 , Total stock = 3855
***** Total sales = $ 15428.75 ***** Total quantity sold = 3760

Category 2= computer, Number of books = 6 , Total stock = 5250
***** Total sales = $ 81190 ***** Total quantity sold = 2529

Category 3= engineering, Number of books = 5 , Total stock = 12350
***** Total sales = $ 370327 ***** Total quantity sold = 7620

Category 4= general, Number of books = 6 , Total stock = 1600
***** Total sales = $ 13369.2 ***** Total quantity sold = 1190

Category 5= medicine, Number of books = 9 , Total stock = 6000
***** Total sales = $ 196333.8 ***** Total quantity sold = 4140

Category 6= science, Number of books = 6 , Total stock = 3400
***** Total sales = $ 60562.5 ***** Total quantity sold = 1895
```

**Tip:** SQLOBS is set to zero under the following circumstances:

- At the start of a PROC SQL session.
- An INSERT, DELETE, SELECT, or UPDATE statement fails to access rows in a table.
- INSERT, DELETE, SELECT, or UPDATE statement failure due to syntax errors.

## SQLRC

The SQLRC variable contains a code returned from the execution of an SQL procedure statement indicating its success or failure. The table below summarizes the values and meanings of each.

| SQLRC value | Meaning | SQL statement executed? |
|---|---|---|
| 0 | Successful completion of SQL statement without errors or warnings. | Yes |
| 4 | Warning issued | Yes |
| 8 | Error encountered | No |
| 12 | Internal error encountered. Report to SAS Institute. | No |
| 16 | User error encountered at runtime. | No |
| 24 | System error encountered at runtime. | No |
| 28 | Internal error encountered at runtime. Report to SAS Institute | No |

SQLRC values of 16 are difficult to debug through the use of a VALIDATE statement because they are encountered at runtime. The next example contains a query that reports valid syntax when the VALIDATE statement is added to the `SELECT` statement. However, when this query is run the subquery returns more than one value and an error message is reported in the SAS log.

**SAS log:**

```
 974  LIBNAME bluesky "C:\mydata\bluesky bookstore";
 975  PROC SQL;

 976  VALIDATE
 977  SELECT *
 978  FROM bluesky.orders
 979  WHERE prodcode = (SELECT prodcode
 980                   FROM bluesky.stock
 981                   WHERE yrpubl = 2002);
 NOTE: PROC SQL: statement has valid syntax.

 982
 983  SELECT *
 984  FROM bluesky.orders
 985  WHERE prodcode = (SELECT prodcode
 986                   FROM bluesky.stock
 987                   WHERE yrpubl = 2002);
 ERROR: Subquery evaluated to more than one row.
```

System errors are also exposed only at runtime because they involve system resources such as disk space that are accessed only when the statement is executed.

## SQLOOPS

The `SQLOOPS` variable is updated with each pass through the `PROC SQL` process. It is related to the `LOOPS` option in the `PROC SQL` statement. Although the `SQLOOPS` variable can be used in much the same way as the `SQLOBS` to assign macro variable sequences, its use requires care. Each loop through the process increments the `SQLOOPS` variable. As a result, the values far exceed the number of rows produced by the report.

Consider the next example. There are 30 rows in the `orders` table, yet the `SQLOOPS` variable is assigned a value of 80. The execution of the `SELECT` statement would involve 80 passes through the process.

**Tip:** Checking the value of SQLOOPS can sometimes assist in determining whether one SQL query is more efficient than another. If you also add the _METHOD option specified in the PROC SQL invocation statement, the execution plan for each query can be viewed in the SAS log.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC sql;

SELECT count(invoice)
   FROM bluesky.orders;
%put Number of loops = &SQLOOPS;
```

### SAS log:

```
Number of loops = 57
```

The SQLOOPS variable can be used to limit a query from consuming excessive computer resources. This can be very helpful with interactive SQL queries that may be incorrectly built. For example, a user may forget to include a criterion in a WHERE clause joining two or more tables. If the tables were very large, the Cartesian join process would take excessive time.

In the next example the number of rows in the *stock* table is retrieved from the *tables* dictionary table and is assigned to a macro variable *rownum*. Alternatively, a count function could have been issued against the *stock* table. The *rownum* variable is used to set the maximum number of loops or passes for the subsequent SELECT statement.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL;

SELECT nobs
   INTO :rownum
   FROM dictionary.tables
   WHERE memname = 'STOCK' and libname = 'BLUESKY';
QUIT;

PROC SQL loops = &rownum;
SELECT *
   FROM bluesky.stock,
        bluesky.orders;
```

### SAS log:

```
NOTE: The execution of this query involves performing one or more Cartesian
      product joins that can not be optimized.
NOTE: PROC SQL statement interrupted by LOOPS=30 option.
```

**Tip:** The above query obtains the number of observations in the stock table from the tables dictionary table. Dictionary tables are discussed in detail later in this chapter.

Although this option may be useful to prevent endless processing, the LOOPS value must be such that legitimate processing is not stopped. The %EVAL function can be used with the rownum macro variable value to generate a LOOPS value that is a multiple of the number of rows in one of the source tables.

In the next example, the rownum variable value is multiplied by 10 to provide the loop limit rather than relying on a count from the stock table.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL loops = %EVAL(&rownum*10);

SELECT *
FROM bluesky.stock,
     bluesky.orders;
```

### SAS log:

```
NOTE: The execution of this query involves performing one or more Cartesian
      product joins that can not be optimized.
NOTE: PROC SQL statement interrupted by LOOPS=300 option.
```

Macro programs can also benefit from a check for excessive loops. In the next example a limit of 500 is placed on the loops for the SQL procedure. Within the macro bookcat, a check has been added to ensure that the SQLOBS value is less than the loop limit.

**Tip:** The LOOPS= n option added to the PROC SQL statement in the previous example restricts all subsequent SQL statements to n iterations. It is very helpful when developing complex programs, especially those that use large tables or data sets. The automatic variable _N_ available in a DATA step works the same way, limiting the number of iterations or loops through a DATA step.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL loops = 500;

SELECT category, count(s.category)
FROM bluesky.stock s, bluesky.orders o
WHERE s.prodcode = o.prodcode
GROUP BY category;
```
