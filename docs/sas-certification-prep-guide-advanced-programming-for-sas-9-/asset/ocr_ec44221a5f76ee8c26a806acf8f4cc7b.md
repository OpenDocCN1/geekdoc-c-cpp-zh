| Column Modifier | Specifies... | Example |
|---|---|---|
| FORMAT= | the format used to display column data | select hiredate format=date9. |

Note: LABEL= and FORMAT= are not part of the ANSI standard. These column modifiers are SAS enhancements.

To force PROC SQL to ignore permanent labels in a table, specify the NOLABEL system option.

Your first task is to specify column labels for the first two columns. Below, the LABEL= option has been added after both EmpID and JobCode, and the text of each label is enclosed in quotation marks. For easier reading, each of the four columns in the SELECT clause is now listed on its own line.

```
proc sql outobs=15;
   select empid label='Employee ID',
          jobcode label='Job Code',
          salary,
          salary * .10 as Bonus
   from sasuser.payrollmaster
   where salary>75000
   order by salary desc;
```

Next, you will add a format for the Bonus column. Because the Bonus values are dollar amounts, you will use the format Dollar12.2. The FORMAT= modifier has been added to the SELECT clause, below, immediately following the column alias Bonus:

```
proc sql outobs=15;
   select empid label='Employee ID',
          jobcode label='Job Code',
          salary,
          salary * .10 as Bonus
          format=dollar12.2
   from sasuser.payrollmaster
   where salary>75000
   order by salary desc;
```

Now that column formats and labels have been specified, you can add a title to this PROC SQL query.

# Specifying Titles and Footnotes

You should already know how to specify and cancel titles and footnotes with other SAS procedures. When you specify titles and footnotes with a PROC SQL query, you must place the TITLE and FOOTNOTE statements in either of the following locations:

+   - before the PROC SQL statement
+   - between the PROC SQL statement and the SELECT statement.

In the following PROC SQL query, two title lines have been added between the PROC SQL statement and the SELECT statement:

```
proc sql outobs=15;
   title 'Current Bonus Information';
   title2 'Employees with Salaries > $75,000';
   select empid label='Employee ID',
```