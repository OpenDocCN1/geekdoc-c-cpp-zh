General form, basic PROC SQL step to perform a query:

```
PROC SQL;
SELECT column-1<,...column-n>
FROM table-1<|view-1<,...table-n|view-n>>
<WHERE expression>
<GROUP BY column-1<,... column-n>>
<ORDER BY column-1<,... column-n>>;
```

where

**PROC SQL** invokes the SQL procedure

**SELECT** specifies the column(s) to be selected

**FROM** specifies the table(s) to be queried

**WHERE** subsets the data based on a condition

**GROUP BY** classifies the data into groups based on the specified column(s)

**ORDER BY** sorts the rows that the query returns by the value(s) of the specified column(s).

For example, in the general form above,

SELECT, FROM, WHERE, GROUP BY, and ORDER BY are in uppercase because they must be spelled as shown.

column-1, table-1, view-1, and expression are in italics because each represents a value that you supply.

<...column-n> is enclosed in angle brackets because it is optional syntax.

table-1 and view-1 are separated by a vertical bar (|) to indicate that they are mutually exclusive.

The general forms of SAS statements and commands that are shown in this book include only the syntax that you need to know to prepare for the certification exam. For complete syntax, see the appropriate SAS reference guide.

For information about how to register for the official SAS Advanced Programming for SAS®9 exam, see the SAS Global Certification Web site at http:// support.sas.com/certify.