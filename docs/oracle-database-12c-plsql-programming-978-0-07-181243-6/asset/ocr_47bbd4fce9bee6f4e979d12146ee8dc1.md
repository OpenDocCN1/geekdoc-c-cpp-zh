**Business Use Case**
UDTs enable you to create data structures and collections with a default constructor like table definitions create a default signature for INSERT statements—a positional signature by data type. You can also define methods for these object types as you would in any object-oriented programming language. UDT data types can be passed as object instances with data between SQL and PL/SQL stored programs, with one restriction. A UDT can’t be read in a SQL SELECT-list unless you use the COLLECT built-in to put it in a varray or table collection before you use the TABLE built-in to read it into a query’s result set, and since Oracle supports object type evolution, they can become general-purpose column data types.

The first step in using object types is to create the structure in SQL or PL/SQL. Since our object table function requires an object type, that's what we'll develop in this section. Our item_structure example holds a surrogate key id column, a descriptive lookup text field, and a user_name column that will hold the schema name responsible for querying an object table function view. You can find PL/SQL implementation of the object table function view in the earlier section “Object Table Function View.”

```
SQL> CREATE OR REPLACE
2  TYPE item_structure IS OBJECT
3    ( id            NUMBER
4      , lookup      VARCHAR2(30)
5      , user_name   VARCHAR2(30));
6  /
```

You may notice that the preceding statement creates an object type by breaking up the syntax to illustrate the SQL and PL/SQL elements. The CREATE OR REPLACE on line 1 and the / (forward slash) are SQL elements, and the definitions on lines 2 through 4 are PL/SQL elements. More or less, the only difference between a PL/SQL record and a SQL object is the choice of OBJECT as a keyword after IS on line 2. A PL/SQL record structure uses IS RECORD. The design calls for inserting the current USER value into the user_name column.

As shown in the preceding “Object Types” section, you can describe the object type like you would a table from the SQL*Plus command line. For example, the following describes the item_structure object:

```
SQL> DESCRIBE item_structure
Name                                      Null?    Type
----------------------------------------- -------- ----------------------------
ID                                        NUMBER
LOOKUP                                    VARCHAR2(30)
USER_NAME                                 VARCHAR2(30)
```

Chapter 11 covers object types and bodies with methods, but here we’ll leave it as simply a structure to hold data. After creating the object type, you can create a collection of the object type with the following syntax:

```
SQL> CREATE OR REPLACE
2  TYPE item_lookup IS TABLE OF item_structure;
3  /
```