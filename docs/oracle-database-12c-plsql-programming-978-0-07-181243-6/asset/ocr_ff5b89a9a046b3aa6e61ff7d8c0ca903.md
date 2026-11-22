that the definition of a table is equivalent to the definition of a record structure, and a record structure is a combination of two or more columns (or fields).

The prototype of an UPDATE statement for Oracle differs from the generic profile, as you can see:

```
UPDATE {some_table | TABLE (query_statement)}
SET {column_name = 'expression' | (column_list) = 'expression_list'}
[, {column_name = 'expression' | (column_list) = 'expression_list'}
[, ...]]
WHERE [NOT] ({column_name | [column_list]}
({= | <> | > | >= | < | <=}
[NOT] {IN | =ANY | =SOME | =ALL } |
[NOT] IS NULL | IS [NOT] EXISTS) 'expression'
[{AND | OR } NOT comparison_operation ]...]
[RETURNING {(column_name | [column_list])
INTO {local_variable | (variable_list)]}];
```

Oracle extends the target of the UPDATE statement from a table or view (traditionally a named query inside the data catalog) to a result set. In Oracle's lexicon, the result set is formally an aggregate result set, which is a fancy way of saying that the result set acts like a normal query's return set in processing memory (inside the System Global Area, or SGA). The TABLE function makes this possible. (The TABLE function was previously known as the THE function—that ancient history from Oracle 8i, although some error message have never been updated and still reflect this relic.)

Oracle also extends the behavior of assignment in the SET operator by allowing you to assign a record structure to another record structure. A (data) record structure in the SET operator is any list of two or more columns from the table definition, which is less than the complete data structure of the table or its definition in the data catalog. Ellipses replace continuing the list of possible elements in the SET and WHERE clauses.

The WHERE clause comparison operators are also expanded in an Oracle database. They're separated by curly braces, like the generic prototype, with math comparators, set comparisons, null comparisons, and correlation. Set comparisons act as lookup operators, and correlation is explained in the “Update by Correlated Queries” section of this appendix.

The RETURNING INTO clause allows you to shift a reference to columns that you've updated but not committed into variables. Those variables are critical to how you update large objects in the database.

Here's an example of how you would use Oracle's record structure assignment operation in a SET clause:

```
SQL> UPDATE item
2 SET (item_title, item_rating) =
3 (SELECT 'Pirates of the Caribbean: On Stranger Tides'
4 , 'PG-13'
5 FROM dual)
6 WHERE item_title = 'Pirates of the Caribbean 4';
```

The values reset the columns item_title and item_rating on all lines where item_title is “Pirates of the Caribbean 4”. The subquery uses string literals inside a query against the dual table. It is straightforward and not much different from the comma-delimited SET clauses for each column. You might wonder why you should bother with implementing this twist on the