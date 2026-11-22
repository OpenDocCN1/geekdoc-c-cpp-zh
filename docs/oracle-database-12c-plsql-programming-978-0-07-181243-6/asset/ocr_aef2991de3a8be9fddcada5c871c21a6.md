You can use this anonymous block to test the wrapping procedure:

```
SQL> BEGIN
  2  dbms_ddl.create_wrapped(
  3    'CREATE OR REPLACE FUNCTION hello_world RETURN STRING AS '
  4    || 'BEGIN '
  5    || '  RETURN ''Hello World!''; '
  6    || 'END;');'
  7  END;
  8  /
```

After creating the hello_world function, you can query it by using the following SQL*Plus column formatting and query:

```
SQL> COLUMN message FORMAT A20 HEADING "Message"
SQL> SELECT hello_world AS message FROM dual;
```

```
Message
----------
Hello World!
```

You can describe the function to inspect its signature and return type:

```
SQL> DESCRIBE hello_world
FUNCTION hello_world RETURNS VARCHAR2
```

Any attempt to inspect its detailed operations will yield an obfuscated result. You can test this by querying the stored function implementation in the text column of the user_source table, like the following:

```
SQL> COLUMN text FORMAT A80 HEADING "Source Text"
SQL> SET PAGESIZE 49999
SQL> SELECT text FROM user_source WHERE name = 'HELLO_WORLD';
```

The following output is returned:

```
FUNCTION hello_world wrapped
a000000
369
abcd
... et cetera ...
```

The procedure can be rewritten to use a table of strings, as follows:

```
DECLARE
  source   DBMS_SQL.VARCHAR2S;
  stmt     VARCHAR2(4000);
BEGIN
  source(1) := 'CREATE FUNCTION hello_world2 RETURN VARCHAR2 IS ';
  source(2) := '  BEGIN RETURN 2;';
  source(3) := '  END;';
  DBMS_DDL.CREATE_WRAPPED(ddl => source, lb => 1, ub => source.COUNT);
END;
/
```