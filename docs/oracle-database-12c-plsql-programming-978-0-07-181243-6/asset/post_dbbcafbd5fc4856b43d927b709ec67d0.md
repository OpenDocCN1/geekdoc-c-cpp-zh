
## Debugging Tips for DBMS_SQL with SELECT Statements

It is critical when working with scalar variable-length strings that you provide a physical size to the dbms_sql.define_columns procedure. You must also do so when returning a scalar RAW data type. If you forget to provide the physical size, the dbms_sql package raises a PLS-00307 error. The error says too many declarations of define_column match this call. The error is actually a bit tricky because it involves how implicit casting works when calling this function.

You can make your life easier by simply providing the fourth parameter, which is the length of a CHAR, RAW, or VARCHAR2 data type.

This syntax is probably among the most tedious for the DBMS_SQL package, regardless of whether you're returning one value, row-by-row values, or bulk statement values. You should consider the NDS OPEN FOR clause for these types of operation because it's simpler.

The row-by-row and bulk processing examples are covered in separate subsections.

## Row-by-Row Statement Processing

The sample program shows you how to process single- and multiple-row returns from a dynamic SELECT statement. These examples depend on the item table that is built by the create_store.sql script discussed in the Introduction of this book.

The single-row statement is

```
SQL> DECLARE
  2    c
  3    fdbk
  4    statement
  5    lv_item_id
  6    lv_item_title
  7    lv_item_subtitle
  8  BEGIN
  9    /* Build and parse SQL statement. */
 10    statement := 'SELECT item_title'||
 11               || ' FROM item'
 12               || ' WHERE item_id = :item_id' || CHR(10)
 13               || ' WHERE item_id = :item_id';
 14    dbms_sql.parse(c,statement,dbms_sql.native);
 15    /* Define column mapping, execute statement, and copy results. */
 16    dbms_sql.define_column(c,1,item_title,60); -- Define OUT mode variable.
 17    dbms_sql.define_column(c,2,item_subtitle,60); -- Define OUT mode variable.
 18    dbms_sql.define_column(c,1,item_id,'c',item_id); -- Bind IN mode variable.
 19    fdbk := dbms_sql.execute_and_fetch(c);
 20    dbms_sql.column_value(c,1,item_title); -- Copy query column to variable.
 21    dbms_sql.column_value(c,2,item_subtitle); -- Copy query column to variable.
 22    dbms_sql.close_cursor(c); -- Process, print, and close cursor. */
 23    /
 24    dbms_output.put_line('['||NVL(item_title,'None')||']');
 25    dbms_sql.close_cursor(c);
 26  END;
 27  /
```

This approach lets you enter the SELECT columns natively in the statement because they're OUT mode variables. You need to define the columns before executing the statement and then copy the column values to a local variable after fetching them. You reference columns by position and local variables by name. This differs for the IN mode variable, which uses a semicolon to identify it as a replacement variable (or bind variable).

This query should return

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_604_0.png)

You've now seen how to return a single row, but more often than not you return more than one row. The following example performs a row-by-row query and prints the contents of the returned rows:

```
SQL> DECLARE
   2   c
   3   fdbk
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
  22   fdbk := dbms_sql.execute(c);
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

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_605_0.png)

```
[Casino Royale] [None]
[Die Another Day] [None]
[Die Another Day] [2-Disc Ultimate Version]
[Golden Eye] [Special Edition]
[Tomorrow Never Dies] [None]
[Tomorrow Never Dies] [Special Edition]
```

You've now seen how to process single- and multiple-row returns from a SELECT statement.

The next section shows you how to manage bulk SELECT operations.

## Bulk Statement Processing

Bulk processing is often a better solution then row-by-row statements. You should use NDS for this behavior, not dbms_sql. The BULK COLLECT INTO clause would only work in the context of a PL/SQL block. The dbms_sql binding process isn't designed to support SQL statements inside anonymous blocks. If you attempt that type of unsupported work-around, you'll ultimately raise a PLS-00497 error.

## Dynamic Statements with Variable Inputs and Outputs

This section shows you how to implement placeholders that are inputs and how to work with a variable number of columns returned by a SELECT list. It demonstrates dbms_sql Method 4, which allows you to use a variable number of IN mode bind variables in SQL statements and return a variable number of columns from a SELECT statement.

To illustrate this for you, I've picked a feature from MySQL that doesn't exist in Oracle without a user-defined vertical_query function. This function takes a table or view name and a WHERE clause as formal parameters. It returns a vertical collection of column names and values for each row, and extends an example from Oracle's Ask Tom column (by Tom Kyte) in November 2000.

Before defining the function, you need to create a query_result collection of strings. Since the base type is a scalar data type, the following is an Attribute Data Type (ADT).

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_605_1.png)

```
SQL> CREATE OR REPLACE
2  TYPE query_result AS TABLE of VARCHAR2(77);
3  /
```

The vertical_query function is complex and unfortunately long, but it's a rock-solid example of the dbms_sql package's Method 4:

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_605_2.png)

```
SQL> CREATE OR REPLACE FUNCTION vertical_query
2  ( table_name VARCHAR2, where_clause VARCHAR2 ) RETURN query_result IS

3
4  /* Open a cursor for a query against all columns in a table. */
5  base_stmt INTEGER := dbms_sql.open_cursor;

6  /* Open a cursor for a dynamically constructed query, which excludes
7  any non-displayable columns with text. */
8  stmt    INTEGER := dbms_sql.open_cursor;

9 /* Declare local variables, assumes MAX_STRING_LENGTH is STANDARD. */
12   colValue   VARCHAR2(4000);   -- Maximum string length for column values.
13   STATUS     INTEGER;            -- Acknowledgment of DBMS_SQL.EXECUTE
14   tableDesc  dbms_sql.desc_tab2; -- Hold metadata for the queries.
15   colCount   NUMBER;             -- Variable for the column count.
16   rowIndex   NUMBER := 0;        -- Row number retrieved from the cursor
17   collength  NUMBER := 0;        -- Length of the longest column name
18
19   /* Declare local variable for the dynamically constructed query. */
20   dynamic_stmt VARCHAR2(4000) := 'SELECT ';
21
22   /* Declare an index for the return collection. */
23   rsIndex NUMBER := 0;
24
25   /* Declare a collection variable and instantiate the collection. */
26   result_set QUERY_RESULT := query_result();
27
28   /* Declare an exception for a bad table name, raised by a call to
29   the dbms_assert.qualified_sql_name function. */
30   table_name_error EXCEPTION;
31   PRAGMA EXCEPTION_INIT(table_name_error, -942);
32
33   /* Declare exception handlers for bad WHERE clause statements.
34   ----------------------------------------------------------
35   Declare an exception for a missing WHERE keyword. */
36   missing_keyword EXCEPTION;
37   PRAGMA EXCEPTION_INIT(missing_keyword, -933);
38
39   /* Declare an exception for a bad relational operator. */
40   invalid_relational_operator EXCEPTION;
41   PRAGMA EXCEPTION_INIT(invalid_relational_operator, -920);
42
43   /* Declare an exception for a bad column name. */
44   invalid_identifier EXCEPTION;
45   PRAGMA EXCEPTION_INIT(invalid_identifier, -904);
46
47   /* Declare an exception for a missing backquoted apostrophe. */
48   misquoted_string EXCEPTION;
49   PRAGMA EXCEPTION_INIT(misquoted_string, -1756);
50
51   /* ---------------------------------------------------------- */
52
53   /* Declare a function that replaces non-displayable values. */
54   FUNCTION check_column( p_name VARCHAR2
55   , p_type NUMBER ) RETURN VARCHAR2 IS
56
57   /* Return column name or literal value. */
58   retVal VARCHAR2(30);
59
60   BEGIN
61
62   /* Find strings, numbers, et cetera and replace non-display values. */
```
