```
217 WHEN missing_keyword THEN
218 dbms_output.put_line(SQLERRM);
219 WHEN misquoted_string THEN
220 dbms_output.put_line(SQLERRM);
221 WHEN OTHERS THEN
222 dbms_output.put_line(SQLERRM);
223 END;
224 /
```

You can run the function with the following syntax (column_value is the standard name returned from a scalar schema-level collection):

```
SQL> SELECT column_value
2 FROM TABLE(vertical_query('ITEM','WHERE item_title LIKE 'Star%'));

```

It produces output like the following:

```
***************** 1. ROW *****************
ITEM_ID : 1002
ITEM_BARCODE : 24543-02392
ITEM_TYPE : 1011
ITEM_TITLE : Star Wars I
ITEM_SUBTITLE : Phantom Menace
ITEM_RATING : PG
...
***************** 2. ROW *****************
ITEM_ID : 1003
ITEM_BARCODE : 24543-5615
ITEM_TYPE : 1010
ITEM_TITLE : Star Wars II
ITEM_SUBTITLE : Attack Of the Clones
ITEM_RATING : PG
...
*****************
```

This section has shown you how to implement dbms_sql's Method 4 with an unknown number of inputs and outputs until runtime.

# DBMS_SQL Package Definition

The dbms_sql package has been in the product since Oracle 7. Changes and fixes have made it a very stable and robust component in the database. It is popular notwithstanding the release of NDS in Oracle 9i. In Oracle Database 12c, the only thing you can't do in NDS is work with statements that have an unknown set of columns at runtime. The dbms_sql package lets you manage these statements.

This section covers the constants, variables, functions, and procedures found in the dbms_sql package. You can go to the appropriate subsection to check component definitions.

# DBMS_SQL Constants

The dbms_sql package has three constants, all of which are designed to support the dbms_sql.parse procedure. Table 13-3 defines the constants. As noted, you should use only the NATIVE constant from Oracle 8i Database forward.