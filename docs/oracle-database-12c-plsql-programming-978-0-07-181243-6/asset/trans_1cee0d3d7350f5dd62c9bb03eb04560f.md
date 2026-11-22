

```
4 BEGIN
5   /* Select all columns into a local variable. */
6   SELECT * INTO dwarf FROM dwarves FETCH FIRST 1 ROWS ONLY;
7
8   /* Print the invisible column. */
9   dbms_output.put_line(
10     '['||dwarf.name||']'||'['||dwarf.allegiance||']');
11   END;
12  /
```

fails with this (shortened) error message:

```
'['||dwarf.name||']'||'['||dwarf.allegiance||']');
*
ERROR at line 10:
ORA-06550: line 10, column 34:
PLS-00302: component 'ALLEGIANCE' must be declared
```

The new top-n query syntax on line 6 guarantees that the SELECT-INTO only returns a single row. Refactoring the program by adding an explicit cursor and a SELECT list that enumerates all columns makes the program successful:

```
SQL> DECLARE
2   /* Create a cursor to unhide an invisible column. */
3   CURSOR dwarf_cursor IS
4     SELECT dwarves_id
5       , name
6     ,
7     allegiance
8     FROM dwarves;
9
10   /* Anchor to a table with an invisible column. */
11   dwarf dwarf_cursor%ROWTYPE;
12
13   BEGIN
14     /* Select all columns into a local variable. */
15     SELECT dwarves_id, name, allegiance INTO dwarf
16       FROM dwarves FETCH FIRST 1 ROWS ONLY;
17
18     /* Print the invisible column. */
19     dbms_output.put_line(
20       '['||dwarf.name||']'||'['||dwarf.allegiance||']');
21   END;
22  /
```

Basically, anchoring record structures to tables in Oracle Database 12c is great if you only want to work with the visible columns, but it's bad if you want to work with all columns. Also, the asterisk now maps to the list of visible columns only, not to the list of all columns (visible and invisible).

Although anchoring variables and data types to other structures in the Oracle Database 12c database has benefits, it also has costs. Programs that anchor variables and types to other structures make context switches. These context switches read the referenced data types and apply them to the anchored variables and data types. Context switches present a hidden resource cost to any program that uses anchoring.

## Composite Data Types

Composite data types differ from scalar data types because they hold copies of more than one thing. Composite data types can hold a structure of data, which is more or less like a row of data. Alternatively, composite data types can hold collections of data. Beginning with Oracle Database 9i Release 2, the following types of composite data types are available:

- SQL UDT This can hold a data structure. Two implementations are possible: an object type only implementation, which supports a SQL-level record structure, and both an object type and body implementation, which supports a class instance.

- PL/SQL record type This can hold a structure of data, like its SQL UDT cousin. You can implement it by anchoring the data type of elements to columns in tables and views, or you can explicitly define it. You should consider explicit declarations, because nesting these types doesn’t work well. An explicitly declared record type is much easier for developers to understand than types that anchor to tables with nested data types.

- SQL collection This can hold a list of any scalar SQL data type. SQL collections of scalar variables are Attribute Data Types (ADTs) and have different behaviors than collections of UDTs. You have two possibilities with SQL collections: A varray behaves virtually like a standard array in any procedure or object-oriented programming language. It has a fixed number of elements in the list when you define it as a UDT. The other possibility, a nested table, behaves like a list in standard programming languages. It doesn’t have a fixed number of elements at definition and can scale to meet your runtime needs within your PGA memory constraints.

- PL/SQL collection This can hold a list of any scalar SQL data type or record type, and it can also hold a list of any PL/SQL record type. Unlike with the other collections, you’re not limited to a numeric index value. You can also use a string as the index value. This is applied named to that duality of character as an associative array. Many experienced programmers still call this a PL/SQL table, as established in the Oracle 8 Database documentation.

The next four subsections describe the various composite data types of Oracle databases from Oracle 9i Database forward. As a historical note, associative arrays became available in Oracle 7, and included collections of record structures in the terminal Oracle 7.3 release. Generic tables and varray data types were introduced in Oracle 8 Database.

## SQL UDT

A SQL UDT is an object type. Like packages, object types have a specification and a body. The specification is the type and includes a list of attributes (or fields) and methods. Methods can be static or instance functions or procedures, or they can be specialized constructor functions. Constructor functions let you instantiate an object following the instructions in the constructor function logic. Chapter 11 and Appendix B contain much more detail about object types.

Object types publish the blueprint of the object to the schema and guarantee what the object body will implement. You can define an object type to be final, but more often than not you will define them as not final so that others can extend their behaviors by subclassing them. Most objects are instantiable, because there isn’t much call for objects by only static methods—you can accomplish that with a package.

The following is a sample hobbit object type; it includes a default (no parameter) constructor, an override constructor, and instance methods.

```
SQL> CREATE OR REPLACE TYPE hobbit IS OBJECT
 2   ( name VARCHAR2(20)
 3   , CONSTRUCTOR FUNCTION hobbit RETURN SELF AS RESULT
 4   , CONSTRUCTOR FUNCTION hobbit
 5   ( name VARCHAR2 ) RETURN SELF AS RESULT
 6   , MEMBER FUNCTION get_name RETURN VARCHAR2
 7   , MEMBER FUNCTION set_name (name VARCHAR2)
 8   , MEMBER FUNCTION to_string RETURN VARCHAR2 )
 9   INSTANTIABLE NOT FINAL;
10 /
```

Line 2 publishes the one name attribute of the hobbit object type. Line 3 publishes the default (no parameter) constructor. Lines 4 and 5 publish the override constructor that takes a single parameter, and lines 6 and 7 publish instance methods.

It’s possible to use object types as parameters and return types in PL/SQL programs, and as column data types or as object tables in the database. Appendix B contains details on the nature of object columns and tables, and how Oracle supports type evolution to allow you to change objects with dependencies.

Object types become more useful after you implement them. The implementation of the object occurs when you define the object body. It’s important to ensure that any formal parameters in constructor functions match the name and data type of attributes in the object type (failure to adhere to this rule raises a PLS-00307 error at compile time).

The following implements the object type:

```
SQL> CREATE OR REPLACE TYPE BODY hobbit IS
 2  /* Default (no parameter) constructor. */
 3  CONSTRUCTOR FUNCTION hobbit RETURN SELF AS RESULT IS
 4   lv_hobbit HOBBIT := hobbit('Sam Gamgee');
 5  BEGIN
 6   self := lv_hobbit;
 7   RETURN;
 8  END hobbit;
 9  /* Override signature. */
10 CONSTRUCTOR FUNCTION hobbit
11   (name VARCHAR2) RETURN SELF AS RESULT IS
12 BEGIN
13   self.name := name;
14   RETURN;
15 END hobbit;
16 /* Getter for the single attribute of the object type. */
17 MEMBER FUNCTION get_name RETURN VARCHAR2 IS
18 BEGIN
RETURN self.name;
END get_name;
/* Setter for a new copy of the object type. */
MEMBER FUNCTION set_name (name VARCHAR2)
RETURN hobbit IS
lv_hobbit HOBBIT;
BEGIN
lv_hobbit := hobbit(name);
RETURN lv_hobbit;
END set_name;
/* Prints a salutation of the object type's attribute. */
MEMBER FUNCTION to_string RETURN VARCHAR2 IS
BEGIN
RETURN 'Hello ' || self.name || '!'; 
END to_string;
END;
/
```

Lines 3 through 8 define the default (or no parameter) constructor for the hobbit object. Note on line 4 how a local instance of the hobbit object is created and assigned to a local variable. Line 6 then assigns the local instance of the hobbit object (the lv_hobbit variable) to self, which is the Oracle equivalent of this in Java and means the object instance. That's why the return statement of constructor functions differs from the return statement of other functions. Constructor functions return instances of the object, not a local variable or literal value.

You may have noticed that the default constructor calls the override constructor with a default “Sam Gamgee” string when creating the local hobbit object instance. The override constructor allows the user to provide the name for the object instance, like the set_name function (a setter method, which sets attributes of the object instance) that returns a new instance of the hobbit object. The hobbit object type also has a get_name function (or a getter method, which gets the value of attributes of the object instance). Lastly, the hobbit class provides a to_string method that prints the value of the object instance with a salutation.

You can now call the object like so with the default constructor and print a salutation to the object instance’s hobbit:

```
SQL> COLUMN salutation FORMAT A20
SQL> SELECT hobbit().to_string() AS "Salutation"
  2 FROM dual;
```

The SELECT list contains a call to the overriding constructor function of the hobbit object type, and it passes the object instance to the to_string instance method, which prints the default salutation. This is called chaining component calls and is made possible by the component selector (or period) that lets you call any method of the object instance.

It prints

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_104_0.png)

