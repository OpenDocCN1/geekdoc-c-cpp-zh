# Table 1.2 SAS Log

NOTE: Table WORK.MILES created, with three rows and two columns.

In this example, you are instructed to save the data to a temporary table that will be deleted at the end of the SAS session. To save the table permanently in the Sasuser library, use the libref Sasuser instead of the libref Work in the CREATE TABLE clause.

# Additional Features

To further refine a PROC SQL query that contains a GROUP BY clause, you can use a HAVING clause. A HAVING clause works with the GROUP BY clause to restrict the groups that are displayed in the output, based on one or more specified conditions.

For example, the following PROC SQL query groups the output rows by JobCode. The HAVING clause uses the summary function AVG to specify that only the groups that have an average salary that is greater than 40,000 will be displayed in the output.

```
proc sql;
   select jobcode,avg(salary) as Avg
   from sasuser.payrollmaster
   group by jobcode
   having Avg>40000
   order by jobcode;
```

Note: You can learn more about the use of the HAVING clause in “Performing Advanced Queries Using PROC SQL” on page 29.

# Summary

# Contents

This section contains the following topics.

+   • “Text Summary” on page 20
+   • “Syntax” on page 22
+   • “Sample Programs” on page 22
+   • “Points to Remember” on page 23

# Text Summary

# PROC SQL Basics

PROC SQL uses statements that are written in Structured Query Language (SQL), which is a standardized language that is widely used to retrieve and update data in tables and in views that are based on those tables. When you want to examine relationships between