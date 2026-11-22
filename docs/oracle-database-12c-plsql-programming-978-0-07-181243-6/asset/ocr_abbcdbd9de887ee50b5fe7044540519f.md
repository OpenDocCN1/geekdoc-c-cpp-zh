# Pseudotypes or Attributes

The %ROWTYPE and %TYPE act as pseudotypes because they inherit the base catalog type for a table or column, respectively. More importantly, they implicitly anchor PL/SQL variable data types to the database catalog, shared package cursors, or local cursors. They are also known as attributes because they're preceded by the attribute indicator (the % symbol). The important point to remember is that these attributes inherit a data type and anchor a variable's data type to the database catalog.

Beyond the dynamic or static condition of package types, a shared cursor is a package cursor. Shared cursors are dynamic insofar as they return different data sets over time. Other package data types don't inherit anything beyond the default values that may be assigned during their declaration.

You can use any PL/SQL record type or collection type that you declare in a package specification as a formal parameter or function return data type of a named PL/SQL block. You can't use these PL/SQL data types in SQL statements. PL/SQL blocks that reference package-level record and collection types are dependent on the package. If the package specification becomes invalid, so do the external program units that depend on the package declarations.

Chapter 8 contains an example using this technique in the “PIPELINED Clause” section. There it declares a pipelined package specification that contains a record type and a collection type. The collection type is dependent on the record structure. The stand-alone pipelined function returns an aggregate table to the SQL environment. The stand-alone function uses the package-level collection type, which implicitly relies on the package-level record structure. This example demonstrates how you can use record and collection types found in package specifications in other PL/SQL blocks.

Declaring shared cursors in the package specification anchors a cursor to the tables or views referenced by its SELECT statement. This makes the package specification dependent on any referenced tables or views. A change to the tables or views can invalidate the package specification and all package bodies that list the invalid specification as a dependent.

Shared cursors can be queried simultaneously by different program units. The first program that opens the cursor gains control of the cursor until it is released by a CLOSE cursor command. Prior to Oracle Database 11g, these shared cursors were not read consistent and required that you declare the package serially reusable to ensure they're performed as read-consistent cursors.

Any attempt to fetch from an open shared cursor by another process is denied immediately. An ORA-06511 “cursor already open” exception should be thrown, but the error message can be suppressed when the calling program runs as an autonomous transaction. Autonomous transactions suppress the other error and raise an ORA-06519 exception. Unfortunately, PL/SQL doesn't have a WAIT n (seconds) command syntax that would allow you to wait on an open cursor. This is probably one reason some developers avoid shared cursors.

The following demonstrates a shared cursor package specification definition:

![](bbox=[0.07, 0.82, 0.11, 0.84])

```
SQL> CREATE OR REPLACE PACKAGE shared_types IS
  2   CURSOR item_cursor IS
  3   SELECT i.item_id
  4        , i.item_title
  5   FROM   item i;
  6   END shared_cursors;
  7  /
```