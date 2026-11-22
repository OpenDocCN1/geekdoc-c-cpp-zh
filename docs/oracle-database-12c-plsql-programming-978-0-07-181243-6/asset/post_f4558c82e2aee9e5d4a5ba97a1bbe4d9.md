
Line 1 declares inline1 as a runtime view, while lines 2 through 7 implement a query that joins both the address and street_address tables. Likewise, line 8 declares inline2 as a runtime view, while lines 9 through 14 implement a join between the contact table and the inline1 view. Line 15 runs a query based on the inline2 runtime view. Oracle Database 12c provides the new CROSS APPLY, OUTER APPLY, and LATERAL joins, as qualified in Chapter 2. These new cross join operations let you rewrite the preceding WITH clause into a correlated query between two runtime views.

Oracle Database 12c introduces PL/SQL functions inside the WITH clause. The only catch comes when you try to run them, because they have embedded semicolons. Let's say you run the command from inside SQL*Plus. You would first disable the default SQL terminator, a semicolon (;), with this SQL*Plus command:

```
SET SQLTERMINATOR OFF
```

Then, you can create a local function in your WITH statement, like this:

```
SQL> COLUMN person FORMAT A18
SQL> WITH
  2   FUNCTION glue
  3     ( pv_first_name VARCHAR2
  4       , pv_last_name VARCHAR2) RETURN VARCHAR2 IS
  5     lv_full_name VARCHAR2(100) ;
  6   BEGIN
  7     lv_full_name := pv_first_name || ' ' || pv_last_name;
  8     RETURN lv_full_name;
  9   END;
 10   SELECT glue(a.first_name,a.last_name) AS person
 11   FROM actor a
 12   /
```

The function on lines 2 through 9 simply concatenates two strings with a single-character white space between them. The semicolons are treated as ordinary characters in the query since the default SQL terminator is disabled. You should also note that the SQL statement is run by the SQL*Plus forward slash and that the complete statement doesn't have a terminating semicolon on line 11.

In this simple example, the actor table contains two actors' names (from the Iron Man franchise), and the query returns

| PERSON |
| :--- |
| Robert Downey |
| Gwyneth Paltrow |

You will encounter some parsing difficulty running queries like this when you submit them through tools such as Oracle SQL Developer. The easiest fix to those problems is to wrap the query in a view, because calls through tools to SQL*Plus disallow changing the SQLTERMINATOR value. Only the interactive SQL*Plus mode lets you change the SQLTERMINATOR value. This means you can't write and run a dynamic SELECT statement with a WITH clause that has an embedded PL/SQL function. Embedding this type of query inside a view is your only feasible option to call them from your application software.

The following DDL statement creates a view based on an embedded PL/SQL function within a WITH statement:

```
SQL> CREATE OR REPLACE VIEW actor_v AS
  2  WITH
  3  FUNCTION glue
  4  ( pv_first_name VARCHAR2
  5  , pv_last_name VARCHAR2) RETURN VARCHAR2 IS
  6  BEGIN
  7  RETURN pv_first_name || ' ' || pv_last_name;
  8  END;
  9  SELECT glue(a.first_name,a.last_name) AS person
 10  FROM actor a
 11  /
```

As you know, a view is nothing more than a stored query. The actor_v view shrinks the glue function by two lines. It removes the declaration of lv_full_name and replaces the assignment of the concatenated values with a direct return of the result on line 7.

If you want to run ordinary SQL commands with the default semicolon, you should reenable the default SQL terminator:

```
SET SQLTERMINATOR ON
```

The obvious benefit of the WITH clause is that it runs once and can be used multiple times in the scope of the query. Likewise, you can embed functions that have a local scope to a single query. Some ask, why use a WITH clause when you can use the global temporary table? Tom Kyte answered that in his Ask Tom column, stating more or less that the optimizer can merge the WITH clause with the rest of the statement, while a global temporary table can't.

## Hierarchical Queries

You can use hierarchical queries to step through tree-like data stored in self-referencing tables, like those shown in Figure B-11 for organizations and organizational structures. The org_structure table in Figure B-11 contains two foreign keys (org_parent_id and org_child_id), both of which reference the organization_id column.

The topmost node, or root node, contains 0 as an org_parent_id because organizations start numbering at 1. You could also define the root node org_parent_id as a null value. Bottom nodes, or leaf nodes, are those organizations that appear as org_child_id but not as org_parent_id.

This section shows you four hierarchical query techniques:

- How to navigate a complete tree from the top down and order by siblings
- How to navigate from a leaf, or any intermediary, node up a tree to the root node and how to limit the depth of traversal
- How to find all leaf nodes and use the result to navigate several trees concurrently
- How to use NOCYCLE to identify rows that cause an ORA-01436 error, which means the tree-linking relationship is broken

FIGURE B-11. Flexible organization hierarchy

As a quick caveat, the START WITH clause is technically optional. If you exclude it, all nodes are root nodes and the default depth is only two. So, practically, it's not optional for meaningful work.

## Down the Tree

This query allows you to navigate down the tree from the root node. You navigate down the tree when the PRIOR keyword precedes the child or dependent node. The SQL*Plus formatting commands generate the output shown.

```
COL org_id FORMAT A12
COL org_name FORMAT A12

SELECT   LPAD ( ' ', 2 * (LEVEL - 1)) || os.org_child_id AS org_id
,        o.organization_name org_name
FROM     organization o
,        org_structure os
WHERE    o.organization_id = os.org_child_id
START WITH os.org_parent_id = 0
CONNECT BY PRIOR os.org_child_id = os.org_parent_id;
```

It produces the following output:

| ORG_ID | ORG_NAME |
|--------|----------|
| 1 | One |
| 2 | Two |
| 5 | Five |
| 11 | Eleven |
| 12 | Twelve |
| 6 | Six |
| 13 | Thirteen |
| 14 | Fourteen |
| 20 | Twenty |
| 3 | Three |
| 7 | Seven |
| 15 | Fifteen |
| 8 | Eight |
| 16 | Sixteen |
| 17 | Seventeen |
| 4 | Four |
| 9 | Nine |
| 18 | Eighteen |
| 19 | Nineteen |
| 10 | Ten |

If there were an offending row in the table that didn't have a connecting parent and child set of foreign keys, you'd raise an ORA-01436 error. It means you can't CONNECT BY PRIOR because a row's values are nonconforming. You can enter a row to break the hierarchy provided that the org_parent_id and org_child_id have the same value. Then, this modified query will identify the offending row for you:

```
SELECT LPAD(' ', 2 * (LEVEL - 1)) || os.org_child_id AS org_id
,
FROM organization o
,
organization os
WHERE o.org_parent_id = os.org_child_id
START WITH os.org_parent_id = 0
CONNECT BY NOCYCLE PRIOR os.org_child_id = os.org_parent_id;
```

The next query changes the output because it orders by siblings. This means that the numeric ordering of the parent and child nodes are overridden.

```
SELECT LPAD(' ', 2 * (LEVEL - 1)) || os.org_child_id AS org_id
,
FROM organization o
,
organization os
WHERE o.organization_id = os.org_child_id
START WITH os.org_parent_id = 0
CONNECT BY PRIOR os.org_child_id = os.org_parent_id
ORDER SIBLINGS BY
o.organization_name;
```

The sort now represents a tree in alphabetical ordering of the organization name:

| ORG_ID | ORG_NAME |
| :--- | :--- |
| 1 | One |
| 4 | Four |
| 9 | Nine |
| 18 | Eighteen |
| 19 | Nineteen |
| 10 | Ten |
| 3 | Three |
| 8 | Eight |
| 17 | Seventeen |
| 16 | Sixteen |
| 7 | Seven |
| 15 | Fifteen |
| 2 | Two |
| 5 | Five |
| 11 | Eleven |
| 12 | Twelve |
| 6 | Six |
| 14 | Fourteen |
| 20 | Twenty |
| 13 | Thirteen |

## Up the Tree

The following query switches the position of the PRIOR keyword. It now precedes the parent node. This means that it will go up the tree. The START WITH clause in this case starts with an intermediate node.

```
SELECT LPAD(' ', 2*(LEVEL - 1)) || os.org_child_id AS org_id
, o.organization_name org_name
FROM organization o
, org_structure os
WHERE o.organization_id = os.org_child_id
START WITH os.org_child_id = 6
CONNECT BY os.org_child_id = PRIOR os.org_parent_id;
```

The output is

| ORG_ID | ORG_NAME |
| :--- | :--- |
| 6 | Six |
| 2 | Two |
| 1 | One |
