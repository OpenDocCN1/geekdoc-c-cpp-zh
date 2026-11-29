
| USERNAME |
|---|
| ADAMS |
| BLAKE |
| CLARK |
| CTXSYS |
| DBSNMP |
| JONES |
| KATHY |
| MDSYS |
| MTSSYS |
| ORDPLUGINS |
| ORDSYS |
| OUTLN |
| SCOTT |
| SYS |
| SYSTEM |

**Tip:** An EXECUTE statement is not required to issue a SELECT statement against a table in a database. Rather, the *SELECT... FROM CONNECTION TO* database-alias is used to query the data dictionary table. *CREATE TABLE AS SELECT ... FROM CONNECTION TO* database-alias can also be used to capture the information contained in these tables.

## Database privileges

### User creation and privileges

Users can be created and privileges assigned to them using the SQL Pass-Through Facility EXECUTE statement. All statements issued through an EXECUTE statement are subject to the database security rules.

**Tip:** The GRANT statement is not supported in PROC SQL. It must be submitted via an EXECUTE statement to the database.

In the next example CREATE and GRANT statements are issued by the *system* user, creating a new user *taylor* with basic connection privileges. A new connection to the database as user *scott* is established and SELECT access to one of Scott's tables granted to the new user. Finally, a connection is made as the new user and a query against the *emp* table is executed.

```
PROC SQL;

CONNECT to oracle as orablue
        (user=system password=manager path=master);
EXECUTE  (create user taylor identified by tim) by orablue;
EXECUTE  (grant connect, resource to taylor) by orablue;


CONNECT to oracle as ora_scott
        (user=scott password=tiger path=master);
EXECUTE  (grant select on emp to taylor) by ora_scott;


CONNECT to oracle as ora_taylor
        (user=taylor password=tim path=bluesky);

SELECT   *
FROM     connection to ora_taylor
         (SELECT  *
          FROM    scott.emp);

DISCONNECT from orablue;
```

**Tip:** The object schema is specified as a table-qualifier in the FROM clause of the inner SELECT statement when working with the SQL Pass-Through Facility.

When using the SAS/ACCESS LIBNAME statement, you access objects in the default schema for the user unless the SCHEMA option is added to the connection parameters.

Each time a CONNECT statement is encountered, an implied DISCONNECT statement is executed, closing all open connections to the database(s). If you receive an error message similar to the one following, reissue the CONNECT statement.

### SAS log:

```
70   PROC SQL;
71   EXECUTE(grant select on scott.emp to taylor) by orablue;
ERROR: The ORABLUE engine cannot be found.
ERROR: A connection to the orablue DBMS is not currently
        supported, or is not installed at your site.
```

**Tip:** Add %PUT &SQLXMSG; after your CONNECT statement to view more detailed error messages returned during failed connection attempts when using the SQL Pass-Through Facility.

In the next example a new user is added to a Microsoft SQL Server database called *northwind* and is subsequently granted access to the database. A SELECT statement is then issued against the sysusers table to confirm that the new user has been added to the database. Notice that the SQL statements enclosed in parentheses in the EXECUTE statement are quite different from those in the previous example.

```
PROC SQL;

CONNECT to ODBC as sqlsrvr
        (datasrc='bluesky' user=kathy password=kathy);
EXECUTE   (exec sp_addlogin 'wayne', 'john', 'bluesky' ) by sqlsrvr;
EXECUTE   (exec sp_grantdbaccess 'wayne') by sqlsrvr;

SELECT    *
FROM      connection to sqlsrvr
          (SELECT name
           FROM sysusers)
ORDER BY  name;

DISCONNECT from sqlsrvr;
```

**Tip:** All SQL statements enclosed in parentheses in an EXECUTE statement are database-specific, and the user must have the privileges necessary to execute the statement.

## PROC SQL and ANSI SQL 92

### ANSI standard naming conventions

The ANSI standard reserves keywords under all circumstances while PROC SQL fully reserves only the CASE keyword. The table below summarizes the keywords reserved under the ANSI standard. None of these keywords can be used as a table or column name when a table is created in a DBMS.

|   |   |   |
|---|---|---|
| AS | INNER | RIGHT |
| CASE | INTERSECT | UNION |
| EXCEPT | JOIN | USER |
| FROM | LEFT | WHEN |
| FULL | ON | WHERE |
| GROUP | ORDER |   |
| HAVING | OUTER |   |

**Tip:** The DQUOTE=ANSI option allows for the literal interpretation of non-SAS permissible column and table names existing in a database. All characters are allowed within the double quoted string. Alternatively, the RENAME option can be used to temporarily rename offending columns or tables.

### ANSI standard data types

SAS supports all ANSI standard data types listed in the following table.

|   |   |   |
|---|---|---|
| Bit | Integer | Time |
| Character | Interval | Varbit |
| Date | Numeric | Varchar |
| Decimal | Real |   |
| Double Precision | Smallint |   |
| Float | Timestamp |   |

### SELECT statement

When the SAS/ACCESS LIBNAME statement is used to connect to a database, the PROC SQL SELECT statement is written in the same manner as a SELECT statement issued against tables stored in a native SAS library. With SQL Pass-Through Facility it is important to remember that the inner SELECT statement is passed to the database for processing and must be written in database-specific SQL. The outer SELECT statement is processed by SAS.

### Null or missing values

When null or missing values are present in a column used in a WHERE clause, the results may differ depending on whether SAS or the DBMS processes the clause. ANSI-compatible SQL has three-valued logic, that is, special cases for handling comparisons involving NULL values. Any value compared with a NULL value evaluates to NULL.

PROC SQL follows the SAS System convention for handling missing values: when numeric NULL values are compared to non-NULL numbers, the NULL values are less than or smaller than all of the non-NULL values; when character NULL values are compared to non-NULL characters, the character NULL values are treated as a string of blanks.

The DIRECT_SQL_LIBNAME option discussed below can be used to direct processing to your choice of SAS or the DBMS.

> **Tip:** The IS NULL and IS NOT NULL operators must be used in place of IS MISSING and IS NOT MISSING in queries passed to a DBMS.

### Processing

### Sorting

Null or missing values are always included at the beginning of a list sorted in ascending order and at the end of the sorted results in descending order. If the SQL Pass-Through facility is used, the treatment of null or missing values in the sort process varies depending on the DBMS. Null values may be placed at either the beginning or end of the sorted results.

### Functions and operators

The SQL procedure allows several SAS functions and operators that are not ANSI standard in WHERE, HAVING, and SELECT clauses. The following list summarizes the differences and restrictions among SAS and ANSI functions and operators:

- The sounds-like (=*), CONTAINS, and the SAS exponentiation (**) operators are not part of the ANSI standard.
- The <> operator rather than NE or != is used to mean NOT EQUAL in the ANSI standard.
- The SQL procedure supports summary functions that are not part of the ANSI standard.
- The automatic remerging of summary functions is not available in the ANSI standard.

**Tip:** Array functions and the DIF and LAG functions are not supported by PROC SQL. Please refer to Chapter 4, “Functions,” for a full discussion of single and summary functions in PROC SQL.

The following tables summarize the functions and operators that are part of the ANSI SQL 92 standard. Each ANSI element listed is supported by Oracle, DB2, SQL Server, and Sybase. Additional or alternate forms of the ANSI element available within PROC SQL are included in each table.

| ANSI functions | Available in PROC SQL |
|---|---|
| AVG | AVG, MEAN |
| BIT_LENGTH |  |
| CHARACTER_LENGTH | LENGTH |
| CONVERT |  |
| COUNT | N, COUNT, FREQ |
| EXTRACT | Similar to SAS Date and time functions |
| LOWER | √ |
| UPPER | √ |
| MAX | √ |
| MIN | √ |
| OCTET_LENGTH |  |
| POSITION | SCAN |
| SUBSTRING | SUBSTR, SUBSTRN ¹ |
| SUM | √ |
| TABLE_NAME |  |
| TABLE_SCHEMA |  |
| TRIM | TRIM, LEFT |
| TRANSLATE |  |

¹ SAS Version 9.
