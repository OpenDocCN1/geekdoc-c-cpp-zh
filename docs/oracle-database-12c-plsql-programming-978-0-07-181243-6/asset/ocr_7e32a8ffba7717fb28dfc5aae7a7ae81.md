Another potential error occurs when the preceding UPDATE statement runs against a table created with the OBJECT IDENTIFIER IS PRIMARY KEY clause. The error occurs because the object identifier and reference compete to become the object view's unique identifier.

```
UPDATE base b
*
ERROR at line 1:
ORA-22979: cannot INSERT object view REF or user-defined REF
```

The competition between the object identifier and the reference leaves us with only one choice when we want to use the obj_id field as a primary key and the obj_ref as the object's unique identifier: avoid using the OBJECT IDENTIFIER IS PRIMARY KEY clause.

You also can create a table that uses both ordinary column data types and the same base_t object type as a column's data type. The following creates a child table that includes an object type column:

```
SQL> CREATE TABLE child
2 ( child_id NUMBER CONSTRAINT child_pk PRIMARY KEY
3 , base_ref REF base_t SCOPE IS base
4 , child_obj base_t);
```

After creating the child table, it's helpful to see the definition by describing it:

```
SQL> desc child;
Name Null? Type
----------------------------------------- -------- ----------------------------
CHILD_ID NOT NULL NUMBER
BASE_REF REF OF BASE_T
CHILD_OBJ BASE_T
```

The description of the child table shows that the base_ref column is a reference to a base_t object type. Although you can't see who owns the original reference by using the dbms_metadata package's get_ddl function, you can access the table description by setting two SQL*Plus environment variables -LONG and PAGESIZE. The LONG environment variable sets the display size of the CLOB data type returned by the get_ddl function call, and the PAGESIZE variable avoids inadvertent page breaks.

Here are the SQL*Plus commands and the query to see the table definition and identify the defining scope of the reference:

```
SQL> SET LONG 100000
SQL> SET PAGESIZE 999
SQL> SELECT dbms_metadata.get_ddl('TABLE', 'CHILD') AS TABLE_DEF
2 FROM dual;
```

It returns a table definition, which I've shortened here by removing the storage information:

```
TABLE_DEF
-----------------------------------------------
CREATE TABLE "STUDENT"."CHILD"
("CHILD_ID" NUMBER,
"BASE_REF" REF "STUDENT"."BASE_T",
```