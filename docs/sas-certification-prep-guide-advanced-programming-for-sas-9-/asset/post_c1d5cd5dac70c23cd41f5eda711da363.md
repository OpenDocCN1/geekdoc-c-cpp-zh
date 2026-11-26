
An index stores unique values for a specified column or columns in ascending value order, and includes information about the location of those values in the table. That is, an index includes value/identifier pairs that enable you to access a row directly, by value. For example, suppose you have created an index on your table that is based on the column Name. Using the index, PROC SQL will access the row(s) that you want directly, without having to read all the other rows.

| Name | Date | Gender | Age |
|---|---|---|---|
| Anderson | 09JAN2000 | X | 34 |
| Baker | 14OCT2001 | X | 54 |
| Davis | 30MAR2000 | Y | 49 |
| Edwards | 28JUN2002 | X | 52 |
| Smith | 15JAN2000 | Y | 62 |
| Yates | 04AUG2002 | X | 59 |

## Simple and Composite Indexes

You can create two types of indexes:

- simple
- composite

A simple index is based on one column that you specify. The indexed column can be either character or numeric. When you create a simple index by using PROC SQL, you must specify the name of the indexed column as the name of the index.

A composite index is based on two or more columns that you specify. The indexed columns can be character, numeric, or a combination of both. In the index, the values of the key columns are concatenated to form a single value.

For example, if you build a composite index on the key columns LastName and FirstName, a value for the index is composed of the value for LastName followed by the value for FirstName. Often, a WHERE clause might use only the first column (the primary key) of a composite index, which means that the program will read only the first part of each concatenated value.

When you create a composite index, you must specify a unique name for the index that is not the name of any existing column or index in the table. In the example described above, the composite index cannot be named Lastname or Firstname.

## Unique Indexes

If you want to require that values for the key column(s) are unique for each row, you can create either a simple or a composite index as a unique index. Once a unique index is defined on one or more columns in a table, SAS will reject any change to the table that would cause more than one row to have the same value(s) for the specified column or composite group of columns.

## Example

Suppose you are working with the table Sasuser.Payrollmaster. The first eight rows of this table are shown below.

| DateOfBirth | DateOfHire | EmpID | Gender | JobCode | Salary |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 16SEP1958 | 07JUN1985 | 1919 | M | TA2 | $48,126 |
| 19OCT1962 | 12AUG1988 | 1653 | F | ME2 | $49,151 |
| 08NOV1965 | 19OCT1988 | 1400 | M | ME1 | $41,677 |
| 04SEP1963 | 01AUG1988 | 1350 | F | FA3 | $46,040 |
| 19DEC1948 | 21NOV1983 | 1401 | M | TA3 | $54,351 |
| 29APR1952 | 11JUN1978 | 1499 | M | ME3 | $60,235 |
| 09JUN1960 | 04OCT1988 | 1101 | M | SCP | $26,212 |
| 03APR1959 | 14FEB1979 | 1333 | M | PT2 | $124,048 |

If you know that the column `JobCode` is often specified in a WHERE clause expression, you might want to create a simple index on the column `JobCode`. You must specify the name of the key column, `JobCode`, as the index name.

Now suppose you are planning to write many queries that specify both `EmpID` and `DateOfHire` in a WHERE clause expression. In this case, you might want to create a *composite index* on these two columns. Because employee identification numbers should be unique, it is appropriate to create this index as a unique index. Therefore, you should specify a name for your index that is not the same as the name of any existing column or index in the table. For example, you could name this index *WhenHired*.

## Deciding Whether to Create an Index

### Overview

An index can reduce the time required to locate a set of rows, especially for a large data file. However, there are costs associated with creating, storing, and maintaining the index. When deciding whether to create an index, you must weigh any benefits in performance improvement against the costs of increased resource usage.

Note: This chapter discusses the benefits and costs that are associated with using indexes specifically with PROC SQL. To learn about the costs and benefits of using indexes with other SAS procedures, see the SAS documentation.

## PROC SQL Queries That Can Be Optimized by an Index

To use indexes effectively with PROC SQL, it is important to know the classes of queries that can be processed more efficiently by using an index. The classes of queries that can be optimized are specified below.

| Query performance is optimized when the key column occurs in ... | Example |
|---|---|
| a WHERE clause expression that contains<br>* a comparison operator<br>* the TRIM or SUBSTR function<br>* the CONTAINS operator<br>* the LIKE operator. | proc sql;<br>select empid, jobcode, salary<br>from sasuser.payrollmaster<br>where jobcode='FA3'<br>order by empid;<br>Key Column(s): JobCode |
| a subquery returning values to the IN operator. | proc sql;<br>select empid, lastname, firstname,<br>city, state<br>from sasuser.staffmaster<br>where empid in<br>(select empid<br>from sasuser.payrollmaster<br>where salary>40000);<br>Key Column(s): EmpID |
| a correlated subquery, in which the column<br>being compared with the correlated reference is<br>indexed | proc sql;<br>select lastname, firstname<br>from sasuser.staffmaster<br>where 'NA' =<br>(select jobcategory<br>from sasuser.supervisors<br>where staffmaster.empid =<br>supervisors.empid);<br>Key Column(s): Supervisors.EmpID |
| a join in which<br>* the join expression contains the equals (=)<br>operator (an equijoin)<br>* all the columns in the join expression are<br>indexed in one of the tables being joined. | proc sql;<br>select *<br>from sasuser.payrollmaster as p,<br>sasuser.staffmaster as s<br>where p.empid =<br>s.empid<br>order by jobcode;<br>Key Column(s): Payrollmaster.EmpID<br>or Staffmaster.EmpID |

## Benefits of Using an Index

For PROC SQL, there are three main benefits to using an index to access data directly (instead of reading the data sequentially):

- A small subset of data (<15% of rows) can be accessed more quickly. (As the size of the subset increases, the advantage of using an index decreases.)
- Equijoins can be performed without internal sorts.
- Uniqueness can be enforced by creating a unique index.

## Example: Using an Index to Access a Small Subset of Data

Suppose you are writing a query that references the table Work.Payrollmaster. (Work.Payrollmaster is a duplicate of the table Sasuser.Payrollmaster.) Work.Payrollmaster stores payroll information for employees, and it has a simple index defined on the column JobCode. Your query's WHERE clause expression references the key column:

```
proc sql;
 select empid, jobcode, salary
 from work.payrollmaster
 where jobcode='FA3';
 order by empid;
```

If the value of JobCode for most of the rows in the table is FA3, then the use of an index will not significantly improve the efficiency of the following query. In fact, performance might be degraded.

However if only 10% of the rows have a value of FA3, then PROC SQL can process the query more efficiently by using the index.

> Note: In this chapter, if you want to submit any sample code that references a temporary table (a table that is stored in the Work library), you will first need to create the temporary table by copying the table in the Sasuser library that has the same name.

## Understanding the Costs of Using an Index

When you are deciding whether to create an index, you should consider the associated increase in resource usage, which includes the following:

- Additional CPU time is necessary to create an index, to maintain the index when the table is modified, and to use an index to read a row from a table.
- Using an index to read rows from a table might require additional I/O (input/output) requests when compared to reading the table sequentially.
- Using an index requires additional memory for buffers into which the index pages and code are loaded for processing.
- Additional disk space is required to store the index file, which can show up as a separate file (in the Windows and UNIX operating environments, for example) or can appear to be part of the data file (in the z/OS operating environment).

## Guidelines for Creating Indexes

To use indexes effectively, follow these guidelines for creating indexes:

- Keep the number of indexes to a minimum to reduce disk storage and update costs.
- Do not create an index for small tables. Sequential access is faster on small tables.
- Do not create an index based on columns that have a very small number of distinct values, low cardinality (for example, a `gender` column that contains only the two values `Male` and `Female`).
- Use indexes for queries that retrieve a relatively small subset of rows — that is, less than 15%.
