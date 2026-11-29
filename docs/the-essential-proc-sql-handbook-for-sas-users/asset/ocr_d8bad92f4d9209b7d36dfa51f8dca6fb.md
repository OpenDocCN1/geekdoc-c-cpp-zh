Alternatively, the %LEFT option can be applied to the numrow macro variable creating a suitable substitution variable for the macro list in the INTO clause.

```
```
%LET numrow=%left(&numrow);
SELECT title
INTO :title1 - :title&numrow
FROM bluesky.stock;
```
```

**Tip:** Alternatives such as using a format option to set the length of the value assigned to the macro variables are available. However, the %LEFT and %SYSEVALF options provide more flexible solutions.

# **Automatic macro variables**

The SQL procedure sets up automatic macro variables with certain values after it executes each statement. There are three automatic macro variables, SQLOBS, SQLRC, and SQLOOPS, associated with PROC SQL that are helpful in controlling the execution of SQL statements. Each of these macro variables is stored in the global macro symbol table. Additional automatic macro variables are assigned values when working with SAS/ACCESS and SQL Pass-Through.

**Tip:** The values of SQLOBS, SQLRC, and SQLOOPS can also be obtained in a Screen Control Language (SCL) program. The section on SCL included later in this chapter provides more details.

# **SQLOBS**

The SQLOBS variable is updated to reflect the number of rows processed by an SQL procedure statement. It is updated with SELECT, UPDATE, INSERT, and DELETE statements. It is very useful in the assignment of a sequence of macro variables, each storing a column of values.

The next example shows a query that generates summary statistics for each book category. A macro sequence is used to store the count and sum function values for each book category. The SQLOBS macro variable is used to indicate the range of the macro sequence. The final value of the SQLOBS variable is used to set the DO-loop endpoint within the bookcat macro.

**Tip:** The %SYSEVALF function is not required when using SQLOBS because this macro variable is automatically trimmed to eliminate leading blanks when displayed.