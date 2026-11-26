+   - a SELECT clause that specifies that all columns from the source table should be selected
+   - a FROM clause that specifies the source table.

Note: Remember that the order of rows in a PROC SQL query result cannot be guaranteed, unless you use an ORDER BY clause. Therefore, a CREATE TABLE statement without an ORDER BY clause can create a table that contains the same rows as the original table, but the rows might be in a different order.

# Example

The following PROC SQL step creates the new table Work.Supervisors2, which is an exact duplicate of the source table Sasuser.Supervisors:

```
proc sql;
   create table work.supervisors2 as
   select *
   from sasuser.supervisors;
```

The first four rows of the two tables are shown below.

# Figure 5.1 Source Table: Sasuser.Supervisors

| Supervisor Id | State | Job Category |
|---|---|---|
| 1677 | CT | BC |
| 1834 | NY | BC |
| 1431 | CT | FA |
| 1433 | NJ | FA |

# Figure 5.2 New Table: Work.Supervisors2

| Supervisor Id | State | Job Category |
|---|---|---|
| 1677 | CT | BC |
| 1834 | NY | BC |
| 1431 | CT | FA |
| 1433 | NJ | FA |