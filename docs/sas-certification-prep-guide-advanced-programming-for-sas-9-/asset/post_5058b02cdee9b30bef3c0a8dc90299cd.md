
- c. all donors who did not make a contribution in the current year.
- d. all donors whose current year's donation in Charity.Current has not yet been added to Total in Charity.Donors.

## 9. Which statement about data remerging is true?

- a. When PROC SQL remerges data, it combines data from two tables.
- b. By using data remerging, PROC SQL can avoid making two passes through the data.
- c. When PROC SQL remerges data, it displays a related message in the SAS log.
- d. PROC SQL does not attempt to remerge data unless a subquery is used.

## 10. A public library has several categories of books. Each book in the library is assigned to only one category. The table Library.Inventory contains one row for each book in the library. The Checkouts column indicates the number of times that each book has been checked out.

You want to display only the categories that have an average circulation (number of checkouts) that is less than 2500. Does the following PROC SQL query produce the results that you want?

```
proc sql;
title 'Categories with Average Circulation';
title2 'Less Than 2500';
select category,
       avg(checkouts) as AvgCheckouts
from library.inventory
having avg(checkouts) < 2500
order by 1;
```

- a. No. This query will not run because a HAVING clause cannot contain a summary function.
- b. No. This query will not run because the HAVING clause must include the CALCULATED keyword before the summary function.
- c. No. Because there is no GROUP BY clause, the HAVING clause treats the entire table as one group.
- d. Yes.

## Chapter 3 Combining Tables Horizontally Using PROC SQL

| Section | Page |
| :--- | :---: |
| Overview | 86 |
| Introduction | 86 |
| Objectives | 86 |
| Prerequisites | 86 |
| Understanding Joins | 87 |
| Generating a Cartesian Product | 87 |
| Using Inner Joins | 89 |
| Introducing Inner Join Syntax | 89 |
| Example | 90 |
| Understanding How Joins Are Processed | 91 |
| Eliminating Duplicate Columns | 91 |
| Renaming a Column by Using a Column Alias | 92 |
| Joining Tables That Have Rows with Matching Values | 93 |
| Specifying a Table Alias | 94 |
| Example: Complex PROC SQL Inner Join | 95 |
| Example: PROC SQL Inner Join with Summary Functions | 97 |
| Using Outer Joins | 98 |
| Introducing Types of Outer Joins | 98 |
| Using a Left Outer Join | 99 |
| Using a Right Outer Join | 101 |
| Using a Full Outer Join | 102 |
| Example: Outer Join | 102 |
| Creating an Inner Join with Outer Join-Style Syntax | 105 |
| Comparing SQL Joins and DATA Step Match-Merges | 105 |
| Overview | 105 |
| When All of the Values Match | 106 |
| When Only Some of the Values Match | 107 |
| When Only Some of the Values Match: Using the COALESCE Function | 108 |
| Understanding the Advantages of PROC SQL Joins | 109 |
| Using In-Line Views | 110 |
| Introducing In-Line Views | 110 |
| Referencing an In-Line View with Other Views or Tables | 111 |
| Referencing Multiple Tables in an In-Line View | 111 |
| Assigning an Alias to an In-Line View | 112 |
| Example: Query That Contains an In-Line View | 112 |
| Joining Multiple Tables and Views | 114 |
| Example: Complex Query That Combines Four Tables | 115 |
| Example: Technique 1 (PROC SQL Subqueries, Joins, and In-Line Views) | 115 |
| Example: Technique 2 (PROC SQL Multi-way Join with Reflexive Join) | 118 |
| Example: Technique 3 (Traditional SAS Programming) | 119 |
| Summary | 121 |
| Contents | 121 |
| Text Summary | 121 |
| Syntax | 123 |
| Sample Programs | 123 |
| Points to Remember | 124 |
| Quiz | 125 |

### Overview

### Introduction

When you need to select data from multiple tables and combine the tables horizontally (side by side), PROC SQL can be an efficient alternative to other SAS procedures or the DATA step. You can use a PROC SQL join to combine tables horizontally:

```
proc sql;
   select *
   from a, b
   where a.x=b.x;
```

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_101_0.png)

A PROC SQL join is a query that specifies multiple tables and/or views to be combined and, typically, specifies the conditions on which rows are matched and returned in the result set.

You should already be familiar with the basics of using PROC SQL to join tables. In this chapter, you will take a more in-depth look at joining tables.

### Objectives

In this chapter, you learn to

- combine tables horizontally to produce a Cartesian product
- combine tables horizontally using inner and outer joins
- use a table alias in a PROC SQL query
- use an in-line view in a PROC SQL query
- compare PROC SQL joins with DATA step match-merges and other SAS techniques
- use the COALESCE function to overlay columns in PROC SQL joins.

### Prerequisites

Before you begin this chapter, you should complete the following chapters:

- “Performing Queries Using PROC SQL” on page 4
- “Performing Advanced Queries Using PROC SQL” on page 29.

### Understanding Joins

Joins combine tables horizontally (side by side) by combining rows. The tables being joined are not required to have the same number of rows or columns.

Note: You can use a join to combine views as well as tables. Most of the following references to tables are also applicable to views; any exceptions are noted. In-line views are introduced later in this chapter. For more information about PROC SQL views, see “Creating and Managing Views Using PROC SQL” on page 260.

When you use a PROC SQL query to join tables, you must decide how you want the rows from the various tables to be combined. There are two main types of joins, as shown below.

| Type of Join | Output |
| :--- | :--- |
| Inner join | Only the rows that match across all table(s) |
| Outer join | Rows that match across tables (as in the inner join) plus nonmatching rows from one or more tables |

When any type of join is processed, PROC SQL starts by generating a Cartesian product, which contains all possible combinations of rows from all tables, consider how a Cartesian product is generated.

### Generating a Cartesian Product

The most basic type of join combines data from two tables that are specified in the FROM clause of a SELECT statement. When you specify multiple tables in the FROM clause but do not include a WHERE statement to subset data, PROC SQL returns the Cartesian product of the tables. In a Cartesian product, each row in the first table is combined with every row in the second table. Below is an example of this type of query, which joins the tables One and Two.
