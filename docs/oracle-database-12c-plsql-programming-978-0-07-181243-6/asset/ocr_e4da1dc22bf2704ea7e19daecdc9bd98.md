This approach lets you enter the SELECT columns natively in the statement because they're OUT mode variables. You need to define the columns before executing the statement and then copy the column values to a local variable after fetching them. You reference columns by position and local variables by name. This differs for the IN mode variable, which uses a semicolon to identify it as a replacement variable (or bind variable).

This query should return

![](bbox=[0.05, 0.22, 0.35, 0.24])

You've now seen how to return a single row, but more often than not you return more than one row. The following example performs a row-by-row query and prints the contents of the returned rows:

```
SQL> DECLARE
   2   c
   3   fdkh
   4   statement
   5   lv_item1
   6   lv_item2
   7   lv_item_title
   8   lv_item_subtitle
   9   BEGIN
  10  /* Build and parse SQL statement. */
  11   statement := 'SELECT item_title'||CHR(10)
  12             || '         ,item_subtitle'||CHR(10)
  13             || '   FROM item'
  14             || '  WHERE item_id BETWEEN :item1 AND :item2'||CHR(10)
  15             || '   AND item_type = :itemtype';
  16   dbms_sql.parse(c,statement,dbms_sql.native);
  17  /* Define column mapping and execute statement. */
  18   dbms_sql.define_column(c,1,item_title,60); -- Define OUT mode variable.
  19   dbms_sql.define_column(c,2,item_subtitle,60); -- Define OUT mode variable.
  20   dbms_sql.bind_variable(c,':item1',item1); -- Bind IN mode variable.
  21   dbms_sql.bind_variable(c,':item2',item2); -- Bind IN mode variable.
  22   fdkh := dbms_sql.execute(c);
  23  /* Read results. */
  24   LOOP
  25     EXIT WHEN dbms_sql.fetch_rows(c) = 0; -- No more results.
  26    /* Copy and print. */
  27     dbms_sql.column_value(c,1,item_title); -- Copy column to variable.
  28     dbms_sql.column_value(c,2,item_subtitle); -- Copy column to variable.
  29     dbms_output.put_line(
  30       '['||item_title||' ]['||NVL(item_subtitle,'None')||']');
  31   END LOOP;
  32   dbms_sql.close_cursor(c);
  33   END;
  34  /
```

You define the column mapping once for each column on lines 18 and 19, and you bind variables once on lines 20 and 21, respectively. You also need to copy each row's column values to the local variable to process them, as shown on lines 27 and 28 in the preceding loop.