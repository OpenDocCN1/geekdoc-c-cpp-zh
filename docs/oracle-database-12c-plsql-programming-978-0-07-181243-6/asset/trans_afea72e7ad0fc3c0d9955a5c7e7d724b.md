

```
WHERE (salary + commission_percent) > 100000
ORDER BY annual_salary DESC;
```

The optimizer can use an index range scan on a function-based index for queries with an expression in the WHERE clause. The range scan access path has better benefits when the WHERE clause has low selectivity. Selectivity is calculated by dividing cardinality by the number of records in a table. For example, a column with 75 distinct values and 5,000 records has a 1.5 percent selectivity.

## Application Domain Indexes

An application domain index is a customized index designed to support an application. Oracle Database 12c provides extensible indexing to do the following:

- Work with indexes on customized, complex data types such as documents, spatial data, images, video clips, and other unstructured data
- Make use of specialized indexing techniques

You use a cartridge to control the structure and content of a domain index. The database interacts with an application to build, maintain, and search the domain index.

## Bitmap Indexes

A bitmap index stores a bit array for each index key. Bitmap indexes are best suited to data warehousing systems where queries are ad hoc, and work against tables with low cardinality. Bitmap indexes are expensive and ill suited to read-write tables with frequent changes to the data. Bitmaps work best with data that is either read-only or not subject to significant changes.

## Views

Oracle supports ordinary views that are read-only or read-writeable. Here's the basic prototype for creating a view in Oracle:

```
CREATE [OR REPLACE] [NO FORCE] VIEW view_name
[( column_name [inline_constraint] [, ...]
[, CONSTRAINT constraint_name
UNIQUE (column_name) RELY DISABLE NONVALIDATE]
[, CONSTRAINT constraint_name
PRIMARY KEY (column_list) RELY DISABLE NONVALIDATE]
AS select_statement
[WITH [READ ONLY | CHECK OPTION]]
```

The OR REPLACE clause is very helpful because you don't have to drop the previous view before re-creating it with a new definition. Although NO FORCE is the default, FORCE tells the DBMS to create the view even when the query references things that aren't in the database. This is handy when you're doing a major upgrade because you can compile the views concurrently with scripts that change the definition of tables.

You can query the data catalog to find invalid views. This query returns a list of all invalid views in a user's schema:

```
SQL> SELECT object_name
2 , object_type
3 , status
4 FROM user_objects
5 WHERE status = 'INVALID';
```

### Read-writeable Views

A read-writeable view exists when all columns are simply references to a single table, which occurs when a view typically stripes data. A striped view occurs when you implement a filter or virtual private databases (VPDs). Filters can be as simple as a WHERE clause statement that checks whether the current time is between a start_date and end_date column, which is known as temporal striping (striping to a time epoch, and nothing to do with time travel, Star Trek: The Next Generation, or the character “Q” from the same TV series).

You have two alternatives for VPDs—the schema-level security model or the user-level security model. The schema-level security model is based on a database user or schema, while the user-level security model requires you to use an access control list (ACL) and to filter authenticated users by using context information in the session metadata. An ACL is typically a table that lists individual users and their access privileges, and typically all users connect through the same Oracle database user account. Both require you to use the dbms_rls package to add, maintain, and remove security policies.

A temporally bound view is the simplest read-writeable view to illustrate, and it returns all columns for a range of rows stored in the table. You can compare the range of rows to the complete set of rows like a piece of pie from the whole pie, as shown in Figure B-3.

An example of a temporal view is

```
SQL> CREATE OR REPLACE VIEW item_view AS
  2  SELECT *
  3  FROM item i
  4  WHERE SYSDATE
  5  BETWEEN TRUNC(i.start_date) AND NVL(i.end_date, TRUNC(SYSDATE) + 1);
```

An important thing to note about the BETWEEN operator is that the lookup value and both the starting and ending values can’t be null values. Since Oracle doesn’t provide a DATE data type, you can create one by using the TRUNC function, which shaves off the hours and minutes of a date (the values to the right of the decimal point). You find tomorrow by simply adding 1 (or one day) to the truncated SYSDATE value, as shown in the preceding temporal view example.

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_790_0.png)

FIGURE B-3. Virtual private databases

## Read-only Views

A read-only view occurs when the query (SELECT statement) contains a subquery, collection expression, selectivity operator (DECODE function or CASE operator), or DISTINCT operator in the SELECT list; or when the query uses a join, set operator, aggregate function, or GROUP BY, ORDER BY, MODEL, CONNECT BY, or START WITH clause. The last two clauses are hybrid Oracle clauses that support recursive queries. You can't write to base rows when views perform these types of operations. However, you can deploy INSTEAD OF triggers in Oracle that unwind the logic of the query and let you write to the base rows.

The following is an example of a read-only view:

```
SQL> CREATE OR REPLACE VIEW employee_view
2   ( employee_id
3   , employee_name
4   , employee_status
5   , CONSTRAINT pk_employee
6   PRIMARY KEY (employee_id) RELY DISABLE NOVALIDATE)
7   AS
8   SELECT c.contact_id AS employee_id
9   , c.last_name || ' , ' || c.first_name ||
10   CASE
11   WHEN c.middle_name IS NULL
12   THEN ' '
13   ELSE ' ' || c.middle_name
14   END AS employee_name
15   , CASE
16   WHEN c.contact_type = common_lookup_id
17   THEN 'Active'
18   ELSE 'Inactive'
19   END AS employee_status
20   FROM contact c INNER JOIN common_lookup cl
21   ON common_lookup_table = 'CONTACT'
22   AND common_lookup_column = 'CONTACT_TYPE'
23   AND common_lookup_type = 'EMPLOYEE';
```

Line 6 has a primary key constraint on employee_id, which maps inside the subquery to the primary key contact_id column for the contact table. The employee_name column is selectively concatenated from other columns in the contact table, and the employee_status column is fabricated through the combination of an INNER JOIN operator and a CASE operator. While this is intended as a read-only view, only the sales_tax and total columns are nonupdatable, as you can see in the CDB_, DBA_, ALL_, or USER_UPDATABLE_COLUMNS administrative view.

A read-write trigger can contain derived columns or expressions, but you cannot write to those specific columns. You can write through the transaction_view to the underlying transaction table through an INSTEAD OF trigger (see Chapter 13 for more details on INSTEAD OF triggers).

The following creates a view with two derived and nonupdatable columns:

```
SQL> CREATE OR REPLACE VIEW transaction_view AS
  2  SELECT t.transaction_id AS id
  3         , t.transaction_account AS account
  4         , t.transaction_type AS purchase_type
  5         , t.transaction_date AS purchase_date
  6         , t.transaction_amount AS retail_amount
  7         , t.transaction_amount * .0875 AS sales_tax
  8         , t.transaction_amount * 1.0875 AS total
  9         , t.payment_id AS rental_id
 10         , t.payment_method_type AS payment_type
 11         , t.payment_account_number AS account_number
 12         , t.created_by
 13         , t.creation_date
 14         , t.last_updated_by
 15         , t.last_update_date
 16  FROM transaction t;
```

Lines 7 and 8 contain results from a calculation based on column values multiplied by numeric constants. You can write to the base table through this view by providing an override signature that excludes the two derived columns. This appendix discusses the mechanics of using override signatures in the “INSERT Statement” section.

## Object Table Function View

Beyond an ordinary query, you can create a view that uses a PL/SQL object table function. An object table function returns a collection of an ADT or of a UDT. You can read more about ADTs and UDTs in the “Object Types” section later in this appendix. You can also find the UDT object structure and table of the UDT used in the object table function in the “Object Types” section.

You can create object table views to embed calls to autonomous functions or procedures that can record information about the user’s credentials, time of access, and records viewed. This type of approach gives you the opportunity to create pseudo-triggers behind functional query views, and is quite handy when you need to ensure employee compliance with privacy rules, such as those contained in the U.S. Sarbanes-Oxley Act (SOX), Health Insurance Portability and Accountability Act (HIPPA), or Family Educational Rights and Privacy Act (FERPA).

The first step for this type of trigger requires creating a SQL UDT, like the one declared in the “Object Types” section later in this appendix. The second step requires creating a SQL collection of the UDT, which you’ll also find in the “Object Types” section. The third step requires creating an autonomous procedure that can record who accessed what, and when. This is more or less a “who do it” audit without the private eye of fiction—the object table function and autonomous view replace the detective. That third step requires a logging table with a nested table for an unknown number of records and an autonomous procedure to insert the records.

## Business Use Case

Object table function views enable you to capture who queries data and which data they query. They enable you to more fully comply with privacy rules by monitoring which records are accessed.

