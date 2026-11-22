# # Implementing Object Type Collections

Declaring object type collections is fairly easy because you simply declare a varray or table of the object type. Collections are a specialized object type, as covered in Chapter 6.

Since collections don't inherit any of the behaviors from their base element data type, you must wrap a collection type inside another object type if you want to access those behaviors. The wrapping object type can let you manage a list or array of the base object type. Arrays limit the number of elements to a fixed size, while nested tables are open-ended lists. You should generally implement lists, not arrays, when you build collections of object types.

The next two sections show you how to declare and implement an object type collection. You should read them in sequence because you need to understand the declaration before the implementation.

# ## Declaring Object Type Collections

Object type collections require a base object type and a collection of the base object type. After you create those, you can build an object type collection. This section leverages the item_object type created in the section “Static Member Methods” earlier in the chapter.

You create the collection of the item_object type with the following syntax:

```
```sql
SQL> CREATE OR REPLACE TYPE
2  item_table IS TABLE OF item_object;
3  /
```
```

The wrapper to the collection should define at least one instance variable. The instance variable should have the item_table collection data type. You should provide a default CONSTRUCTOR function that creates a collection by querying the database, and provide a CONSTRUCTOR function that takes a collection of the base object type.

The declaration of an object type collection of the item_table is

```
```sql
SQL> CREATE OR REPLACE TYPE items_object IS OBJECT
2  ( items_table ITEM_TABLE
3  , CONSTRUCTOR FUNCTION items_object
4  RETURN SELF AS RESULT
5  , CONSTRUCTOR FUNCTION items_object
6  (items_table ITEM_TABLE) RETURN SELF AS RESULT
7  , MEMBER FUNCTION get_size RETURN NUMBER
8  , STATIC FUNCTION get_items_table RETURN ITEM_TABLE)
9  INSTANTIABLE NOT FINAL;
10 /
```
```

The item_table attribute on line 2 is a nested table of the base item_object type variable. Oracle lets you declare user-defined types with attributes that are any type of scalar or composite data type. You also have a static get_items_table function on line 8 that lets you generate and return a collection of the base item_object object type.

# ## Implementing Object Type Collections

This section shows you how to implement the object type collection that you have declared. It also implements another concrete factory pattern by constructing a collection through a static function call.