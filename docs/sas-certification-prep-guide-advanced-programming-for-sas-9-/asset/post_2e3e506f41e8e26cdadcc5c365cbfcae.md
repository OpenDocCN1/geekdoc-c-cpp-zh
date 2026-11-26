
The query output is shown below. This output is smaller than the previous output, because only a subset of the job-code groups is displayed.

| JobCode | AvgSalary |
|---|---|
| ME3 | $59,374.86 |
| NA1 | $58,845.00 |
| NA2 | $73,336.00 |
| PT1 | $95,071.13 |
| PT2 | $122,253.40 |
| PT3 | $154,706.50 |

If you omit the GROUP BY clause in a query that contains a HAVING clause, then the HAVING clause and summary functions (if any are specified) treat the entire table as one group. Without a GROUP BY clause, the HAVING clause in the example shown above calculates the average salary for the table as a whole (all rows in the company), not for each group (each job code). The output contains either all the rows in the table (if the average salary for the entire table is greater than $56,000) or none of the rows in the table (if the average salary for the entire table is less than $56,000).

## Understanding Data Remerging

Sometimes, when you use a summary function in a SELECT clause or a HAVING clause, PROC SQL must remerge data (make two passes through the table). Remerging requires additional processing time and is often unavoidable. However, there are some situations in which you might be able to modify your query to avoid remerging. Understanding how and when remerging occurs will increase your ability to write efficient queries.

Consider a PROC SQL query that requires remerging. This query calculates each navigator's salary as a percentage of all navigators' salaries:

```sql
proc sql;
   select empid, salary,
      (salary/sum(salary)) as Percent
      format=percent8.2
   from sasuser.payrollmaster
   where jobcode contains 'NA';
```

When you submit this query, the SAS log displays the following message.

## Table 2.4 SAS Log

> NOTE: The query requires remerging summary statistics back with the original data.

Remerging occurs whenever any of the following conditions exist:

- The values returned by a summary function are used in a calculation.
- The SELECT clause specifies a column that contains a summary function and other column(s) that are not listed in a GROUP BY clause.
- The HAVING clause specifies one or more columns or column expressions that are not included in a subquery or a GROUP BY clause.

During remerging, PROC SQL makes two passes through the table:

- 1. PROC SQL calculates and returns the value of summary functions. PROC SQL also groups data according to the GROUP BY clause.
- 2. PROC SQL retrieves any additional columns and rows that it needs to display in the output, and uses the result from the summary function to calculate any arithmetic expressions in which the summary function participates.

## Example

Consider how PROC SQL remerges data when it processes the following query:

```sql
proc sql;
   select empid, salary,
          (salary/sum(salary)) as Percent
          format=percent8.2
   from sasuser.payrollmaster
   where jobcode contains 'NA';
```

In the first pass, for each row in which the jobcode contains 'NA', PROC SQL calculates and returns the value of the SUM function (specified in the SELECT clause).

In the second pass, PROC SQL retrieves the additional columns and rows that it needs to display in output (EmpID, Salary) and the rows in which JobCode contains 'NA'. PROC SQL also uses the result from the SUM function to calculate the arithmetic expression: (salary/sum(salary)).

> CAUTION:
> Some implementations of SQL do not support remerging and would consider the preceding example to be in error.

> You can obtain the same results by using a subquery. Subqueries are discussed later in this chapter.

## Subsetting Data by Using Subqueries

### Introducing Subqueries

The WHERE and HAVING clauses both subset data based on an expression. In the query examples shown earlier in this chapter, the WHERE and HAVING clauses contained standard SAS expressions. For example, the expression in the following WHERE clause uses the BETWEEN-AND conditional operator and specifies the Salary column as an operand:

```
where salary between 70000 and 80000
```

PROC SQL also offers another type of expression that can be used for subsetting in WHERE and HAVING clauses: a query-expression or subquery. A subquery is a query that is nested in, and is part of, another query. A PROC SQL query might contain subqueries at one or more levels.

Note: Subqueries are also known as nested queries, inner queries, and sub-selects.

The following PROC SQL query contains a subquery in the HAVING clause that returns all jobcodes where the average salary for that jobcode is greater than the company average salary.

```sql
proc sql;
   select jobcode,
          avg(salary) as AvgSalary
          format=dollar11.2
   from sasuser.payrollmaster
   group by jobcode
   having avg(salary) >
          (select avg(salary)
           from sasuser.payrollmaster);
```

It is recommended that you enclose a subquery (inner query) in parentheses, as shown here.

A subquery selects one or more rows from a table, and then returns single or multiple values to be used by the outer query. The subquery shown above is a single-value subquery; it returns a single value, the average salary from the table Sasuser.Payrollmaster, to the outer query. A subquery can return values for multiple rows but only for a single column.

The table that a subquery references can be either the same as or different from the table referenced by the outer query. In the PROC SQL query shown above, the subquery selects data from the same table as the outer query.

### Types of Subqueries

There are two types of subqueries.

| Type of Subquery | Description |
|---|---|
| noncorrelated | a self-contained subquery that executes independently of the outer query |
| correlated | a dependent subquery that requires one or more values to be passed to it by the outer query before the subquery can return a value to the outer query |

Both noncorrelated and correlated subqueries can return either single or multiple values to the outer query.

The next few sections provide a more in-depth look at noncorrelated and correlated subqueries, and how they are processed.

## Subsetting Data by Using Noncorrelated Subqueries

A noncorrelated subquery is a self-contained subquery that executes independently of the outer query.

### Using Single-Value Noncorrelated Subqueries

The simplest type of subquery is a noncorrelated subquery that returns a single value.

The following PROC SQL query is the same query that is used in the previous section. This query displays job codes for which the group's average salary exceeds the company's average salary. The HAVING clause contains a noncorrelated subquery.

```sql
proc sql;
   select jobcode,
          avg(salary) as AvgSalary
          format=dollar11.2
   from sasuser.payrollmaster
   group by jobcode
   having avg(salary) >
         (select avg(salary)
          from sasuser.payrollmaster);
```

PROC SQL always evaluates a noncorrelated subquery before the outer query. If a query contains noncorrelated subqueries at more than one level, PROC SQL evaluates the innermost subquery first and works outward, evaluating the outermost query last.

In the query shown above, the inner query and outer query are processed as follows:

- 1. To complete the expression in the HAVING clause, the subquery calculates the average salary for the entire company (all rows in the table), using the AVG summary function with Salary as an argument.
- 2. The subquery returns the value of the average salary to the outer query.
- 3. The outer query calculates the average salary (in the SELECT clause) for each JobCode group (as defined in the GROUP BY clause), and selects only the groups whose average salary is greater than the company's average salary.

The query output is shown here.

| JobCode | AvgSalary |
|---|---|
| ME3 | $59,374.86 |
| NA1 | $58,845.00 |
| NA2 | $73,336.00 |
| PT1 | $95,071.13 |
| PT2 | $122,253.40 |
| PT3 | $154,706.50 |
| TA3 | $55,551.42 |

This noncorrelated subquery returns only a single value, the average salary for the whole company, to the outer query. Both the subquery and the outer query use the same table as a source.

### Using Multiple-Value Noncorrelated Subqueries

Some subqueries are multiple-value subqueries: they return more than one value (row) to the outer query. If your noncorrelated subquery might return a value for more than one row, be sure to use one of the following operators in the WHERE or HAVING clause that can handle multiple values:

- the conditional operator IN
- a comparison operator that is modified by ANY or ALL
- the conditional operator EXISTS.

> CAUTION:
> If you create a noncorrelated subquery that returns multiple values, but the WHERE or HAVING clause in the outer query contains an operator other than one of the operators that are specified above, the query will fail. An error message is displayed in the SAS log, which indicates that the subquery evaluated to more than one row. For example, if you use the equal (=) operator with a noncorrelated subquery that returns multiple values, the query will fail. The equal operator can handle only a single value.

Consider a query that contains both the conditional operator IN and a noncorrelated subquery that returns multiple values. (The operators ANY, ALL, and EXISTS are presented later in this chapter.)

### Example

Suppose you want to send birthday cards to employees who have birthdays coming up. You decide to create a PROC SQL query that will list the names and addresses of all employees who have birthdays in February. This query, unlike the one shown on the previous page, will select data from two different tables:

- employee names and addresses in the table Sasuser.Staffmaster
- employee birthdates in the table Sasuser.Payrollmaster.

In both tables, the employees are identified by their employee identification number (EmpID).
