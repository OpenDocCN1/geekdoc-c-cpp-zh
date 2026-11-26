# Using Multiple Set Operators

A single SELECT statement can contain more than one set operation. Each additional set operation includes a set operator and a group of query clauses, as shown in the following example:

```
proc sql;
   select *
   from table1
   set-operator
   select *
   from table2
   set-operator
   select *
   from table3;
```

This SELECT statement uses two set operators to link together three queries.

Regardless of the number of set operations in a SELECT statement, the statement contains only one semicolon, which is placed after the last query.

# Example

The following PROC SQL step contains two set operators (both are OUTER UNION) that combine three queries:

```
proc sql;
   select *
   from sasuser.mechanicslevel1
   outer union
   select *
   from sasuser.mechanicslevel2
   outer union
   select *
   from sasuser.mechanicslevel3;
```

# Processing Multiple Set Operations

When PROC SQL evaluates a SELECT statement that contains multiple set operations, an additional processing step (step 3 below) is required:

+   1. Each query is evaluated to produce an intermediate (internal) result table.

+   2. Each intermediate result table then becomes an operand linked with a set operator to form an expression (for example, Table1 UNION Table2).

+   3. If the set operation contains more than two queries, then the result from the first two queries (enclosed in parentheses in the following examples) becomes an operand for the next set operator and operand. For example:
+      * with two set operators: (Table1 UNION Table2) EXCEPT Table3
+      * with three set operators: ((Table1 UNION Table2) EXCEPT Table3) INTERSECT Table4.

+   4. PROC SQL evaluates the entire expression to produce a single output result set.