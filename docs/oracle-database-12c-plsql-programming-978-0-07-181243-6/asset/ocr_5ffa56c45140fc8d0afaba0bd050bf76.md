These changes raise the following error stack:

```
FROM TABLE(implicit_convert)) LOOP
*
ERROR at line 6:
ORA-06550: line 6, column 28:
PLS-00382: expression is of wrong type
ORA-06550: line 6, column 22:
PL/SQL: ORA-22905: cannot access rows from a non-nested table item
ORA-06550: line 5, column 13:
PL/SQL: SQL Statement ignored
ORA-06550: line 7, column 26:
PLS-00364: loop index variable 'I' use is invalid
ORA-06550: line 7, column 5:
PL/SQL: Statement ignored
```

There's good news about this type of failure. You can convert the PL/SQL associative array by wrapping it in a pipelined table function. Yes, pipelined table functions still have a key purpose in our PL/SQL world. Let's say you want to eliminate the bodiless package in which you've defined the PL/SQL associative array. To do so, you would refactor the code into an anonymous block unit, like

```
SQL> DECLARE
  2   TYPE local_table IS TABLE OF VARCHAR2(20)
  3   INDEX BY BINARY_INTEGER;
  4   lv_index   NUMBER := 1;    -- Counter variable.
  5   lv_list    local_table;   -- Local PL/SQL collection.
  6   CURSOR c IS SELECT person FROM honeymooners;
  7   BEGIN
  8     FOR i IN C LOOP
  9       lv_list(lv_index) := i.person;
 10       lv_index := lv_index + 1;
 11   END LOOP;
 12   FOR i IN (SELECT column_value
 13             FROM TABLE(lv_list)) LOOP
 14     dbms_output.put_line(i.column_value);
 15   END LOOP;
 16   END;
 17   /
```

This block unit fails, but not for the same reason that trying to process the associative array as a return value from a PL/SQL function fails, although the error stack might lead you to conclude they fail for the same reason. This one fails because the PL/SQL type isn't defined in the database catalog, and Oracle Database has no way to look it up. That means Oracle Database doesn't know what it's translating to an equivalent SQL data type.

Although Oracle doesn't explain it performs magic like this conversion, I can venture a guess. Right or wrong, my guess is that Oracle maps the implicit PL/SQL collection to an explicit SQL table collection. If that's too technical for you at this early point in the book, don't be concerned. Chapter 8 explains these composite data types (collections) in great depth.

In short, you can assign a local PL/SQL variable to a local SQL context. You can't, at present, assign a non-local PL/SQL associative array result from a function.