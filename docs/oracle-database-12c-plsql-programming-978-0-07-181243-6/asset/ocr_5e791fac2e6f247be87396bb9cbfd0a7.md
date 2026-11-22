you can't use the ALTER statement to change the configuration because there's no way to reset the table's substitutability after you create an object table.

You extend the definition to include a primary key constraint by adding the reference to one of the columns in the object type, like

```
```
CREATE TABLE base OF base_t
( obj_id CONSTRAINT base_pk PRIMARY KEY );
```
```

The preceding table definition lets you later use the obj_ref column as a unique reference to the object view. This works because using the obj_id attribute as a primary key column doesn't conflict with the use of the obj_ref as a unique object reference.

The obj_id column becomes a primary key and object identifier when you change the base object table by adding the OBJECT IDENTIFIER IS PRIMARY KEY clause to the syntax:

```
```
SQL> CREATE TABLE base OF base_t
2 ( obj_id CONSTRAINT base_pk PRIMARY KEY )
3 OBJECT IDENTIFIER IS PRIMARY KEY;
```
```

You can seed the object table with data by using the INSERT statement style shown next. Inside the VALUES clause you embed a call to the base_t object type constructor. As mentioned earlier, object type constructors share the object type's name and have a function signature that mirrors the object type's list of columns.

```
```
INSERT INTO base VALUES (base_t(1, 'Dwain',NULL));
INSERT INTO base VALUES (base_t(2, 'Borfur',NULL));
INSERT INTO base VALUES (base_t(3, 'Gloin',NULL));
```
```

You may note that the NULL value is inserted into the object type's obj_ref field (or more formally, attribute). While you can use named notation, you can't exclude any field value from a constructor's function call.

Following is an example of named notation that inverts the obj_name and obj_ref columns to construct an instance of the base_t object type:

```
```
SQL> INSERT INTO base
2 VALUES (base_t(obj_id => 8, obj_ref => NULL, obj_name => 'Thorin')) ;
```
```

A query against the object table would show you that there aren't any object references. You can populate null object references with the following UPDATE statement, or exclude the WHERE clause to populate and repopulate all object references:

```
```
SQL> UPDATE base b
2 SET obj_ref = REF(b)
3 WHERE obj_ref IS NULL;
```
```

The preceding UPDATE statement is one of the rare cases where you must use a table alias. If you attempted to exclude the table alias and refer to the physical table in the REF function, you would raise this exception:

```
```
SET obj_ref = REF(base)
*
ERROR at line 2:
ORA-00904: "BASE": invalid identifier
```
```