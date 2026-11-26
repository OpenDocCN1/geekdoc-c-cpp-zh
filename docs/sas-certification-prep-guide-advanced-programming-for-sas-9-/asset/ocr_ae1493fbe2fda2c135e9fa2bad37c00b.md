# # Counting Values by Using the COUNT Summary Function

Sometimes you want to count the number of rows in an entire table or in groups of rows. In PROC SQL, you can use the COUNT summary function to count the number of rows that have nonmissing values. There are three main ways to use the COUNT function.

| Using this form of COUNT... | Returns... | Example |
|---|---|---|
| COUNT(*) | the total number of rows in a group or in a table | select count(*) as Count |
| COUNT(column) | the total number of rows in a group or in a table for which there is a nonmissing value in the selected column | select count(jobcode) as Count |
| COUNT(DISTINCT column) | the total number of unique values in a column | select count(distinct jobcode) as Count |

**CAUTION:**
The COUNT summary function counts only the *nonmissing* values; missing values are ignored. Many other summary functions also ignore missing values. For example, the AVG function returns the average of the nonmissing values only. When you use a summary function with data that contains missing values, the results might not provide the information that you expect. It is a good idea to familiarize yourself with the data before you use summary functions in queries.

To count the number of missing values, use the NMISS function. For more information about the NMISS function, see the SAS documentation.

Consider the three ways of using the COUNT function.

# # Counting All Rows

Suppose you want to know how many employees are listed in the table Sasuser.Payrollmaster. Payrollmaster. This table contains a separate row for each employee, so counting the number of rows in the table gives you the number of employees. The following PROC SQL query accomplishes this task:

```
proc sql;
   select count(*) as Count
   from sasuser.payrollmaster;
```

![](bbox=[0.275, 0.852, 0.405, 0.935])