| Type of Outer Join | Output |
| :--- | :--- |
| Right | All matching rows plus nonmatching rows from the second table specified in the FROM clause (the right table) |
| Full | All matching rows plus nonmatching rows in both tables |

The syntax of an outer join is shown below.

```
General form, SELECT statement for outer join:
SELECT column-1|..., column-n>
FROM table-1 | view-1
LEFT JOIN | RIGHT JOIN | FULL JOIN
table-2 | view-2
ON join-condition(s)
<other clauses>;
```

where
LEFT JOIN, RIGHT JOIN, FULL JOIN
are keywords that specify the type of outer join.
ON
specifies join-condition(s), which are expression(s) that specify the column or columns on
which the tables are to be joined.
<other clauses>
refers to optional PROC SQL clauses.

Note: To further subset the rows in the query output, you can follow the ON clause with a WHERE clause. The WHERE clause subsets the individual detail rows before the outer join is performed. The ON clause then specifies how the remaining rows are to be selected for output.

Note: You can perform an outer join on only two tables or views at a time. Views are covered later in this chapter.

Consider how each type of outer join works.

# Using a Left Outer Join

A left outer join retrieves all rows that match across tables, based on the specified matching criteria (join conditions), plus nonmatching rows from the left table (the first table specified in the FROM clause).

Suppose you are using the following PROC SQL left join to combine the two tables One and Two. The join condition is stated in the expression following the ON keyword. The two tables and the three rows of output are shown below: