Then, you would create a local function in your WITH statement, like

```
SQL> COLUMN person FORMAT A18
SQL> WITH
  2  FUNCTION glue
  3    (pv_first_name VARCHAR2
  4    ,pv_last_name  VARCHAR2) RETURN VARCHAR2 IS
  5    lv_full_name   VARCHAR2(100);
  6  BEGIN
  7    lv_full_name := pv_first_name || ' ' || pv_last_name;
  8    RETURN lv_full_name;
  9  END glue;
 10  SELECT glue(a.first_name,a.last_name) AS person
 11    FROM actor a
 12  /
```

The function on lines 2 through 9 simply concatenates two strings with a single-character white space between them. The semicolons are treated as ordinary characters in the query since the default SQL terminator is disabled. You should also note that the SQL statement is run by the SQL*Plus forward slash and that the complete statement doesn't have a terminating semicolon on line 11.

In this simple example, the actor table contains two actors' names (from the Iron Man movie franchise), and the query returns

![](bbox=[0.13, 0.49, 0.3, 0.55])

You will encounter some parsing difficulty running queries like this when you submit them through tools like Oracle SQL Developer. The easiest fix to those problems is to wrap the query in a view because a view eliminates the need to change the SQLTERMINATOR value at runtime.

This creates a view based on an embedded PL/SQL function within a WITH statement:

```
SQL> CREATE OR REPLACE VIEW actor_v AS
  2  WITH
  3  FUNCTION glue
  4    (pv_first_name VARCHAR2
  5    ,pv_last_name  VARCHAR2) RETURN VARCHAR2 IS
  6  BEGIN
  7    RETURN pv_first_name || ' ' || pv_last_name;
  8  END;
  9  SELECT glue(a.first_name,a.last_name) AS person
 10    FROM actor a
 11  /
```

As you know, a view is nothing more than a stored query. The actor_v view shrinks the glue function by two lines. It removes the declaration of lv_full_name, and replaces the assignment of the concatenated values with a direct return of the result on line 7.