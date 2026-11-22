
you can't use the ALTER statement to change the configuration because there's no way to reset the table's substitutability after you create an object table.

You extend the definition to include a primary key constraint by adding the reference to one of the columns in the object type, like

```
CREATE TABLE base OF base_t
( obj_id CONSTRAINT base_pk PRIMARY KEY );
```

The preceding table definition lets you later use the obj_ref column as a unique reference to the object view. This works because using the obj_id attribute as a primary key column doesn't conflict with the use of the obj_ref as a unique object reference.

The obj_id column becomes a primary key and object identifier when you change the base object table by adding the OBJECT IDENTIFIER IS PRIMARY KEY clause to the syntax:

```
SQL> CREATE TABLE base OF base_t
2 ( obj_id CONSTRAINT base_pk PRIMARY KEY )
3 OBJECT IDENTIFIER IS PRIMARY KEY;
```

You can seed the object table with data by using the INSERT statement style shown next. Inside the VALUES clause you embed a call to the base_t object type constructor. As mentioned earlier, object type constructors share the object type's name and have a function signature that mirrors the object type's list of columns.

```
INSERT INTO base VALUES (base_t(1, 'Dwain',NULL));
INSERT INTO base VALUES (base_t(2, 'Borfur',NULL));
INSERT INTO base VALUES (base_t(3, 'Gloin',NULL));
```

You may note that the NULL value is inserted into the object type's obj_ref field (or more formally, attribute). While you can use named notation, you can't exclude any field value from a constructor's function call.

Following is an example of named notation that inverts the obj_name and obj_ref columns to construct an instance of the base_t object type:

```
SQL> INSERT INTO base
2 VALUES (base_t(obj_id => 8, obj_ref => NULL, obj_name => 'Thorin')) ;
```

A query against the object table would show you that there aren't any object references. You can populate null object references with the following UPDATE statement, or exclude the WHERE clause to populate and repopulate all object references:

```
SQL> UPDATE base b
2 SET obj_ref = REF(b)
3 WHERE obj_ref IS NULL;
```

The preceding UPDATE statement is one of the rare cases where you must use a table alias. If you attempted to exclude the table alias and refer to the physical table in the REF function, you would raise this exception:

```
SET obj_ref = REF(base)
*
ERROR at line 2:
ORA-00904: "BASE": invalid identifier
```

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
```

| Name | Null? | Type |
|------|-------|------|
| CHILD_ID | NOT NULL | NUMBER |
| BASE_REF | | REF OF BASE_T |
| CHILD_OBJ | | BASE_T |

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
"CHILD_OBJ" "STUDENT"."BASE_T",
SCOPE FOR ("BASE_REF") IS "STUDENT"."BASE",
CONSTRAINT "CHILD_PK" PRIMARY KEY ("CHILD_ID")
...
```

As you can see, the description of the child table shows that the scope for its base_ref column is the base table. The child_obj column therefore holds a copy of references from the base table and enables it to act like a foreign key reference.

The child_id primary key is an ordinary scalar data type and unrelated to the embedded object. You insert a row into the child table with the following statement:

```
SQL> INSERT INTO child
2 SELECT 1, base_ref, base_t(1, 'Gimli', b.obj_ref)
3 FROM base b
4 WHERE b.obj_name = 'Gloin';
```

The SELECT statement gets the REF value for the row where you've stored the values for Gloin. Gimli's father in Tolkien's The Lord of the Rings. The reference inside the object lets us join the row with Gloin from the base table to the row with Gimli in the child table. In this scenario, we use the obj_ref column value in the base table as a primary key and use the copied reference in the base_ref column of the child table as a foreign key. The join is a little more complex because you must use a table alias and dot notation to reach the relative objects to match in the base table row, as shown in the following query:

```
SQL> COLUMN father FORMAT A10
SQL> COLUMN son FORMAT A10
SQL> SELECT
2 c.child_obj.obj_name AS "Son"
3 FROM base b INNER JOIN child c
4 ON b.obj_ref = c.child_obj.obj_ref;
```

Line 2 uses a table alias to refer to its child_obj instances because it's required. You should take note of the join between the base and child tables. The b.obj_ref refers to a column of the object table, and it maps directly to an attribute (or field) of the object type. The other obj_ref isn't quite so easy to reach. You must refer to the child table alias, then to the base_ref object column whose scope is the base table, and finally to the object type's obj_ref field. Oracle calls this type of dot notation chaining inner capture. You need to use inner capture mechanics because a reference to the object type column would lead to an unqualified name error.

Your query returns the following data:

| Father | Son |
|--------|-----|
| Gloin | Gimli |

If you need to use a table alias in a query like this, you raise an exception like

```
ON b.obj_ref = base_ref.obj_ref
*
ERROR at line 4:
ORA-00904: "BASE_REF"."OBJ_REF": invalid identifier
```

The errors are returned from the end of the SELECT statements. That means you get the first error due to a missing table alias on line 4. If you provide an alias on line 3 and use it on line 4, preceding the base_ref column, the next exception thrown will be on line 2 because you also need to put the table alias before the child_obj.obj_name column.

Object types also let you subclass or extend the behavior of a data type. Subclassing means that you add fields (attributes) to the object and you can override methods of the parent class. The discussion of subtypes requires an understanding of methods and thus it is presented in Chapter 11.

The last thing you need to understand about object types is how to gather them up from rows into a collection. To accomplish this, you need one more preparation step. You need to create a collection of the base table type, like

```
CREATE OR REPLACE TYPE base_c IS TABLE OF base_t;
/
```

After creating the collection type of your UDT type, you need the CAST, COLLECT, and VALUE functions to transform your object data types into a collection type. The VALUE function lets you return the flattened object type definition, which is the name of the object type and a list of call parameters to construct an instance of the object type. The COLLECT function (you can find more on this function in Appendix C) assembles the object types into a generic collection. Lastly, the CAST function lets you transform the runtime collection into an already defined collection data type, where the object type is a schema-level object type.

Together, they work like this:

```
SELECT CAST(COLLECT(VALUE(b)) AS base_c) FROM base b;
```

The query returns a collection that you can assign to a collection variable. The following anonymous PL/SQL block collects and assigns the collection to a local variable:

```
SQL> DECLARE
2    lv_collection BASE_C;
3  BEGIN
4    /* Collect the object table into a collection variable
5    and assign it to a collection variable. */
6    SELECT CAST(COLLECT(VALUE(b)) AS base_c)
7    INTO   lv_collection
8    FROM   base b;
9
10   /* Read through the collection of object types and print
11   the attribute values. */
12   FOR i IN 1..lv_collection.COUNT LOOP
13     dbms_output.put('ID: ['||TO_CHAR(lv_collection(i).obj_id)||'] ');
14     dbms_output.put_line('Name: ['||lv_collection(i).obj_name||']');
15   END LOOP;
16 END;
17 /
```

Lines 6 through 8 hold the statement that converts a list of object types into a collection before assigning the result to a local collection variable. The SELECT-INTO statement lets you assign the result from the query directly to a collection variable.
