
proc sql;
select *
from sasuser.raisev
where jobcode in ('PT2', 'PT3');

| EmpID | JobCode | Salary | MonthlySalary |
| :--- | :--- | :--- | :--- |
| 1333 | PT2 | $124,048 | $10,337 |
| 1404 | PT2 | $127,926 | $10,661 |
| 1118 | PT3 | $187,117 | $15,593 |
| 1410 | PT2 | $118,559 | $9,880 |
| 1777 | PT3 | $184,178 | $15,349 |
| 1106 | PT2 | $125,485 | $10,457 |
| 1442 | PT2 | $118,350 | $9,863 |
| 1478 | PT2 | $117,884 | $9,824 |
| 1890 | PT2 | $129,254 | $10,921 |
| 1107 | PT2 | $125,968 | $10,497 |
| 1830 | PT2 | $118,259 | $9,856 |
| 1928 | PT2 | $125,831 | $10,486 |

## Dropping PROC SQL Views

### Overview

To drop (delete) a view, use the DROP VIEW statement.

General form, DROP VIEW statement:

```
DROP VIEW view-name-1 <..., view-name-n>;
where
```

view-name
specifies a SAS data view of any type (PROC SQL view or DATA step view) and can be one of the following:

- a one-level name
- a two-level libref.view name
- a physical pathname that is enclosed in single quotation marks.

### Example

The following PROC SQL step drops the view Sasuser.Raisev. After the step is submitted, a message appears in the SAS log to confirm that the view has been dropped.

```
proc sql;
drop view sasuser.raisev;
```

```
21 proc sql;
22 drop view sasuser.raisev;
NOTE: View SASUSER.RAISEV has been dropped.
```

## Summary

### Contents

This section contains the following topics.

- "Text Summary" on page 271
- "Syntax" on page 272
- "Sample Programs" on page 273
- "Points to Remember" on page 274

#### Text Summary

##### Using PROC SQL Views

A PROC SQL view is a stored query that is executed when you use the view in a SAS procedure or DATA step. A view contains only the descriptor and other information required to retrieve the data values from other SAS files (SAS data files, DATA step views, or other PROC SQL views) or external files (DBMS data files). When executed, a PROC SQL view's output can be a subset or superset of one or more underlying files. A view contains no data, but describes or defines data that is stored elsewhere.

###### PROC SQL views

- can be used in SAS programs in place of an actual SAS data file
- can be joined with tables or other views
- can be derived from one or more tables, PROC SQL views, DATA step views, or SAS/ACCESS views.
- extract underlying data, which enables you to access the most current data.

Because PROC SQL views are not separate copies of data, they are referred to as virtual tables. They do not exist as independent entities like real tables. However, views use the same naming conventions as tables and can be used in SAS programs in place of an actual SAS table. Like tables, views are considered to be SAS data sets.

##### Creating SQL Views

You use the CREATE VIEW statement to create a view. A PROC SQL view derives its data from the tables or views that are listed in the FROM clause. The data that is accessed by a view is a subset or superset of the data that is in its underlying table(s) or view(s). When a view is referenced by a SAS procedure or in a DATA step, it is executed and, conceptually, an internal table is built. PROC SQL processes this internal table as if it were any other table. A view can be used in a subsequent PROC SQL step just as you would use an actual SAS table.

### Displaying the Definition for a PROC SQL View

You can use a DESCRIBE VIEW statement to display a definition of a view in the SAS log.

### Managing PROC SQL Views

The default libref for the table or tables in the FROM clause is the libref of the library that contains the view. Using a one-level name prevents you from having to change the view if you assign a different libref to the SAS library that contains the view and its contributing table or tables.

As a more flexible alternative to omitting the libref in the FROM clause, you can embed a LIBNAME statement in a USING clause if you want to store a SAS libref in a view. Embedding a LIBNAME statement in a USING clause does not conflict with an identically named libref in the SAS session.

One advantage of PROC SQL views is that they can bring data together from separate sources. This enables views to be used to shield sensitive or confidential columns from some users while enabling the same users to view other columns in the same table. Although PROC SQL views can be used to enhance table security, it is strongly recommended that you use the security features that are available in your operating environment to maintain table security.

### Updating PROC SQL Views

You can update the data underlying a PROC SQL view using the INSERT, DELETE, and UPDATE statements under the following conditions:

- You can update only a single table through a view. The table cannot be joined or linked to another table, nor can it contain a subquery.
- You can update a column using the column's alias, but you cannot update a derived column (a column that is produced by an expression).
- You can update a view that contains a WHERE clause. The WHERE clause can be in the UPDATE clause or in the view. You cannot update a view that contains any other clause such as an ORDER BY or a HAVING clause.
- You cannot update a summary view (a view that contains a GROUP BY clause).

### Dropping PROC SQL Views

To drop (delete) a view, use the DROP VIEW statement.

### Syntax

```
PROC SQL;

CREATE VIEW proc-sql-view AS
   SELECT column-|< ... column-n>
   FROM table-|< view-|< ... table-n | view-n>
   <optional query-clauses>;
   USING libname-clause<,...libname-clause>;

DESCRIBE VIEW proc-sql-view<,...proc-sql-view>;
INSERT INTO table-name | proc-sql-view
<(target-column-1<, ... target-column-n)>)
SET column-1=value-1<, ... column-n=value-n>
<..., SET column-1=value-1<, ... column-n=value-n>>;
DELETE FROM table-name | proc-sql-view
<WHERE expression>;
UPDATE table-name | proc-sql-view
SET column-1=expression<, ... column-n=expression>>
<WHERE expression>;
DROP VIEW view-name<,...view-name>;
QUIT;
```

## Sample Programs

### Creating a PROC SQL View

```
proc sql;
   create view sasuser.raisev as
      select empid, jobcode,
             salary format=dollar12.2,
             salary/12 as MonthlySalary
             format=dollar12.
      from payrollmaster
      using libname airline 'c:\data\ia';
   quit;
```

### Displaying the Definition for a PROC SQL View

```
proc sql;
   describe view sasuser.raisev;
   quit;
```

### Using a PROC SQL View in a Query

```
proc sql;
   select *
   from sasuser.raisev
   where jobcode in ('PT2','PT3');
   quit;
```

### Updating a PROC SQL View

```
proc sql;
   update sasuser.raisev
      set salary=salary * 1.20
      where jobcode='PT3';
   quit;
```

### Dropping a PROC SQL View

```
proc sql;
   drop view sasuser.raisev;
   quit;
```

## Points to Remember

- Avoid using an ORDER BY clause in a view definition, which causes the data to be sorted every time the view is executed. Users of the view might differ in how or whether they want the data to be sorted, so it is more efficient to specify an ORDER BY clause in a query that references the view.
- If the same data is used many times in one program or in multiple programs, it is more efficient to create a table rather than a view because the data must be accessed at each view reference. (This table can be a temporary table in the Work library.)
- Avoid creating views that are based on tables whose structure might change. A view is no longer valid when it references a nonexistent column.
- If a view resides in the same SAS library as the contributing table(s), it is best to specify a one-level name in the FROM clause.

## Quiz

Select the best answer for each question. After completing the quiz, check your answers using the answer key in the appendix.

- 1. Which of the following statements is false regarding a PROC SQL view?
  - a. A view cannot be used in a join.
  - b. A view accesses the most current underlying data.
  - c. A view follows the same naming conventions as a table.
  - d. A view can be used in SAS programs in place of an actual SAS data file.

- 2. Which of the following statements describes an advantage of using a PROC SQL view?
  - a. Views often save space, because a view is usually quite small compared with the data that it accesses.
  - b. Views prevent users from continually submitting queries to omit unwanted columns or rows.
  - c. Views hide complex joins or queries from users.
  - d. all of the above

- 3. Which PROC SQL step creates a view that queries the table Sasuser.Payrollmaster?
  - a. proc sql;
     insert into sasuser.newview
     select * from sasuser.payrollmaster;
  - b. proc sql;
     create sasuser.newview as
     select * from sasuser.payrollmaster;
  - c. proc sql;
     create view sasuser.newview as
     select * from sasuser.payrollmaster;
