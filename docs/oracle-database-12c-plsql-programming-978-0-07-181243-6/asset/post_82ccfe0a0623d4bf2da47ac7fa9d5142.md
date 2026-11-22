
The new ACCESSIBLE BY clause is also available to procedures, and you can define procedures with access rights to the same schema or to the calling schema with the AUTHID value. The AUTHID value works the same way for procedures as it does for functions.

```
SQL> CREATE OR REPLACE PROCEDURE format_string
   2   ( string_in IN OUT VARCHAR2 ) IS
   3  BEGIN
   4   string_in := '['||string_in||']';
   5  END;
   6  /
```

You can also use the CALL statement to call and pass variables into and out of a procedure. Like the earlier function example, this example uses the CALL statement and bind variable:

```
SQL> VARIABLE session_var VARCHAR2(30)
SQL> CALL join_strings('Hello, ','World') INTO :session_var;
SQL> CALL format_string(:session_var);
```

You should note that the CALL statement does not use an INTO clause when passing a variable into and out of a stored procedure. This differs from how it works with stored functions. You also can use the EXECUTE statement with stored procedures. The following works exactly like the CALL statement:

```
SQL> EXECUTE format_string(:session_var);
```

When you select the bind variable from the pseudo table DUAL:

```
SQL> SELECT :session_var FROM dual;
```

you'll see:

```
[Hello World.]
```

Procedures offer you the ability to use pass-by-value or pass-by-reference formal parameters. As you'll see in Chapter 8, stored procedures let you exchange values with external applications.

## Packages

Package development starts with planning which shared data types and cursors should be bundled with which functions and procedures. Shared data types let you exchange information using the specifications of scalar, record structure, and collection data types that a package can require. Shared cursors, on the other hand, present the possibility that a query might be reused many times and would be more effectively designed and deployed in one location—in the package specification.

When you deploy packages with shared cursors, you must guarantee their integrity by using the following compiler directive:

```
PRAGMA SERIALLY_REUSABLE;
```

If you fail to remember this fact, a shared cursor might be read by one program starting at the beginning and read by another program somewhere between the first and last rows. That means shared cursors run the risk of being read inconsistently, which is the worst type of error you can introduce to PL/SQL. The simple rule is this: when you deploy shared cursors, the package must be serially reusable (always fresh to anyone that calls it).

Packages that contain shared cursors must be defined as serially reusable code artifacts in the database.

Variables and cursors are declared exactly as they are in other PL/SQL blocks. Functions and procedures are like schema-level objects with one exception: you no longer can use Data Definition Language (DDL) commands to work with them individually. All DDL commands apply to the package specification or body. Likewise, all function and procedure definitions in the package specification must be implemented in the package body the same way—that means names, parameter lists (including default values) for procedures and names, and return types for functions.

Here's the prototype for a package specification:

```
CREATE [OR REPLACE] [EDITIONABLE | NONEDITIONABLE]
[schema.] package_name
ACCESSIBLE BY
({ [FUNCTION | PROCEDURE | PACKAGE | TYPE]} [schema.]unit_name
[, { [FUNCTION | PROCEDURE | PACKAGE | TYPE]} [schema.]unit_name]
[, ... ]]) (IS | AS)
TYPE type_name IS
[RECORD (column_list | VARRAY(n) | TABLE [INDEX BY data_type])]
[variable_name data_type [DEFAULT | := value][, ...]]
[CURSOR cursor_name
(parameter data_type [, parameter data_type [, ...]]) IS
SELECT statement; [, ...]]
[TYPE reference_cursor IS REF CURSOR
[RETURN {table%row | cursor_row | record_structure}] [, ...]]
[function_specification [, ...]]
[PRAGMA SERIALLY_REUSABLE;]
[FUNCTION public_prototype; [, ...]]
[PROCEDURE public_prototype; [, ...]]
END [package_name];
/
```

The new ACCESSIBLE BY clause lets you designate which functions, procedures, packages, and object types can call the package. This effectively lets you white list callers of any package structures, types, functions, and procedures.

You can implement a package specification with only data types, variables, cursors, and exceptions, or you can also add functions and procedures. You don't need to define a package body when a package specification has no functions or procedures because there's nothing to implement in the package body. Packages without implementations are called bodiless packages. You must provide an implementation of any function or procedure definition from a package specification in the package body.

The data types supported in packages are scalar and PL/SQL composite data types; that means you can't define an object type. You would raise the following compile-time error if you were to attempt to put an object type in a package specification or body:

```
PLS-00540: object not supported in this context.
```

> TIP You cannot implement a user-defined object type in a package.

The sample overloading package shows you how to define a serially reusable package. It's done by including a SERIALLY_REUSABLE compiler directive in both the package specification and the body. A serially reusable package guarantees all callers of a package function a fresh copy of any shared cursors. The downside of a serially reusable function is that it isn't callable from SELECT statements.

The overloading package also shows you how to define an overloaded function. It creates a package-level salutation function that takes two or three parameters. Notice that in the package specification, only the function definitions exist, as shown:

```
SQL> CREATE OR REPLACE PACKAGE overloading IS
2
3   -- Force fresh copy of shared cursor.
4   PRAGMA SERIALLY_REUSABLE;
5
6   -- Define a default salutation.
7   FUNCTION salutation
8     ( pv_long_phrase  VARCHAR2 DEFAULT 'Hello'
9     , pv_name         VARCHAR2 ) RETURN VARCHAR2;
10
11  -- Define an overloaded salutation.
12  FUNCTION salutation
13    ( pv_long_phrase  VARCHAR2 DEFAULT 'Hello'
14    , pv_name         VARCHAR2
15    , pv_language     VARCHAR2 ) RETURN VARCHAR2;
16  END;
17 /
```

Line 4 contains the precompiler instruction that makes this package serially reusable. Lines 8 and 13 contain a parameter with a default value; that same default value must occur for the parameters in the package body. The only difference that can exist between the definition in the package specification and the definition in the package body is that the DEFAULT keyword may be interchanged with a colon and equal sign set ( := ).

After creating the package specification with functions or procedures, you need to create a package body. The following example creates a package body that has a shared cursor and two overloaded functions. The functions both use the shared cursor, and these functions are the only ones that can use the shared cursor. That's because the cursor is declared in the package body rather than in the specification.

The example depends on this table:

```
SQL> CREATE TABLE salutation_translation
 2  ( short_salutation VARCHAR2(4)
 3  , long_salutation VARCHAR2(12)
 4  , phrase_language VARCHAR2(12));

```

You would seed it with the following values:

```
SQL> INSERT INTO salutation_translation VALUES ('Hi','HELLO','ENGLISH');
SQL> INSERT INTO salutation_translation VALUES ('Bye','GOODBYE','ENGLISH');
SQL> INSERT INTO salutation_translation VALUES ('Ciao','SALUTE','ITALIAN');
SQL> INSERT INTO salutation_translation VALUES ('Ciao','ADDIO','ITALIAN');

```

A package body prototype differs from the package body because you can implement local functions and procedures in it. The local functions and procedures can be called only from the published functions or procedures that were defined in the package specification. Here's a package body prototype:

```
CREATE [OR REPLACE] package_name BODY [IS | AS]
[TYPE type_name IS
{RECORD {column_list} | VARRAY(n) | TABLE [INDEX BY data_type]}]
[variable_name data_type [DEFAULT | :=] value; [...]]
[CURSOR cursor_name
(parameter data_type [, parameter data_type [, ...]]) IS
SELECT statement; [...]]
[TYPES {ref_cursor IS REF CURSOR
| RETURN {catalog_row | cursor_row | record_structure} [...]]
[PRAGMA SERIALLY_REUSABLE;]
[FUNCTION local_implementation;] [...]]
[PROCEDURE local_implementation;] [...]]
[FUNCTION published_body;] [...]]
[PROCEDURE published_body;] [...]]
END {package_name};
/

```

Here's the implementation of the package body:

```
SQL> CREATE OR REPLACE PACKAGE BODY overloading IS
 2
 3  -- Force fresh copy of shared cursor.
 4  PRAGMA SERIALLY_REUSABLE;
 5  -- Shared cursor.
 6  CURSOR c
 7  (cv_long_phrase VARCHAR2
 8  , cv_language VARCHAR2) IS
 9  SELECT
 10 short_salutation
 11 , FROM
 12 WHERE long_salutation = UPPER(cv_long_phrase)
 13 AND phrase_language = UPPER(cv_language);
 14

```
