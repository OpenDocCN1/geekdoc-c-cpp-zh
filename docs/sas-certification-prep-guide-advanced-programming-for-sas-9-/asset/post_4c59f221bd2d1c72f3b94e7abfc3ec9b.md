
## Overview

## Introduction

A PROC SQL view is a stored query expression that reads data values from its underlying files, which can include SAS data files, DATA step views, other PROC SQL views, or DBMS data.

You can refer to views in queries as if they were tables. The view derives its data from the tables or views that are listed in its FROM clause. The data that is accessed by a view is a subset or superset of the data that is in its underlying table(s) or view(s).

```
proc sql;
   create view sasuser.raisev as
   select empid, jobcode,
          salary format=dollar12.2,
          salary/12 as MonthlySalary
          format=dollar12.2
   from sasuser.raisev;
select *
from sasuser.raisev
where jobcode in ('PT2','PT3');
```

| EmpId | JobCode | Salary | MonthlySalary |
| :--- | :--- | :--- | :--- |
| 1333 | PT2 | $124,048.00 | $10,337.33 |
| 1404 | PT2 | $127,026.00 | $10,660.50 |
| 1118 | PT3 | $155,931.00 | $12,994.25 |
| 1410 | PT2 | $118,558.00 | $9,879.92 |
| 1777 | PT3 | $153,482.00 | $12,790.17 |
| 1108 | PT2 | $125,465.00 | $10,457.08 |
| 1442 | PT2 | $118,350.00 | $9,862.50 |
| 1478 | PT2 | $117,884.00 | $9,823.67 |
| 1890 | PT2 | $120,254.00 | $10,021.17 |
| 1107 | PT2 | $125,996.00 | $10,497.33 |
| 1830 | PT2 | $118,259.00 | $9,854.92 |
| 1928 | PT2 | $125,901.00 | $10,483.42 |

## PROC SQL views

- can be used in SAS programs in place of an actual SAS data file
- can be joined with tables or other views
- can be derived from one or more tables, PROC SQL views, or DATA step views
- can access data from a SAS data set, a DATA step view, a PROC SQL view, or a relational database table
- extract underlying data, which enables you to access the most current data.

## Objectives

In this chapter, you learn to

- create and use PROC SQL views
- display the definition for a PROC SQL view
- manage PROC SQL views
- update PROC SQL views
- drop (delete) PROC SQL views.

## Prerequisites

Before beginning this chapter, you should complete the following chapters:

- “Performing Queries Using PROC SQL” on page 4
- “Performing Advanced Queries Using PROC SQL” on page 29
- “Combining Tables Horizontally Using PROC SQL” on page 86
- “Creating and Managing Tables Using PROC SQL” on page 175.

## Creating and Using PROC SQL Views

### PROC SQL Views

A PROC SQL view is a stored query that is executed when you use the view in a SAS procedure or DATA step. A view contains only the descriptor and other information required to retrieve the data values from other SAS files (SAS data files, DATA step views, or other PROC SQL views) or external files (DBMS data files). The view contains only the logic for accessing the data, not the data itself.

Because PROC SQL views are not separate copies of data, they are referred to as virtual tables. They do not exist as independent entities like real tables. However, views use the same naming conventions as tables and can be used in SAS programs in place of an actual SAS table. Like tables, views are considered to be SAS data sets.

Views are useful because they

- often save space (a view is usually quite small compared with the data that it accesses)
- prevent users from continually submitting queries to omit unwanted columns or rows
- ensure that input data sets are always current, because data is derived from tables at execution time
- shield sensitive or confidential columns from users while enabling the same users to view other columns in the same table
- hide complex joins or queries from users.

### Creating PROC SQL Views

You use the CREATE VIEW statement to create a view.

General form, CREATE VIEW statement:

```
CREATE VIEW proc-sql-view AS
SELECT column-1,< ... column-n>
FROM table-1 | view-1<, ... table-n | view-n>
<optional query clauses>;
```

where

- proc-sql-view specifies the name of the PROC SQL view that you are creating.
- SELECT specifies the column(s) that will appear in the table.
- FROM specifies the table(s) or view(s) to be queried.
- optional query clauses are used to refine the query further and include the WHERE, GROUP BY, HAVING, and ORDER BY clauses.

A PROC SQL view derives its data from the tables or views that are listed in the FROM clause. The data that is accessed by a view is a subset or superset of the data that is in its underlying table(s) or view(s). When a view is referenced by a SAS procedure or in a DATA step, it is executed and, conceptually, an internal table is built. PROC SQL processes this internal table as if it were any other table.

### Example

The following PROC SQL step creates a view that contains information for flight attendants. The view always returns the employee's age as of the current date.

The view Sasuser.Faview creates a virtual table from the accompanying SELECT statement. Although the underlying tables, Sasuser.Payrollmaster and Sasuser.Staffmaster, can change, the instructions that comprise the view stay constant. The libref specified in the FROM clause is optional. It is assumed that the contributing tables are stored in the same library as the view itself, unless otherwise specified.

```
proc sql;
   create view sasuser.faview as
   select lastname, firstname, gender,
   int((today()-dateofbirth)/365.25) as Age,
   substr(jobcode,3,1) as Level,
   salary
   from sasuser.payrollmaster,
   sasuser.staffmaster
   where jobcode contains 'FA' and
   staffmaster.empid=
   payrollmaster.empid;
```

When this PROC SQL step is submitted, SAS does not actually execute the SELECT statement that follows the AS keyword, but partially compiles and stores the SELECT statement in a data file with a member type of VIEW. A message in the SAS log confirms that the view has been defined.

Table 7.1 SAS Log

| Line | Content |
|------|---------|
| 1 | proc sql; |
| 2 | create view sasuser.favview as |
| 3 | select lastname, firstname, gender, |
| 4 | int((today()-dateofbirth)/365.25) |
| 5 | as Age, |
| 6 | substr(jobcode,3,1) as Level, |
| 7 | salary |
| 8 | from sasuser.payrollmaster, |
| 9 | sasuser.staffmaster |
| 10 | where jobcode contains 'FA' and |
| 11 | staffmaster.empid= |
| 12 | payrollmaster.empid; |
| | NOTE: SQL view SASUSER.FAVVIEW has been defined. |

It is helpful to give a PROC SQL view a name that easily identifies it as a view. For example, Favview or Fav.

Note: In the Windows and UNIX operating environments, the default extension for PROC SQL views (and DATA step views) is .sas7bvw.

## Using PROC SQL Views

You can use a view in a subsequent PROC SQL step, or later in the same step, just as you would use an actual SAS table. In the following example, the PROC SQL view Sasuser.Favview is used in a query. Because the query stored in the view calculates the age of each flight attendant based on the current date, the resulting output from this PROC SQL step shows each flight attendant's age as of the current date. If Sasuser.Favview were a static table, instead of a view, the age shown for each flight attendant would never change.

```
proc sql;
select *
from sasuser.favview;
```

Partial output is shown below.

| LastName | FirstName | Gender | Age | Level | Salary |
|---|---|---|---|---|---|
| ARTHUR | BARBARA | F | 47 | 3 | $46,040 |
| CAHILL | MARSHALL | M | 52 | 2 | $40,001 |
| CARTER | DOROTHY | F | 52 | 3 | $46,346 |
| COOPER | ANTHONY | M | 53 | 3 | $45,104 |
| DEAN | SHARON | F | 51 | 3 | $46,787 |
| DUNLAP | DONNA | F | 44 | 2 | $40,443 |
| EATON | ALICIA | F | 51 | 2 | $38,902 |
| FIELDS | DIANA | F | 54 | 1 | $32,448 |
| FLETCHER | MARIE | F | 48 | 1 | $31,436 |
| GOMEZ | ALAN | M | 42 | 1 | $31,175 |

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_279_0.png)

You can use PROC SQL views in other SAS procedures and DATA steps. In the following example, PROC TABULATE calculates the flight attendants' mean age by level, using the view Sasuser.Favview:

```
proc tabulate data=sasuser.favview;
   class level;
   var age;
   table level*age*mean;
run;
```

| Level | 1 | 2 | 3 |
|---|---|---|---|
| Age | Age | Age | Age |
| Mean | Mean | Mean | Mean |
| 44.27 | 48.31 | 49.86 |

Note: The values for the variable Age will vary, because the calculation is dependent on the date on which the code is executed.

Note: For information about the TABULATE procedure, see the SAS documentation.

## Displaying the Definition for a PROC SQL View

### Overview

You can use a DESCRIBE VIEW statement to display a definition of a view in the SAS log.
