
## Handling Errors in Row Insertions

When you add rows to a table that has integrity constraints, PROC SQL evaluates the new data to ensure that it meets the conditions that are determined by the integrity constraints. When you use the INSERT or UPDATE statement to add or modify data in a table, you can use the UNDO_POLICY= option in the PROC SQL statement to specify whether PROC SQL will make or undo the changes you submitted up to the point of the error.

## Displaying Integrity Constraints for a Table

To display the integrity constraints for a specified table in the SAS log, use the DESCRIBE TABLE CONSTRAINTS statement.

## Updating Values in Existing Table Rows

To modify data values in some or all of the existing rows in a table, use the UPDATE statement with

- a SET clause and (optionally) a WHERE clause that specifies a single expression to update rows. To update rows with multiple expressions, use multiple UPDATE statements.
- a CASE expression that specifies multiple expressions to update rows. The CASE expression can be specified without an optional case operand or, if the expression in the SET clause uses an equals (=) comparison operator, with a case operand.

The CASE expression can also be used in the SELECT statement in a new column definition to specify different values for different subsets of rows.

## Deleting Rows in a Table

To delete some or all of the rows in a table, use the DELETE statement.

## Altering Columns in a Table

To alter columns in a table, use the ALTER TABLE statement that contains one or more of the following clauses:

- the ADD clause, to add one or more columns to a table
- the DROP clause, to drop (delete) one or more columns in a table
- the MODIFY clause, to modify the attributes of columns in a table.

## Dropping Tables

To drop (delete) one or more entire tables, use the DROP TABLE statement.

## Syntax

```
PROC SQL <UNDO_POLICY=REQUIRED|NONE|OPTIONAL>;
CREATE TABLE table-name
(column-specification-1<<,
...column-specification-n<<,
constraint-specification-1<<,
...constraint-specification-n>>);
```

```
CREATE TABLE table-name
  (column-definition <column-constraint-1<, ... column-constraint-n>>,
   column-definition <column-constraint-1<, ... column-constraint-n>>);
```

```
CREATE TABLE table-name
  (DROP | KEEP=column-1<, ... column-n>)
LIKE table-1;
```

```
CREATE TABLE table-name AS
  SELECT column-1<, ... column-n>
  FROM table-1 | view-1<, ... table-n | view-n>
  <optional query clauses>;
```

```
DESCRIBE TABLE table-name-1<, ... table-name-n>;
```

```
DESCRIBE TABLE CONSTRAINTS table-name-1<, ... table-name-n>;
```

```
INSERT INTO table-name <(target-column-1<, ... target-column-n>)
  SET column-1=value-1<, ... column-n=value-n>
  <., . SET column-1=value-1<, ... column-n=value-n>>;
```

```
INSERT INTO table-name <(target-column-1<, ... target-column-n>)
  VALUES (value-1<, ... value-n>)
  <., . VALUES (value-1<, ... value-n>>;
```

```
INSERT INTO table-name <(target-column-1<, ... target-column-n>)
  SELECT column-1<, ... column-n>
  FROM table-1 | view-1<, ... table-n | view-n>
  <optional query clauses>;
```

```
UPDATE table-name
  SET column-1=expression<, ... column-n=expression>
  <WHERE expression>;
```

```
UPDATE table-name
  SET column-1 expression<, ... column-n expression>>
  CASE <case-operand>
    WHEN when-condition THEN result-expression
    <., . WHEN when-condition THEN result-expression>
    <ELSE result-expression>
  END;
```

```
DELETE FROM table-name
  <WHERE expression>;
```

```
ALTER TABLE table-name
  <ADD column-definition-1<, ... column-definition-n>>
  <DROP column-name-1<, ... column-name-n>>
  <MODIFY column-definition-1<, ... column-definition-n>>;
```

```
DROP TABLE table-name-1<, ... table-name-n>;
```

```
QUIT;
```

## Sample Programs

### Creating an Empty Table by Defining Columns

```
proc sql;
   create table work.discount
   (Destination char(3),
    BeginDate num format=date9.,
    EndDate num format=date9.,
    Discount num);
quit;
```

### Creating an Empty Table That Is like Another Table

```
proc sql;
   create table work.flightdelays2
   (drop=delaycategory destinationtype)
   like sasuser.flightdelays;
quit;
```

### Creating a Table from a Query Result

```
proc sql;
   create table work.ticketagents as
   select lastname, firstname,
   jobcode, salary
   from sasuser.payrollmaster,
   sasuser.staffmaster
   where payrollmaster.empid
   = staffmaster.empid
   and jobcode contains 'TA';
quit;
```

### Displaying the Structure of a Table

```
proc sql;
   describe table work.discount;
quit;
```

### Inserting Rows into a Table by Specifying Column Names and Values

```
proc sql;
   insert into work.discount
   set destination='LHR',
   begindate='01MAR2000'd,
   enddate='05MAR2000'd,
   discount=.33;
   set destination='CPH',
   begindate='03MAR2000'd,
   enddate='10MAR2000'd,
   discount=.15;
quit;
```

### Inserting Rows into a Table by Specifying Lists of Values

```
proc sql;
   insert into work.discount (destination,
      begindate,enddate, discount)
   values ('LHR','01MAR2000'd,
      '05MAR2000'd, .33);
   values ('CPH','03MAR2000'd,
      '10MAR2000'd, .15);
quit;
```

### Inserting Rows into a Table from a Query Result

```
proc sql;
   insert into work.payrollchanges2
   select empid, salary, dateofhire
   from sasuser.payrollmaster
   where empid in ('1919','1350','1401');
quit;
```

### Creating a Table That Has Integrity Constraints

```
proc sql;
   create table work.employees
      (Name char(10),
      Gender char(1),
      HDate date label='Hire Date' not null,
      constraint prim_key primary key(name),
      constraint gender check(gender in ('M', 'F')));
quit;
```

### Displaying Integrity Constraints for a Table

```
proc sql;
   describe table constraints work.discount;
quit;
```

### Updating Rows in a Table Based on an Expression

```
proc sql;
   update work.payrollmaster_new
   set salary=salary*1.05
   where jobcode like '_1';
quit;
```

### Updating Rows in a Table by Using a CASE Expression

```
proc sql;
   update work.payrollmaster_new
   set salary=salary*
   case
      when substr(jobcode,3,1)='1'
      then 1.05
      when substr(jobcode,3,1)='2'
      then 1.10
      when substr(jobcode,3,1)='3'
      then 1.15
      else 1.08
   end;
quit;
```

### Updating Rows in a Table by Using a CASE Expression (Alternate Syntax)

```
proc sql outobs=10;
   select lastname, firstname, jobcode,
      case substr(jobcode,3,1)
         when '1' then 'junior'
         when '2' then 'intermediate'
         when '3' then 'senior'
         else 'none'
      end as Joblevel
   from sasuser.payrollmaster,
      sasuser.staffmaster
   where staffmaster.empid=
      payrollmaster.empid;
quit;
```

### Deleting Rows in a Table

```
proc sql;
   delete from work.frequentflyers2
   where pointsearned-pointsused<=0;
quit;
```

### Adding, Modifying, and Dropping Columns in a Table

```
proc sql;
   alter table work.payrollmaster4
      add Age num
      modify dateofhire date format=mmddyy10.
      drop dateofbirth, gender;
quit;
```

### Dropping a Table

```
proc sql;
   drop table work.payrollmaster4;
quit;
```

## Points to Remember

- The CREATE TABLE statement generates only a table as output, not a report.
- The UPDATE statement does not insert new rows into a table. To insert rows, you must use the INSERT statement.

## Quiz

Select the best answer for each question. After completing the quiz, check your answers using the answer key in the appendix.

- 1. Which of the following PROC SQL steps creates a new table by copying only the column structure (but not the rows) of an existing table?
  - a. proc sql;
     create table work.newpayroll as
     select *
     from sasuser.payrollmaster;
  - b. proc sql;
     create table work.newpayroll
     like sasuser.payrollmaster;
  - c. proc sql;
     create table work.newpayroll
     copy sasuser.payrollmaster;
  - d. proc sql;
     create table work.newpayroll
     describe sasuser.payrollmaster;

- 2. Which of the following PROC SQL steps creates a table that contains rows for the level-1 flight attendants only?
  - a. proc sql;
     create table work.newpayroll as
     select *
     from sasuser.payrollmaster
     where jobcode='FA1';
  - b. proc sql;
     create work.newpayroll as
     select *
     from sasuser.payrollmaster
     where jobcode='FA1';
  - c. proc sql;
     create table work.newpayroll
     copy sasuser.payrollmaster
     where jobcode='FA1';
  - d. proc sql;
     create table work.newpayroll as
     sasuser.payrollmaster
     where jobcode='FA1';

- 3. Which of the following statements is true regarding the UNDO_POLICY=REQUIRED option?
  - a. It must be used with the REQUIRED integrity constraint.
  - b. It ignores the specified integrity constraints if any of the rows that you want to insert or update do not meet the constraint criteria.
