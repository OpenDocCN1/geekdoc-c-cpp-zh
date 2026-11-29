
```sas
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';

SELECT stock.prodcode "Product Code" format=$15.,
       stock.auth_lst "Author" format=$15.,
       avg(orders.quantity) as mqty "Average Quantity"
              format=6.0,
       avg(stock.price) as mprice "Average Price"
              format=comma10.2,
       sum(orders.quantity*stock.price) as smprice
              "Quantity * Price" format=comma10.2
FROM   bluesky.orders, bluesky.stock
WHERE  orders.ord_date between '01JAN2004'd and
       '31MAY2004'd
       and stock.prodcode = orders.prodcode
GROUP BY stock.prodcode, stock.auth_lst
ORDER BY stock.auth_lst;
```

**Sales Information by Product Code and Author**

January 1, 2004 to May 31, 2004

| Product Code | Author | Average Quantity | Average Price | Quantity * Price |
|---|---:|---:|---:|---:|
| 400345 | Barry | 25 | 86.00 | 2,150.00 |
| 200145 | Bishop | 700 | 56.25 | 39,375.00 |
| 200507 | Bole | 20 | 74.50 | 1,490.00 |
| 100890 | Clark | 260 | 69.00 | 17,940.00 |
| 100406 | Davis | 45 | 15.00 | 675.00 |
| 600125 | Dixon | 712 | 6.95 | 4,948.40 |
| 300456 | Johnson | 55 | 9.50 | 522.50 |
| 600489 | Lillard | 25 | 5.50 | 137.50 |
| 500500 | Marossy | 70 | 23.50 | 1,645.00 |
| 400100 | Miller | 350 | 43.75 | 15,312.50 |
| 600780 | Paul | 103 | 8.60 | 885.80 |
| 400128 | Perry | 1230 | 34.00 | 41,820.00 |
| 100345 | Sharp | 180 | 65.00 | 11,700.00 |
| 500238 | Wilson | 200 | 22.25 | 4,450.00 |

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore";

PROC sort data=bluesky.stock;
    by prodcode;

PROC sort data=bluesky.orders;
    by prodcode;

DATA mrdata;
    merge bluesky.stock bluesky.orders;
    by prodcode;
    keep prodcode auth_lst quantity price totprice;
    if ord_date >= '01JAN2004'd and ord_date <= '31MAY2004'd;
    Totprice = price*quantity;

PROC SUMMARY data=mrdata nway;
    class prodcode auth_lst;
    var quantity price totprice;
    output out=newstuff mean= mnqty mnprice mntprice
        sum=sqty sqprice sqtprice;

PROC sort data=newstuff;
    by auth_lst;

PROC print data=newstuff noobs label;
    var prodcode auth_lst mnqty mnprice sqtprice ;
    label prodcode = 'Product Code'
        auth_lst = 'Author'
        mnqty = 'Average Quantity'
        mnprice = 'Average Price'
        sqtprice = 'Quantity * Price';
    format prodcode auth_lst $15. mnqty 6. mnprice
        comma10.2 sqtprice comma10.2;
    TITLE1 "Sales Information by Product Code and Author";
    TITLE2 "January 1, 2004 to May 31, 2004";

RUN;
```

Sales Information by Product Code and Author

January 1, 2004 to May 31, 2004

| Product Code | Author | Average Quantity | Average Price | Quantity * Price |
| --- | --- | --- | --- | --- |
| 400345 | Barry | 25 | 86.00 | 2,150.00 |
| 200145 | Bishop | 700 | 56.25 | 39,375.00 |
| 200507 | Bole | 20 | 74.50 | 1,490.00 |
| 100890 | Clark | 260 | 69.00 | 17,940.00 |
| 100406 | Davis | 45 | 15.00 | 675.00 |
| 600125 | Dixon | 712 | 6.95 | 4,948.40 |
| 300456 | Johnson | 55 | 9.50 | 522.50 |
| 600489 | Lillard | 25 | 5.50 | 137.50 |
| 500500 | Marossy | 70 | 23.50 | 1,645.00 |
| 400100 | Miller | 350 | 43.75 | 15,312.50 |
| 600780 | Paul | 103 | 8.60 | 885.80 |
| 400128 | Perry | 1230 | 34.00 | 41,820.00 |
| 100345 | Sharp | 180 | 65.00 | 11,700.00 |
| 500238 | Wilson | 200 | 22.25 | 4,450.00 |

**Tip:** PROC SQL is an interactive procedure or RUN group. Once it is invoked, it remains active until it is terminated with a QUIT statement or a step boundary is encountered. A RUN statement is not required in a SQL procedure.

There are several significant differences between the programs shown above despite the fact that the reports are identical. Notice that the SQL query generates a summarized, sorted report without a call to any other procedures. The SELECT statement automatically produces printed output, eliminating the need for a PRINT procedure. Both of the programs apply formatting to the report, although the method differs.

**Tip:** A simple SELECT statement produces a printed report unless you specify the NOPRINT option. More information on options is included later in this chapter.

Another important difference between the two programs is their use of system resources. Both of the data sets or tables are small; the orders and stock tables have 40 and 30 observations respectively. Yet, if you compare the portion of the SAS log shown in the next example with that shown in the second example following, you find that the SQL procedure utilized 0.03 seconds of CPU time while the DATA step and SORT procedures utilized a combined total of 0.27 seconds. Although performance differences will not always be apparent, well-written SQL queries should require fewer resources.

## SAS log:

```
NOTE: SQL Statement used (Total process time):
    real time    0.03 seconds
    cpu time     0.03 seconds

NOTE: There were 30 observations read from the data set
    BLUESKY.STOCK.
NOTE: The data set BLUESKY.STOCK has 30 observations and 10
    variables.
NOTE: PROCEDURE SORT used (Total process time):
    real time    0.04 seconds
    cpu time     0.04 seconds
```

## SAS log:

```
NOTE: There were 40 observations read from the data set
    BLUESKY.ORDERS.
NOTE: The data set BLUESKY.ORDERS has 40 observations and 8
    variables.
NOTE: PROCEDURE SORT used (Total process time):
    real time    0.04 seconds
    cpu time     0.04 seconds

NOTE: There were 30 observations read from the data set
    BLUESKY.STOCK.
NOTE: There were 40 observations read from the data set
    BLUESKY.ORDERS.
NOTE: The data set WORK.MRGDATA has 16 observations and 5
    variables.
NOTE: DATA statement used (Total process time):
    real time    0.07 seconds
    cpu time     0.06 seconds

NOTE: There were 16 observations read from the data set
    WORK.MRGDATA.
NOTE: The data set WORK.NEWSTUFF has 14 observations and 10
    variables.
NOTE: PROCEDURE SUMMARY used (Total process time):
    real time    0.05 seconds
    cpu time     0.06 seconds

NOTE: There were 14 observations read from the data set
      WORK.NEWSTUFF.
NOTE: The data set WORK.NEWSTUFF has 14 observations and 10
      variables.
NOTE: PROCEDURE SORT used (Total process time):
      real time           0.04 seconds
      cpu time            0.05 seconds

NOTE: There were 14 observations read from the data set
      WORK.NEWSTUFF.
NOTE: PROCEDURE PRINT used (Total process time):
      real time           0.02 seconds
      cpu time            0.02 seconds
```

## PROC SQL naming convention

Table names, column names, and aliases of up to 32 characters in length are allowed. Column names in tables stored in relational database systems are subject to the restrictions of the database and are not overridden by SAS.

A summary of the valid SAS name rules is as follows:

- Up to 32 alphanumeric characters and the underscore (_) are allowed in names.
- Mixed case is allowed.
- Names must begin with either a character or an underscore.

## Reserved words

There are several keywords that carry special meaning within PROC SQL statements. In ANSI Standard SQL, these keywords are reserved which means they cannot be used as column or table names.

**SAS/ACCESS and SQL Pass-Through Facility users:** The ANSI Standard reserves all SQL keywords regardless of the context. However, each RDBMS adheres to the standard differently. Refer to Appendix C, “Dictionary Table Descriptions,” for more information related to database access using PROC SQL.

PROC SQL has a more liberal approach to keywords, reserving few and allowing their usage in some situations but not others. The following summarizes the reserved words:

- The **CASE** keyword is used to initiate a **CASE** expression. You cannot use it to indicate a column name on a **SELECT** statement; however, it can be used as a column alias on a **SELECT** clause or as a table alias in a **FROM** clause. It is possible to create a column named **CASE** using a **CREATE** statement, but this is problematic. Although a table may contain a column called *case*, it can be referenced in a **SELECT** statement only when you use an asterisk. For details on the **CASE** expression, refer to Chapter 3, “Understanding the **SELECT** Statement.”

- The keywords listed below cannot normally be used for table aliases in a **FROM** clause; however, they can be used as table names as well as column names and column or expression aliases:

|  |  |  |
|---|---|---|
| AS | INNER | OUTER |
| EXCEPT | INTERSECT | RIGHT |
| FROM | JOIN | UNION |
| FULL | LEFT | WHEN |
| GROUP | ON | WHERE |
| HAVING | ORDER |  |

**Tip:** The DQUOTE=ANSI option mentioned later in this chapter can be used to work with names that do not meet SAS guidelines. This option also allows you to include reserved words such as CASE in a SELECT statement.

**Caution:** Using keywords for column and table names can make your query difficult to understand and debug. Consider using the SAS RENAME= option to replace column keyword names for use in PROC SQL. Remember, you can create a column heading or alias to identify the column by another name in your reports.

- The **USER** keyword is reserved for the current user ID. If it is referenced on a **SELECT** statement, the user ID is displayed once for each row retrieved by the **SELECT** statement. By default, the column does not have a label, although a label or heading can be applied to it.

**Tip:** The USER keyword can be very helpful in the creation of audit trail records. A program can be created to automatically add the user ID of the individual issuing certain statements to a table or data set.
