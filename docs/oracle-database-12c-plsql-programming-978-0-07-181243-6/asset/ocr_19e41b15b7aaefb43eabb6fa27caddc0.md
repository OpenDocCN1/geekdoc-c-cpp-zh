with syntax to return a portion of the total rows. That's accomplished by adding the PERCENT keyword to the FETCH FIRST clause, like this replacement to line 3:

```
3 FETCH FIRST 20 PERCENT ROWS ONLY;
```

Oracle Database 12c also enables you to skip rows before reading a limited set of records. It's a top-n query from somewhere in the midst of the return set. The syntax is for a modified line 3:

```
3 OFFSET 20 ROWS FETCH FIRST 20 ROWS ONLY;
```

The minimum valid OFFSET value is 0. That's important to know when you parameterize a top-n query.

You can parameterize the statement by using bind variables, like this:

```
3 OFFSET :bv_offset ROWS FETCH FIRST :bv_rows ROWS ONLY;
```

You should always use the OFFSET clause when you want to parameterize a top-n query because it lets you write a single statement for two purposes. One lets you read from the beginning of the record set when you provide a zero OFFSET value to the statement. The other lets you read from any point other than the beginning of the set. You only read to the end of actual rows when the :bv_rows value exceeds the remaining records.

It's also possible to use the FETCH FIRST and OFFSET clauses inside PL/SQL blocks as implicit cursors. You can use them in a SELECT-INTO statement or as the definition of a static cursor. You can also use bind variables inside an anonymous PL/SQL block.

The following shows how to use a SELECT-INTO query:

```
SQL> DECLARE
 2  /* Declare a local variable. */
 3  lv_item_title VARCHAR2(60);
 4  BEGIN
 5  /* Select the variable into a local variable. */
 6  SELECT i.item_title
 7  INTO   lv_item_title
 8  FROM   item i
 9  FETCH FIRST 1 ROWS ONLY;
10 dbms_output.put_line('['||lv_item_title||']');
11 END;
12 /
```

Line 9 fetches only the first row from the query. It's also possible to include the OFFSET clause on line 9, like

```
9 OFFSET 5 ROWS FETCH FIRST 1 ROWS ONLY;
```

As mentioned, you can embed bind variables inside an anonymous PL/SQL block. You would use the following, provided the value of :bv_size is 1:

```
9 OFFSET :bv_offset ROWS FETCH FIRST :bv_size ROWS ONLY;
```

The limitation of 1 on the value of the :bv_rows variable exists because a SELECT-INTO statement can only return one row. If the :bv_rows value was greater than 1, you'd return an ORA-01422 exception, which tells you that the row returns too many rows.