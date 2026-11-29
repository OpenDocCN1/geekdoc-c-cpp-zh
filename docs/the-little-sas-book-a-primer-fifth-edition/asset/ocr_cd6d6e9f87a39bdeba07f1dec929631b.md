The PROC SQL output looks like this:

# Customer Number 102

| CustomerNumber | Name | Address |
|---|---|---|
| 102 | Sun N Ski | 2106 Newberry Ave. |

The following program uses SAS DATA and PROC steps to select and print the same row from the CUSTOMER table:

```
```sas
LIBNAME sports 'c:\\MySASLib';
DATA sunski;
   SET sports.customer;
   IF CustomerNumber = 102;
PROC PRINT DATA = sunski;
   TITLE 'Customer Number 102';
RUN;
```
```

Here is the PROC PRINT output:

# Customer Number 102

| Obs | CustomerNumber | Name | Address |
|---|---|---|---|
| 1 | 102 | Sun N Ski | 2106 Newberry Ave. |

**WHERE statement vs. IF statement** The WHERE statement in SAS is modeled after the WHERE clause of SQL, and is similar to a subsetting IF statement. However, there are some differences in how a WHERE statement and a subsetting IF work. While subsetting IFs can appear only in DATA steps, WHERE statements can be used in DATA or PROC steps. WHERE statements are generally more efficient than subsetting IF statements, especially when they allow you to eliminate a DATA step by subsetting directly in a procedure. When WHERE statements are used in a DATA step, SAS applies WHERE statements earlier than IF statements. This has several repercussions:

+   - The WHERE statement is more efficient than a subsetting IF because it avoids reading unwanted rows.
+   - The WHERE statement can select rows only from existing SAS tables. The IF statement, however, can select rows from existing SAS tables or from raw data files being read with INPUT statements.
+   - With a WHERE statement, you can select rows based only on the values of columns being read. With a subsetting IF statement, you can also select rows based on the value of a column created in the current DATA step.
+   - The WHERE and IF statements may produce different results when two tables are combined in a MERGE, SET, or UPDATE statement. Operations that occur after SAS applies WHERE statements but before SAS applies IF statements may cause the statements to select different rows.

For more information about subsetting IF statements, see section 3.7; for more information about WHERE statements, see section 4.2.