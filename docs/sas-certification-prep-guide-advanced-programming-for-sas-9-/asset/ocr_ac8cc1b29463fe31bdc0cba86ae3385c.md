Note: It is optional to include a list of target column names after the table name in the INSERT TABLE statement that includes query clauses. The list can include the names of all or only a subset of columns in the table. If an optional list of target column names is specified, then only those columns are given values by the statement. Target columns might be listed in any order, regardless of their position in the table. Any columns that are in the table but not listed are given missing values in the inserted rows.

# Example

A mechanic at a company has been promoted from level 2 to level 3, and you need to add this employee to Sasuser.Mechanicslevel3, a table that lists all level-3 mechanics. Create a temporary copy of Sasuser.Mechanicslevel3 called Work.Mechanicslevel3_New, and display the new table in a report:

```
proc sql;
   create table work.mechanicslevel3_new
   select *
   from sasuser.mechanicslevel3;
```

| EmpID | JobCode | Salary |
|---|---|---|
| 1439 | ME3 | $60,235 |
| 1409 | ME3 | $58,171 |
| 1379 | ME3 | $58,170 |
| 1521 | ME3 | $58,136 |
| 1385 | ME3 | $61,460 |
| 1420 | ME3 | $60,289 |
| 1882 | ME3 | $58,153 |

Next, you insert a row into Work.Mechanicslevel3_New for the new level-3 employee, whose EmpID is 1653. This employee is currently listed in Sasuser.Mechanicslevel2, so your INSERT statement queries the table Sasuser.Mechanicslevel2. Your PROC SQL step ends with a SELECT statement that outputs the revised table Work.Mechanicslevel3_New to a report.

```
proc sql;
   insert into work.mechanicslevel3_new
   select empid, jobcode, salary
   from sasuser.mechanicslevel2
   where empid='1653';
   select *
   from work.mechanicslevel3_new;
```

| EmpID | JobCode | Salary |
|---|---|---|
| 1439 | ME3 | $60,235 |
| 1409 | ME3 | $58,171 |
| 1379 | ME3 | $55,170 |
| 1521 | ME3 | $58,136 |
| 1385 | ME3 | $61,460 |
| 1420 | ME3 | $60,289 |
| 1882 | ME3 | $58,153 |
| 1653 | ME2 | $48,151 |

The row that you have inserted into Work.Mechanicslevel3_New is row 8 above. As you can see, the values for JobCode and Salary for the new employee will have to be changed. Updating existing values in a table is covered later in this chapter.

Note: Although the new row is shown here at the bottom of the table, the order of rows in a PROC SQL query cannot be guaranteed if an ORDER BY clause is not used.