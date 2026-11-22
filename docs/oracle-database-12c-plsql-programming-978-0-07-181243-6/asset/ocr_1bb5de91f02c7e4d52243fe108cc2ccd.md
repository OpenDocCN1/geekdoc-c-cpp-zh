The OUTER APPLY is a variation of a left join operation. The OUTER APPLY works to create an outer join between a table or set of joined tables and an inline view. The inline view must contain a WHERE clause that resolves the relationship between the result set on the left and the inline view on the right. All rows from the table on the left side of the join are returned with matching results from the collection or null values.

This is an example that implements an OUTER APPLY join:

```
SQL> SELECT i.item_title
  2  FROM item i OUTER APPLY
  3         (SELECT *
  4          FROM rental_item ri
  5          WHERE i.item_id = ri.item_id
  6          OFFSET 0 ROWS FETCH FIRST 1 ROWS ONLY );
```

The LATERAL clause designates a subquery as a lateral inline view. You can specify the tables that appear to the left of the lateral inline view within the FROM clause of a query. You encounter some restrictions when you use a lateral inline view, such as:

+   - You can't use the PIVOT clause, UNPIVOT clause, or table reference clause.
+   - You can't use a left correlation when a lateral inline view contains a query partition clause and appears on the right side of a join clause.
+   - You can't use a left correlation to the first table in a right outer join or full outer join within a lateral view.

The LATERAL clause, part of the ANSI SQL standard, extends Oracle's inline view syntax. While the following query could easily be rewritten as an INNER JOIN, it demonstrates the limitation fixed by Oracle Database 12c's LATERAL clause:

```
SQL> SELECT *
  2  FROM contact c CROSS JOIN
  3         (SELECT *
  4          FROM member m
  5          WHERE c.member_id = m.member_id );
```

The previous query attempts to write an inline view that contains a correlated subquery. It generates the following error message:

```
WHERE c.member_id = m.member_id
*
ERROR at line 5:
ORA-00904: "C"."MEMBER_ID": invalid identifier
```

The error means that it can't find the contact table's alias c. The inline view can't find the table's alias because it's unavailable until after the FROM clause is completely parsed. That's why Oracle raises the invalid identifier error (check Chapter 4 for details on identifiers if they're new to you). This same type of error can occur with the CROSS APPLY or OUTER APPLY join operations. The LATERAL clause lets an inline view resolve tables on the left side of a CROSS JOIN operation. It does this by parsing everything before the LATERAL keyword separately. Separating the parsing operation into two pieces lets an inline view on the right side of the LATERAL