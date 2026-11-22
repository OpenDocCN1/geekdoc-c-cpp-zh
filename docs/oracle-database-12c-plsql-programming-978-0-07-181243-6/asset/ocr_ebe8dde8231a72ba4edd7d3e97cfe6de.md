```
9   lv_name   VARCHAR2(10) := 'World';
10  BEGIN
11  /* Check input name and substitute a valid value. */
12  IF pv_name IS NOT NULL THEN
13      lv_name := pv_name;
14  END IF;
15  /* Return the phrase. */
16  RETURN 'Hello '||lv_name||'!';
17  END;
18  /
```

Lines 3 through 7 specify the authorized list of callers, which is known as a white list. White lists authorize a list of functions, procedures, packages, and object types to perform some activity. They're the opposite of black lists, which disallow access to a list of functions, procedures, packages, and object types. After you white list the hello_who function, you can attempt to call it from a query, like this:

```
SQL> SELECT hello_who('Henry') AS "Salutation"
  2   FROM   dual;
```

It raises the following exception:

```
SELECT hello_who('Henry') AS "Salutation"
       *
ERROR at line 1:
ORA-06552: PL/SQL: Statement ignored
ORA-06553: PLS-904: insufficient privilege to access object HELLO_WHOM
```

At present, there doesn't appear to be any way to grant privileges to queries from a schema. That means you need to wrap a call to the hello_world function in one of the authorized modules, like this gateway function:

```
SQL> CREATE OR REPLACE FUNCTION gateway
  2    (pv_name IN VARCHAR2 ) RETURN VARCHAR2 IS
  3  BEGIN
  4    /* Return the phrase. */
  5    RETURN hello_who(pv_name);
  6  END;
  7  /
```

When you call the authorized gateway function from a query, like this:

```
SQL> SELECT gateway('Samuel') AS "Salutation"
  2   FROM   dual;
```

it calls the white-listed hello_who function on line 5 and returns the following result:

```
Salutation
------------
Hello Samuel!
```