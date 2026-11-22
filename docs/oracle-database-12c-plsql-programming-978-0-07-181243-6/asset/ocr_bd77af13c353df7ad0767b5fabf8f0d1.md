# SQL Scope Access in Oracle Database 12c

Oracle Database 12c makes some changes in SQL scope access within PL/SQL blocks. You can embed a locally defined PL/SQL collection inside a SQL statement, but you can't embed a call to a local function that returns a PL/SQL collection.

To examine how you leverage the changes in SQL scope access, you need to create a PL/SQL associative array, which can be done in a PL/SQL package. The following creates a bodiless package whose sole purpose is to define a PL/SQL associative array data type:

```
SQL> CREATE OR REPLACE PACKAGE type_defs IS
 2   TYPE plsql_table IS TABLE OF VARCHAR2(20)
 3   INDEX BY BINARY_INTEGER;
 4 END type_defs;
 5 /
```

Next, you define a schema-level function that returns a collection of the plsql_table data type defined in the type_defs PL/SQL package. The definition of the return type variable uses the package name, a dot (.), and a data type, like

```
SQL> CREATE OR REPLACE FUNCTION implicitly_convert
 2   RETURN type_defs.plsql_table IS
 3   lv_index NUMBER := 1;   -- Counter variable.
 4   lv_list  TYPE_DEFS.PLSQL_TABLE; -- Collection variable.
 5   CURSOR c IS SELECT person FROM honeymooners;
 6 BEGIN
 7   FOR i IN c LOOP
 8    lv_list(lv_index) := i.person;
 9    lv_index := lv_index + 1;
10   END LOOP;
11   RETURN lv_list;   -- Return locally scope PL/SQL collection.
12 END;
13 /
```

Line 4 declares a PL/SQL collection data type, and line 11 returns it from any call to the implicitly_convert function.

The following code block tests the changes in SQL scope access by declaring a local lv_list variable of the PL/SQL associative array data type defined in the type_defs package:

```
SQL> DECLARE
 2   lv_list TYPE_DEFS.PLSQL_TABLE; -- Local PL/SQL collection.
 3 BEGIN
```