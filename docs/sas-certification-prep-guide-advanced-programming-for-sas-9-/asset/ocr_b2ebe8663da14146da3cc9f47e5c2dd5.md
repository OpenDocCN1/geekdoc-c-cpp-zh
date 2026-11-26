Note: The clauses in a PROC SQL SELECT statement must be specified in the order shown.

You should be familiar with all of the SELECT statement clauses except for the HAVING clause. The use of the HAVING clause is presented later in this chapter.

Now, we will look at some ways you can limit and subset the number of columns that will be displayed in query output.

# Displaying All Columns

You already know how to select specific columns for output by listing them in the SELECT statement. However, for some tasks, you will find it useful to display all columns of a table concurrently. For example, before you create a complex query, you might want to see the contents of the table you are working with.

# Using SELECT *

To display all columns in the order in which they are stored in a table, use an asterisk (*) in the SELECT clause. All rows will also be displayed, by default, unless you limit or subset them.

The following SELECT step displays all columns and rows in the table Sasuser.Staffchanges, which lists all employees in a company who have had changes in their employment status.

```
proc sql;
   select *
   from sasuser.staffchanges;
```

As shown in the output, the table contains six columns and six rows.

| EmpId | LastName | FirstName | City | State | PhoneNumber |
|---|---|---|---|---|---|
| 1639 | CARTER | KAREN | STAMFORD | CT | 203/781-8839 |
| 1065 | CHAPMAN | NEIL | NEW YORK | NY | 718/384-5618 |
| 1561 | SANDERS | RAYMOND | NEW YORK | NY | 212/588-6515 |
| 1221 | WALTERS | DIANE | NEW YORK | NY | 718/384-1918 |
| 1447 | BRIDESTON | AMY | NEW YORK | NY | 718/384-1213 |
| 1998 | POWELL | JIM | NEW YORK | NY | 718/384-8642 |

# Using the FEEDBACK Option

When you specify SELECT *, you can also use the FEEDBACK option in the PROC SQL statement, which writes the expanded list of columns to the SAS log. For example, the PROC SQL query shown below contains the FEEDBACK option:

```
proc sql feedback;
   select *
   from sasuser.staffchanges;
```

This query produces the following feedback in the SAS log.