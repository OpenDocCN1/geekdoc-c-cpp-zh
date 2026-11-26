All possible combinations of the duplicate rows are displayed. There are no matches on any other values of x, so no other rows are displayed in output.

> Note: A DATA step match-merge would output only two rows, because it processes data sequentially from top to bottom. Later in this chapter, there is a comparison of PROC SQL joins and DATA step match-merges.

# Specifying a Table Alias

To enable PROC SQL to distinguish between same-named columns from different tables, you use qualified column names. To create a qualified column name, you prefix the column name with its table name. For example, the following PROC SQL inner join contains several qualified column names (shown highlighted):

```
proc sql;
title 'Employee Names and Job Codes';
select staffmaster.empid, lastname, firstname, jobcode
   from sasuser.staffmaster, sasuser.payrollmaster
   where staffmaster.empid=payrollmaster.empid;
```

It can be difficult to read PROC SQL code that contains lengthy qualified column names. In addition, typing (and retyping) long table names can be time-consuming. Fortunately, you can use a temporary, alternate name for any or all tables in any PROC SQL query. This temporary name, which is called a table alias, is specified after the table name in the FROM clause. The keyword AS is often used, although its use is optional.

The following modified PROC SQL query specifies table aliases in the FROM clause, and then uses the table aliases to qualify column names in the SELECT and WHERE clauses:

```
proc sql;
title 'Employee Names and Job Codes';
select s.empid, lastname, firstname, jobcode
   from sasuser.staffmaster as s,
      sasuser.payrollmaster as p
   where s.empid=p.empid;
```

In this query, the optional keyword AS is used to define the table aliases in the FROM clause. The FROM clause would be equally valid with AS omitted, as shown below:

```
from sasuser.staffmaster s,
   sasuser.payrollmaster p
```

> Note: While using table aliases will help you to work more efficiently, the use of table aliases does not cause SAS to execute the query more quickly.

Table aliases are usually optional. However, there are two situations that require their use, as shown below.

| Table aliases are required when... | Example |
|---|---|
| a table is joined to itself (called a self-join or reflexive join) | from airline.staffmaster as s1, airline.staffmaster as s2 |
| you need to reference columns from same-named tables in different libraries | from airline.flightdelays as af, work.flightdelays as wf where af.delay > wf.delay |