# Chapter 5: Creating and Managing Tables Using PROC SQL

1. Which of the following PROC SQL steps creates a new table by copying only the column structure (but not the rows) of an existing table?

```
a. proc sql;
   create table work.newpayroll as
   select *
   from sasuser.payrollmaster;
```

```
b. proc sql;
   create table work.newpayroll
   like sasuser.payrollmaster;
```

```
c. proc sql;
   create table work.newpayroll
   copy sasuser.payrollmaster;
```

```
d. proc sql;
   create table work.newpayroll
   describe sasuser.payrollmaster;
```

Correct answer: b

The CREATE TABLE statement that includes a LIKE clause copies the column names and attributes from an existing table into a new table. No rows of data are inserted.

2. Which of the following PROC SQL steps creates a table that contains rows for the level-1 flight attendants only?

```
a. proc sql;
   create table work.newpayroll as
   select *
   from sasuser.payrollmaster
   where jobcode='FA1';
```

```
b. proc sql;
   create table work.newpayroll as
   select *
   from sasuser.payrollmaster
   where jobcode='FA1';
```

```
c. proc sql;
   create table work.newpayroll
   copy sasuser.payrollmaster
   where jobcode='FA1';
```

```
d. proc sql;
   create table work.newpayroll as
   sasuser.payrollmaster
   where jobcode='FA1';
```

Correct answer: a