# **SQL Pass-Through Facility SELECT statement**

If you are using the SQL Pass-Through Facility, the syntax changes slightly. The Pass-Through Facility has an outer SELECT statement that controls which columns and rows are available or reported in the SAS session from those returned from the database. The clauses and options included in the outer SELECT statement are specific to PROC SQL.

The inner SELECT statement is passed directly to the relational database for processing. The clauses and options included in the inner SELECT statement are specific to the RDBMS to which the connection is made.

*General form:*

```
PROC SQL;
```

```
    CONNECT TO dbms-name <AS alias>
        (dbms-argument = value
         <dbms-argument=value ...>);

SELECT  clause
FROM    CONNECTION TO
        dbms-name | alias

(SELECT  clause
 FROM    <owner>.table <alias>
         <JOIN operator>
         <owner>.table <alias>
         <optional inner SELECT statement clauses>)

    <optional outer SELECT statement clauses>;

DISCONNECT FROM dbms-name | alias;
```

```
<QUIT>;
```