
The rows are sorted first by JobCode and then by EmpID, as shown in the following output.

| EmpID | JobCode | Salary | bonus |
|---|---|---|---|
| 1094 | FA1 | $31,175 | 1870.5 |
| 1113 | FA1 | $31,314 | 1878.84 |
| 1132 | FA1 | $31,378 | 1882.68 |
| 1422 | FA1 | $31,436 | 1886.16 |
| 1970 | FA1 | $31,661 | 1899.66 |
| 1101 | SCP | $26,212 | 1572.72 |
| 1104 | SCP | $25,124 | 1507.44 |
| 1354 | SCP | $25,669 | 1540.14 |
| 1405 | SCP | $25,278 | 1516.68 |
| 1564 | SCP | $26,366 | 1581.95 |
| 1658 | SCP | $25,120 | 1507.2 |
| 1789 | SCP | $25,656 | 1539.36 |

Note: You can mix the two types of column references, names and numbers, in the ORDER BY clause. For example, the preceding ORDER BY clause could be rewritten as follows:
order by 2,empid;
You can also reference column aliases in the ORDER BY clause. Here is an example:
order by 2, empid, bonus;

## Querying Multiple Tables

### Overview

This topic deals with the more complex task of extracting data from two or more tables.

Previously, you learned how to write a PROC SQL step to query a single table. Suppose you now want to examine data that is stored in two tables. PROC SQL allows you to combine tables horizontally, in other words, to combine rows of data.

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_28_0.png)

In SQL terminology, combining tables horizontally is called joining tables. Joins do not alter the original tables.

Suppose you want to create a report that displays the following information for employees of a company: employee identification number, last name, original salary, and new salary. There is no single table that contains all of these columns, so you will have to join the two tables Sasuser.Salcomps and Sasuser.Newsals. In your query, you want to select four columns, two from the first table and two from the second table. You also need to ensure that the rows you join belong to the same employee. To check this, you want to match employee identification numbers for rows that you merge and to select only the rows that match.

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_29_0.png)

This type of join is known as an inner join. An inner join returns a result set for all of the rows in a table that have one or more matching rows in another table.

> Note: For more information about PROC SQL joins, see “Combining Tables Horizontally Using PROC SQL” on page 86.

You can write a PROC SQL step to combine tables. To join two tables for a query, you can use a PROC SQL step such as the one below. This step uses the SELECT statement to join data from the tables Salcomps and Newsals. Both of these tables are stored in a SAS library to which the libref Sasuser has been assigned.

```
proc sql;
   select salcomps.empid,lastname,
      newsals.salary,newsalary
   from sasuser.salcomps,sasuser.newsals
   where salcomps.empid=newsals.empid
   order by lastname;
```

We will examine each clause of this PROC SQL step.

### Specifying Columns That Appear in Multiple Tables

When you join two or more tables, list the columns that you want to select from both tables in the SELECT clause. Separate all column names with commas.

If the tables that you are querying contain same-named columns and you want to list one of these columns in the SELECT clause, you must specify a table name as a prefix for that column. Specifying a table-name prefix with a column that only exists in one table is syntactically acceptable.

> Note: Prefixing a table name to a column name is called qualifying the column name.

The following PROC SQL step joins the two tables Sasuser.Salcomps and Sasuser.Newsals, both of which contain columns named EmpID. To tell PROC SQL where to read the column EmpID, the SELECT clause specifies the table name Salcomps as a prefix for Empid. The Newsals prefix for Salary is not required, but it is correct syntax and it identifies the source table for this column.

```
proc sql;
   select salcomps.empid,lastname,
      newsals.salary,newsalary
   from sasuser.salcomps,sasuser.newsals
   where salcomps.empid=newsals.empid
   order by lastname;
```

### Specifying Multiple Table Names

When you join multiple tables in a PROC SQL query, you specify each table name in the FROM clause, as shown below:

```
proc sql;
select salcomps.empid,lastname,
newsals.salary,newsalary
from sasuser.salcomps,sasuser.newsals
where salcomps.empid=newsals.empid
order by lastname;
```

As in the SELECT clause, you separate names in the FROM clause (in this case, table names) with commas.

### Specifying a Join Condition

As in a query on a single table, the WHERE clause in the SELECT statement selects rows from two or more tables, based on a condition. When you join multiple tables, ensure that the WHERE clause specifies columns with data whose values match. If none of the values match, then zero rows are returned. Also, the columns in the join condition must be of the same type. The SQL procedure will not attempt to convert data types.

In the following example, the WHERE clause selects only rows in which the value for **EmpID** in Sasuser.Salcomps matches the value for **EmpID** in Sasuser.Newsals. Qualified column names must be used in the WHERE clause to specify each of the two **EmpID** columns.

```
proc sql;
select salcomps.empid,lastname,
newsals.salary,newsalary
from sasuser.salcomps,sasuser.newsals
where salcomps.empid=newsals.empid
order by lastname;
```

The output is shown, in part, below.

| EmpID | LastName | Employee Salary | NewSalary |
|---|---|---|---|
| E00042 | ANDERSON | $32,000 | $38,023.96 |
| E00006 | ANDERSON | $31,000 | $33,753.70 |
| E00008 | BADINE | $85,000 | $93,811.78 |
| E00021 | BAKER JR. | $43,000 | $43,396.40 |
| E00002 | BOWER | $27,000 | $31,153.98 |
| E00027 | BOWMAN | $31,000 | $35,579.22 |
| E00030 | BREWER | $38,000 | $41,055.05 |
| E00025 | BROCKLEBANK | $23,000 | $25,673.57 |
| E00015 | BROWN | $41,000 | $45,394.20 |
| E00041 | BRUTON | $45,000 | $53,399.58 |
| E00049 | CHASE JR. | $29,000 | $32,892.87 |
| E00024 | COCKERHAM | $21,000 | $21,213.88 |
| E00032 | COUCH | $24,000 | $28,775.81 |
| E00018 | CROSS | $33,000 | $35,947.80 |

Note: In the table Sasuser.Newsals, the Salary column has the label Employee Salary, as shown in this output.

**CAUTION:** If you join tables that do not contain one or more columns with tables that do not have matching data values, several unexpected results might occur. Either you might produce a large amount of data or you might produce all possible row combinations.

### Ordering Rows

As in PROC SQL steps that query just one table, the ORDER BY clause specifies which column(s) should be used to sort rows in the output. In the following query, the rows will be sorted by LastName.

```
proc sql;
select salcomps.empid,lastname,
newsals.salary,newsalary
from sasuser.salcomps, sasuser.newsals
where salcomps.empid=newsals.empid
order by lastname;
```

| EmpID | LastName | Employee Salary | NewSalary |
|---|---|---|---|
| E00042 | ANDERSON | $32,000 | $38,023.96 |
| E00006 | ANDERSON | $31,000 | $33,753.70 |
| E00008 | BADINE | $85,000 | $93,811.78 |
| E00021 | BAKER JR. | $43,000 | $43,396.40 |
| E00002 | BOWER | $27,000 | $31,153.98 |
| E00027 | BOWMAN | $31,000 | $35,579.22 |
| E00030 | BREWER | $38,000 | $41,055.05 |
| E00025 | BROCKLEBANK | $23,000 | $25,673.57 |
| E00015 | BROWN | $41,000 | $45,394.20 |

### Summarizing Groups of Data

We can use PROC SQL steps to create detail reports. But you might also want to summarize data in groups. To group data for summarizing, you can use the GROUP BY clause. The GROUP BY clause is used in queries that include one or more summary functions. Summary functions produce a statistical summary for each group that is defined in the GROUP BY clause.

### Example

The following example demonstrates the GROUP BY clause and summary functions.

Suppose you want to determine the total number of miles traveled by frequent-flyer program members in each of three membership classes (Gold, Silver, and Bronze). Frequent-flyer program information is stored in the table Sasuser.Frequentflyers. To summarize your data, you can submit the following PROC SQL step:

```
proc sql;
select membertype,
sum(milestraveled) as TotalMiles
from sasuser.frequentflyers
group by membertype;
```

In this case, the SUM function totals the values of the MilesTraveled column to create the TotalMiles column. The GROUP BY clause groups the data by the values of memberType.

As in the ORDER BY clause, in the GROUP BY clause you specify the keywords GROUP BY, followed by one or more column names separated by commas.

The results show total miles by membership class (MemberType).
