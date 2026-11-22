PLS-00308: this construct is not allowed as the origin of an assignment
ORA-06550: line 10, column 5:
PL/SQL: SQL Statement ignored

While you can't transfer the contents of a cursor's row type to an object type's constructor, you can use a FOR loop to transfer a cursor's row type to an object.

# The FOR Loop Variant of a Static Cursor

A cursor FOR loop statement can support direct assignment from any type of variable by implementing a dynamic SELECT statement. You embed local variables or cursor parameters in SELECT statements to create a dynamic SELECT statement. A static FOR loop statement uses a static SELECT statement in lieu of a dynamic SELECT statement.

While you can't call a FOR loop with parameters when the cursor is static, you can assign values from the static cursor inside the FOR loop statement. It's done by using the FOR loop's cursor index. That's because, unlike a range FOR loop, where the cursor index is a PLS_INTEGER data type, a cursor FOR loop's cursor index is an indirect reference to the rows returned from the cursor.

You can assign a record structure to a matching record structure variable. Likewise, you can assign a scalar element of a record structure to a matching scalar variable. The lv_record variable can be declared by using either an explicit record type or %ROWTYPE anchored to a local or shared cursor variable.

The following demonstrates assigning a record structure from the cursor index:

```
SQL> DECLARE
  2    ... same as previous example ...
  7  BEGIN
  8    FOR i IN C LOOP
  9      lv_record := i;
 10      dbms_output.put_line('Title ['||lv_record.title||']');
 11    END LOOP;
 12  END;
 13  /
```

Line 9 shows the assignment of the FOR loop iterator to the lv_record variable. As mentioned, this only works for PL/SQL-only record data structures.

You can assign elements from the cursor to scalar variables of a matching type or to fields of the anchored record types. An alternate line 9 assigns a SELECT-list element to a field of the lv_record data type (an anchored record created by using the %ROWTYPE attribute):

```
9 lv_record.item_title := i.item_title;
```

You also can assign the cursor to a SQL object type constructor. You do that by passing the SELECT-list elements as call parameters to the object type constructor. For example, suppose you defined the following object type before running the program:

```
SQL> CREATE OR REPLACE
  2  TYPE item_object IS OBJECT
  3  ( id   NUMBER
  4  , title VARCHAR2(60));
  5  /
```