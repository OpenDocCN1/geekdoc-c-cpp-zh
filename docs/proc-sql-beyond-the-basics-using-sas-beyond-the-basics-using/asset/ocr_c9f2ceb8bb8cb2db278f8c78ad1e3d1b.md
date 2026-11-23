then the macro would produce a cross-reference listing on the user library WORK for the column CUSTNUM in all DATA types.

# SQL Code

```
%MACRO COLUMNS(LIB, COLNAME) ;
PROC SQL;
    SELECT LIBNAME, MEMNAME, NAME, TYPE, LENGTH
    FROM DICTIONARY.COLUMNS
    WHERE LIBNAME="&LIB" AND
        UPCASE (NAME)="&COLNAME" AND
        MEMTYPE="DATA";
QUIT;
%MEND COLUMNS;
%COLUMNS (WORK,CUSTNUM) ;
```

It is worth noting that multiple matches could be found in databases that contains case-sensitive names. This would allow both “employee” and “EMPLOYEE” to be displayed as matches. This is not likely to occur too often in practice, but it is definitely a possibility.

# Results

| Library Name | Member Name | Column Name | Column Type | Column Length |
|---|---|---|---|---|
| WORK | CUSTOMERS | custnum | num | 3 |
| WORK | CUSTOMERS2 | custnum | num | 3 |
| WORK | CUSTOMERS_BACKUP | custnum | num | 8 |
| WORK | INVOICE | custnum | num | 3 |
| WORK | PURCHASES | custnum | num | 4 |
| WORK | PURCHASES2 | Custnum | num | 8 |

# Determining the Number of Rows in a Table

Sometimes it is useful to know the number of observations (or rows) in a table without first having to read all of the rows. Although the number of rows in a table is available for true SAS tables, the number of rows is not available for DBMS tables that use a libname engine. In the next example, the TABLES dictionary table is accessed in a user-defined macro called NOBS (for more information, see Chapter 2). Macro NOBS is designed to accept and process two user-supplied values: the library reference and the table name. Once these values are supplied, the results are displayed in the Output window.