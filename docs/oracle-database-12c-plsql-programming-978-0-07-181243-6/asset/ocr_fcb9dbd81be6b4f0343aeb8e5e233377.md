always limit which rows should be changed by providing a WHERE clause or a correlated join.
The list of columns in the SET clause of an UPDATE statement is the expression list.
Changes by the UPDATE statement are hidden until committed in an Oracle database, but are
immediately visible in nontransactional databases. Oracle is always in transaction mode by default.

# Generic Update by Values and Queries

Some UPDATE statements use date, numeric, or string literals in the SET subclause. The SET
subclause can work with one to all columns in a table, but you should never update a primary
surrogate key column. Any update of the externally known identifier column risks compromising
the referential integrity of primary and foreign keys.

The generic UPDATE statement prototype with values resetting column values looks like this:

```
UPDATE some_table
SET    column_name = 'expression'
[,    column_name = 'expression' [, ...]]
WHERE  [NOT] column_name = [(= | <> | > | >= | < | <=)
    [NOT] ({IN | EXISTS} | IS NULL)] 'expression'
[(AND | OR) [NOT] comparison_operation [...]] ;
```

The target table of an UPDATE statement can be a table or updatable view. An expression
can be a numeric or string literal or the return value from a function or subquery. The function
or subquery must return only a single-row of data that matches the data type of the assignment
target. The right operand of the assignment may contain a different data type when its type can
be implicitly cast to the column's data type, or explicitly cast to it with the CAST function. In the
generic example, a subquery needs to return a single column and row (this type of subquery is
a scalar subquery or SQL expression). Ellipses replace multiple listings in the SET and WHERE
clauses.

The WHERE clause lets you evaluate truth or non-truth, which is the purpose of each comparison
operation. The comparison operators in the prototype are broken into sets of related operators by
using curly braces: first the math comparisons, then the set and correlation comparisons, and finally
the null comparison. The AND, OR, and NOT are logical operators. The AND operator evaluates
the truth of two comparisons or, with enclosing parentheses, the truth of sets of comparison operations.
The OR operator evaluates the truth of one or the other comparison operator, and it employs
short-circuit evaluation (the statement is true when the first comparison is true). The negation
operator (NOT) checks whether a statement is false.

An actual UPDATE statement against an item table would look like this when you enter the
actual movie name in lieu of a placeholder value:

```
SQL> UPDATE item
2   SET    item_title = 'Pirates of the Caribbean: On Stranger Tides'
3   ,      item_rating = 'PG-13'
4   WHERE  item_title = 'Pirates of the Caribbean 4';
```

Variations to this syntax exist in Oracle, but this is the basic form for UPDATE statements.
Specifics for how Oracle handles it are provided in the following section.

# Oracle Update by Values and Queries

The biggest difference between Oracle and other databases is that Oracle allows you to reset
record structures, not just columns. Recall from the discussion of tables earlier in this appendix