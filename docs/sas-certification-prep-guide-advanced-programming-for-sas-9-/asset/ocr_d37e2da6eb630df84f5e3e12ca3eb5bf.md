Example: Technique 1 (PROC SQL Subqueries, Joins, and In-Line Views) . . . . . . . . . . . . . . 115
Example: Technique 2 (PROC SQL Multi-way Join with Reflexive Join) . . . . . . . . . . . . . . 118
Example: Technique 3 (Traditional SAS Programming) . . . . . . . . . . . . . . . . . . . . . . 119
Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 121
Contents . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 121
Text Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 121
Syntax . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 123
Sample Programs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 123
Points to Remember . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 124
Quiz . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 125

# Overview

# Introduction

When you need to select data from multiple tables and combine the tables horizontally (side by side), PROC SQL can be an efficient alternative to other SAS procedures or the DATA step. You can use a PROC SQL join to combine tables horizontally:

```
proc sql;
   select *
   from a, b
   where a.x=b.x;
```

![](bbox=[0.6, 0.42, 0.88, 0.45])

A PROC SQL join is a query that specifies multiple tables and/or views to be combined and, typically, specifies the conditions on which rows are matched and returned in the result set.

You should already be familiar with the basics of using PROC SQL to join tables. In this chapter, you will take a more in-depth look at joining tables.

# Objectives

In this chapter, you learn to

+   - combine tables horizontally to produce a Cartesian product
+   - combine tables horizontally using inner and outer joins
+   - use a table alias in a PROC SQL query
+   - use an in-line view in a PROC SQL query
+   - compare PROC SQL joins with DATA step match-merges and other SAS techniques
+   - use the COALESCE function to overlay columns in PROC SQL joins.

# Prerequisites

Before you begin this chapter, you should complete the following chapters:

+   - “Performing Queries Using PROC SQL” on page 4
+   - “Performing Advanced Queries Using PROC SQL” on page 29.