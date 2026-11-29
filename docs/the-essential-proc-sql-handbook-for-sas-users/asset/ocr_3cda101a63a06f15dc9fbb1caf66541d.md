![](bbox=[0.01, 0.21, 0.13, 0.36])

General form:

```
INTO <macro-variable> <, macro-variable ...>
```

# INTO Clause

The INTO clause enables you to pass either a column value or the result of a calculated expression into a macro variable. Selection criteria can be set using WHERE and HAVING clauses in your query. If the macro variable named in the INTO clause does not exist, it is created at the time the SQL query is run.

There are limitations:

+   - The INTO clause cannot be part of a CREATE TABLE or CREATE VIEW statement. The INTO clause cannot be included in a subquery. (Refer to Chapter 5, "Working with Two or More Tables," for more information on subqueries.) In addition, it cannot be included in an SQL Pass-Through facility inner SELECT statement.

+   - Macro variables are limited to a length of 64K. If you are working in SAS 6, macro variables are limited to a length of 32K.

If you refer to more macro variables in the INTO clause than there are retrieved columns, there will be unassigned macro variables. A warning message is written to the SAS log indicating that the unassigned or surplus macro variables will not be created. More information on macros and the use of the INTO clause is provided in Chapter 7, "Building Interactive Applications."

> Tip: If the number of variables in your SELECT clause differs from the number of macro variables on the INTO clause, the following warning will appear in the SAS log:

```
WARNING: INTO clause specifies more host variables than columns listed in the SELECT clause. Surplus host variables will not be set.
```