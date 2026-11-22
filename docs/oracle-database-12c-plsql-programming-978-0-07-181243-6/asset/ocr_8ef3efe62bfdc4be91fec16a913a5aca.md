function reads the four rows from the table and puts them into a PL/SQL associative array. It then returns the PL/SQL associative array, as shown here:

```
SQL> CREATE OR REPLACE FUNCTION implicit_convert
2   RETURN type_defs.plsql_table IS
3   lv_index NUMBER := 1;    -- Counter variable.
4   lv_list  TYPE_DEFS.PLSQL_TABLE; -- Collection variable.
5   CURSOR c IS SELECT person FROM honneymooners;
6   BEGIN
7   FOR i IN c LOOP
8     lv_list(lv_index) := i.person;
9     lv_index := lv_index + 1;
10  END LOOP;
11  RETURN lv_list; -- Return locally scope PL/SQL collection.
12  END;
13  /
```

Line 2 defines the RETURN type as a PL/SQL associative array. Line 4 declares a local variable of the same PL/SQL associative array as the return type. The loop populates the local variable, and line 11 returns the local variable as a PL/SQL associative array.

The fifth step implements an anonymous block that calls the implicit_convert function. Inside the execution block, the local PL/SQL associative array is passed to a SQL statement, which reads it successfully with the TABLE function.

The unnamed block follows:

```
SQL> DECLARE
2   list  TYPE_DEFS.PLSQL_TABLE;
3   BEGIN
4   list := implicit_convert;
5   FOR i IN (SELECT column_value
6   FROM TABLE(list)) LOOP
7   dbms_output.put_line(i.column_value);
8   END LOOP;
9   END;
10 /
```

Line 2 declares a variable by using the plsql_table type from the type_defs package. Line 4 calls the implicit_convert function and assigns the returned PL/SQL associative array to the local variable. Lines 5 and 6 hold a SELECT statement that uses the locally declared PL/SQL variable inside the TABLE function.

Prior to Oracle Database 12c, the TABLE function can only translate a varray or table collection into a SQL result set. The TABLE function can now translate a local PL/SQL associative array variable in a SQL scope.

The program fails when you comment out the assignment to the local variable on line 4, and replace the local variable with a call to the implicit_convert function on line 6. The changes follow:

```
4 --list := implicit_convert;
5   FOR i IN (SELECT column_value
6   FROM TABLE(implicit_convert())) LOOP
```