# Dynamic Statements with Inputs and Outputs

The ability to bind inputs is powerful and simple using NDS. The terrific thing about getting output variables is that it is so simple. This is a refreshing change over the verbose dbms_sql approach that you can find in the section “Dynamic Statements with Input and Output Variables” later in the chapter. This approach lets NDS provide the equivalent of the dbms_sql package’s Method 3.

The following uses a dynamic statement that returns its outbound values through a PL/SQL cursor variable:

```
SQL> DECLARE
  2   /* Define explicit record structure. */
  3   TYPE title_record IS RECORD
  4     ( item_title   VARCHAR2(60)
  5     , item_subtitle VARCHAR2(60));
  6   /* Define dynamic variables. */
  7   title_cursor   SYS_REFCURSOR;
  8   title_row      TITLE_RECORD;
  9   stmt           VARCHAR2(2000);
 10  BEGIN
 11   /* Set statement. */
 12   stmt := 'SELECT item_title, item_subtitle '
 13        || 'FROM '
 14        || 'WHERE SUBSTR(item_title,1,12) = :input';
 15   /* Open and read dynamic cursor, then close it. */
 16   OPEN title_cursor FOR stmt USING 'Harry Potter';
 17   LOOP
 18     FETCH title_cursor INTO title_row;
 19     EXIT WHEN title_cursor%NOTFOUND;
 20     dbms_output.put_line(
 21      '['||title_row.item_title||'|'||title_row.item_subtitle||']');
 22   END LOOP;
 23   CLOSE title_cursor;
 24   END;
 25  /
```

The NDS statement is dynamic, accepting a single input bind variable on line 14. The OPEN FOR statement on line 16 simply appends the USING clause to accept filtering criteria. The USING clause in this context is IN mode only. If you attempt to specify an OUT mode operation, the parser raises a PLS-00254 error.

You output the results of the query as you would any other reference cursor statement. The “System Reference Cursors” section in Chapter 4 covers system reference cursors.

A bulk operation is also possible in NDS. Chapter 3 has a section called “Bulk Statements” that you may cross reference while working through the bulk processing examples. You simply call the FETCH BULK COLLECT INTO statement. This is demonstrated in the next query:

```
SQL> DECLARE
  2   /* Define explicit record structure. */
  3   TYPE title_record IS RECORD
  4     ( item_title   VARCHAR2(60)
  5     , item_subtitle VARCHAR2(60));
```