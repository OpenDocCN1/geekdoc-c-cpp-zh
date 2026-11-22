other syntax. That's a great question! There's not much added value with date, numeric, or string literals from the pseudo-table dual; rather, the value occurs when the source is a row returned from a query. The record structure syntax allows you to assign a row's return values directly from a single-row subquery with multiple columns to a row of the target table.

Here's an example of an assignment from a subquery to record structure:

```
SQL> UPDATE item
2   SET (item_title, item_rating) =
3     (SELECT item_title, item_rating
4       FROM item
5       WHERE item_barcode = 'B004ABZW0G')
6   WHERE item_title = 'Pirates of the Caribbean 4';
```

The item_title and item_rating values from the subquery are assigned to the equivalent columns in the item table when the item_title column holds the string literal value. The power of this type of assignment increases when you add correlation, because you can process sets of data in a single UPDATE statement. (That's covered in the “Update by Correlated Queries” section later in the chapter).

Two specialized forms of UPDATE statements are included in the Oracle Database 12c database. One works with collections of object types, and the other works with scalar and large object types. The ability to use the result of the TABLE function inside an UPDATE statement lets you update nested tables (collections of object types). A RETURNING INTO clause supports scalar and large objects by returning the values or references from the UPDATE statement to the calling scope. The calling scope is the SQL*Plus session in the examples but could be an external program written in PL/SQL or C, C++, C#, or Java. This technique provides you with access to recently updated values without requerying the table, and in the case of large objects this technique allows you to read and write to large objects through a web application.

# RETURNING INTO Clause

You can append the RETURNING INTO clause to any UPDATE statement. The RETURNING INTO clause lets you retrieve updated column values into locally scoped variables. This lets you avoid requerying the columns after the UPDATE statement.

We can use a brief example to demonstrate this concept because even the shortest example can use session-level bind variables. The bind variables eliminate the need for a procedural programming language such as Java or PHP to demonstrate the concept. As Appendix A describes, SQL*Plus commands declare session-level bind variables. This example requires a pair of session-level variables to act as the target of the RETURNING INTO clause. You can declare these two bind variables with this syntax:

```
SQL> VARIABLE bv_title VARCHAR2(60)
SQL> VARIABLE bv_rating VARCHAR2(60)
```

The following demonstrates an UPDATE statement that uses the RETURNING INTO phrase:

```
SQL> UPDATE item
2   SET (item_title,item_rating) =
3     (SELECT 'Pirates of the Caribbean: On Stranger Tides',
4            , 'PG-13'
```