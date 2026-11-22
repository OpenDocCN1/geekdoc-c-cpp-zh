
## Pseudotypes or Attributes

The %ROWTYPE and %TYPE act as pseudotypes because they inherit the base catalog type for a table or column, respectively. More importantly, they implicitly anchor PL/SQL variable data types to the database catalog, shared package cursors, or local cursors. They are also known as attributes because they're preceded by the attribute indicator (the % symbol). The important point to remember is that these attributes inherit a data type and anchor a variable's data type to the database catalog.

Beyond the dynamic or static condition of package types, a shared cursor is a package cursor. Shared cursors are dynamic insofar as they return different data sets over time. Other package data types don't inherit anything beyond the default values that may be assigned during their declaration.

You can use any PL/SQL record type or collection type that you declare in a package specification as a formal parameter or function return data type of a named PL/SQL block. You can't use these PL/SQL data types in SQL statements. PL/SQL blocks that reference package-level record and collection types are dependent on the package. If the package specification becomes invalid, so do the external program units that depend on the package declarations.

Chapter 8 contains an example using this technique in the “PIPELINED Clause” section. There it declares a pipelined package specification that contains a record type and a collection type. The collection type is dependent on the record structure. The stand-alone pipelined function returns an aggregate table to the SQL environment. The stand-alone function uses the package-level collection type, which implicitly relies on the package-level record structure. This example demonstrates how you can use record and collection types found in package specifications in other PL/SQL blocks.

Declaring shared cursors in the package specification anchors a cursor to the tables or views referenced by its SELECT statement. This makes the package specification dependent on any referenced tables or views. A change to the tables or views can invalidate the package specification and all package bodies that list the invalid specification as a dependent.

Shared cursors can be queried simultaneously by different program units. The first program that opens the cursor gains control of the cursor until it is released by a CLOSE cursor command. Prior to Oracle Database 11g, these shared cursors were not read consistent and required that you declare the package serially reusable to ensure they're performed as read-consistent cursors.

Any attempt to fetch from an open shared cursor by another process is denied immediately. An ORA-06511 “cursor already open” exception should be thrown, but the error message can be suppressed when the calling program runs as an autonomous transaction. Autonomous transactions suppress the other error and raise an ORA-06519 exception. Unfortunately, PL/SQL doesn't have a WAIT n (seconds) command syntax that would allow you to wait on an open cursor. This is probably one reason some developers avoid shared cursors.

The following demonstrates a shared cursor package specification definition:

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_396_0.png)

```
SQL> CREATE OR REPLACE PACKAGE shared_types IS
  2   CURSOR item_cursor IS
  3   SELECT i.item_id
  4        , i.item_title
  5   FROM   item i;
  6   END shared_cursors;
  7  /
```

You can then access the shared cursor in an anonymous or named block, as follows:

```
SQL> BEGIN
 2   FOR i IN shared_types.item_cursor LOOP
 3     dbms_output.put_line('['||i.item_id||']['||i.item_title||']');
 4   END LOOP;
 5   END;
 6   /
```

NOTE You can also reference any package specification collection type by prepending the package name and component selector.

There's the temptation to use a reference cursor defined by a record structure. You may choose that development direction because you don't want to create a view. The following declares a strongly typed PL/SQL-only reference cursor:

```
SQL> CREATE OR REPLACE PACKAGE shared_types IS
 2   CURSOR item_cursor IS
 3     SELECT i.item_id
 4          , i.item_title
 5     FROM item i;
 6   TYPE item_type IS RECORD
 7     ( item_id        item.item_id%TYPE    -- Anchored to the data catalog.
 8     , item_title     item.item_title%TYPE ); -- Anchored to the data catalog.
 9   END shared_types;
10  /
```

You can now use the reference cursor but not with the package-level cursor. Reference cursors only support explicit cursors. You can test the shared package-level record structure and cursor by first creating a SQL session-level (or bind) variable, like

```
SQL> VARIABLE refcur REFCURSOR
```

Then, you can run the following anonymous block program:

```
SQL> DECLARE
 2   TYPE package_typed IS REF CURSOR RETURN shared_types.item_type;
 3   quick PACKAGE_TYPED;
 4   BEGIN
 5     OPEN quick FOR
 6     SELECT item_id, item_title FROM item;
 7     :refcur := quick;
 8   END;
 9   /
```

The package_typed variable uses the package specification data type to create a strong reference cursor that is dependent on a package-level data type as opposed to a schema-level table or view. The record structure is a catalog object declared in the context of the package.

The anonymous block returns the cursor results into the bind variable. You can query the bind variable reference cursor as follows:

```
SQL> SELECT :refcur FROM dual;
```

The query will return the results from the explicit query in the FOR clause. You should note that OPEN reference cursor FOR sql_statement; fails if you change the query so that it returns a different set of data types or columns.

> NOTE
> The substitution of a dynamic reference for a literal query raises a PLS-00455 exception, which is “cursor such-and-such cannot be used in a dynamic SQL OPEN statement.”

Shared record structures, collections, and reference cursors are the safest types to place in package specifications. They become accessible to anyone with the EXECUTE privilege on the package, but they aren’t part of the output when you describe a package. As mentioned in the beginning of the “Packaging Specification” section, you must query the source to find the available package specification types.

## Components: Functions and Procedures

The components in package specifications are functions or procedures. They have slightly different behaviors than their respective schema-level peers. Package specification functions and procedures are merely forward-referencing stubs. They define the namespace for a function or procedure and their respective signatures. Functions also define their return types.

The package specification information is recorded in the CDB_ALL_DBA_ and USER_ARGUMENTS catalog views. These catalog views are covered in the “Checking Dependencies” subsection later in this chapter.

You define a function stub as follows:

```
FUNCTION a_function
( a NUMBER := 1
, b NUMBER) RETURNS NUMBER;
```

You define a procedure stub like this:

```
PROCEDURE a_procedure
( a NUMBER := 1
, b NUMBER);
```

The sample declarations assign a default to the first formal parameter, which makes it optional. When there’s an optional parameter before mandatory parameters, you need to use named notation.

The package specification is also where you provide any PRAGMA instructions for package-level functions and procedures. Two PRAGMA instructions can apply to either the whole package or all functions in a package. The SERIALLY_REUSABLE pragma compiler instruction must be placed in both the package specification and the body. The RESTRICT_REFERENCES precompiler instruction applies to all functions when you use the keyword DEFAULT instead of a function name.

The following precompiler instruction restricts the behavior of all functions in the package and guarantees they can't write any database state:

```
SQL> CREATE OR REPLACE PACKAGE financial IS
  2  FUNCTION fv
  3    (current_number, periods NUMBER, interest NUMBER) RETURN NUMBER;
  4  FUNCTION pv
  5    (future_number, periods NUMBER, interest NUMBER) RETURN NUMBER;
  6  PRAGMA RESTRICT_REFERENCES (DEFAULT, WNDS);
  8  END financial;
  9  /
```

Chapter 8 contains the implementation of the fv and pv functions declared in the package specification. They don't write data states, and their implementations would succeed in a package body.

## Review Section

This section has described the following points about the package specification:

- Package specifications publish the public functions and procedures of the package, but package specifications don't publish the package's user-defined public variables and data types.
- Package variables and user-defined data types aren't visible without physically inspecting the package specification stored in the data catalog.
- You can use the CDB_ALL..._DBA... and USER_SOURCE administrative views to see the source of any package's specification, provided it isn't wrapped (see Appendix F).
- You can restrict package specifications by limiting the package to an edition or by white listing which named blocks can call the package's public functions and procedures.
- Packages are OOPL components. Packages let you overload functions and procedures, and they maintain public variable state during the scope of a session or until they age out of the database's SGA.
- You must use the SERIALLY_REUSABLE precompiler instruction to guarantee the state of public variables and data types. (As a word of advice, it's a bad practice in OOPLs to declare public variables.)

## Package Body

A package body contains both public and private parts. Public parts are defined in the package specification. Private parts are declared and implemented only in the package body.

You must implement all public functions and procedures in a package body. Public functions and procedures are those declared in the package specification as function and procedure prototypes. When you implement a package body, you must guarantee that public function and procedure signatures match exactly with their prototypes. That means that all the parameters in the parameter list must match the variable name, data type, and any default value found in their respective prototype.
