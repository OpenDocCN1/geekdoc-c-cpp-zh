
## Schema-Level Programs

Stored functions, procedures, packages, and objects are schema-level programs. Only schema-level programs can be defined as programs with definer rights or invoker rights. The default model of operation is *definer rights*, which means the code runs with the permissions available to the owner of the schema. You can define a schema-level program as an invoker rights model by including the AUTHID as CURRENT_USER. An invoker rights model runs with the permissions of the schema that calls the component.

The definer rights model runs with the privileges of the owning schema and is best suited for a centralized computing model. The AUTHID as DEFINER sets a schema-level program as a definer rights model, but it is unnecessary because that's the default. The invoker rights model requires you to maintain multiple copies of tables or views in different schemas or databases.

Package specifications define packages. The package body only implements the declaration from the package specification. The package specification is the schema-level program. You can define a package as definer rights or invoker rights, but all components of the package inherit a single mode of operation.

You raise a PLS-00157 exception when try to set the mode of operation for functions and procedures when they're inside packages. Functions and procedures defined inside packages *are not* schema-level programs. They're actually nested components of packages. They inherit the operational mode of the package.

The sidebar “Backward Compatibility Issues for Functions” in Chapter 8 includes a table that covers the precompiler options that restrict function performance. The package specification introduces a DEFAULT mode, which means apply the limitations to all functions defined in the package. Again, these precompiler options that restrict function behaviors and the TRUST option are intended more for backward compatibility than for new development.

## Variables

Packages are non-serially reusable by default. This means that a second user isn't guaranteed the same package after a first user calls a package. The default works well when you don't declare shared variables or cursors in a package specification because the functions and procedures are reusable, at least, they're reusable when they don't depend on package variables. Moreover, you should always make packages serially reusable when they contain shared variables.

You define a package as serially reusable by placing the SERIALLY_REUSABLE PRAGMA in the package specification, as shown next. The PRAGMA changes the basic behavior of package variables. A serially reusable package creates a new (*fresh*) copy of the package when it is called by another program unit, whereas a default (*non-serially reusable*) package reuses variables.

```
PRAGMA SERIALLY_REUSABLE;
```

While you declare variables like any other anonymous or named block, they are not hidden inside the black box. Package-level variables are publicly accessible from other PL/SQL programs. This means package-level variables are public or shared variables. They are also subject to change by one or more programs. The duration of package-level variables varies in any session. The length of time can extend through the life of a connection or can be shortened when other packages displace it in the SGA. The older and less-used packages can age out of the SGA because of how the least-used algorithm works. The least-used algorithm acts more or less like a garbage collector for the database. It is very similar to the garbage collector in a JVM (Java Virtual Machine).

Enabling other program units to change package-level variables generally isn't a good practice. In fact, it couples the behavior of two or more programs on something that can change state unexpectedly. As a rule of thumb, you should avoid public variables. It's a better coding practice to implement package variables inside the package body, which makes them behave like protected attributes in OOPLs such as C++, C#, or Java.

You can access shared constants or variables from package specifications. Constants have fixed values whether you declare the package as serially reusable or non-serially reusable. Variables don't have a fixed value in either case. A serially reusable package guarantees the initial values of variables because a call to the package always gets a new copy of the package. A non-serially reusable package doesn't guarantee the initial value because it can't. A non-serially reusable package variable returns either the initial value or last value of a variable. The last value is returned when the package still resides in the SGA from a prior call in the same session.

The following example creates a shared_variables package specification and demonstrates the behavior of a non-serially reusable package specification. The package defines a constant and a variable. You can use the package specification to test the behavior of shared variables.

```
SQL> CREATE OR REPLACE PACKAGE shared IS
2   lv_protected   CONSTANT NUMBER := 1;
3   lv_unprotected CONSTANT NUMBER := 1;
4   END shared;
5   /
```

The following change_unprotected procedure changes the state of the package-level variable and then prints the lv_unprotected variable value. It takes one formal parameter, which can be any number.

```
SQL> CREATE OR REPLACE PROCEDURE change_unprotected
2  (pv_value NUMBER) IS
3  /* Declare the initial package variable value. */
4  lv_package_var NUMBER := shared.lv_unprotected;
5  /* Define the unit to run in a discrete session. */
6  PRAGMA AUTONOMOUS_TRANSACTION;
7  BEGIN
8   shared.lv_unprotected := shared.lv_unprotected + pv_value;
9   dbms_output.put_line(
10   'Calls ['||lv_package_var||'] + ['||pv_value||']'
11   || ' = ['||shared.lv_unprotected||']');
12   END change_unprotected;
13  /
```

**NOTE**
You can access package specification variables from PL/SQL blocks but not from SQL commands.

Line 4 captures the value from the package-level variable before reassigning it a value on line 8. Lines 9 through 11 print the output as the *number to add*, the *initial value* of the `lv_unprotected` package-level variable, and the *new value* of the `lv_unprotected` package-level variable. You can test the durability of the shared package-level variable with the following anonymous block program. It calls the `change_unprotected` procedure four times.

```
SQL> BEGIN
  2   FOR i IN 1..4 LOOP
  3     change_unprotected(i);
  4   END LOOP;
  5   END;
  6  /
```

It prints

```
Calls [1] + [1] = [2]
Calls [2] + [2] = [4]
Calls [3] + [4] = [7]
Calls [4] + [7] = [11]
```

You should note that *number to add* increments by one, and the *initial value* starts at 1 and becomes the *new_value* the next time you call the `change_unprotected` procedure. This type of incrementing continues until the package ages out of the SGA, or you switch connections. You use the following command to reset the `shared_variables` package to age out of the SGA:

```
SQL> ALTER PACKAGE shared_variables COMPILE SPECIFICATION;
```

The procedure always returns 3 when you redefine it as serially reusable. This is true because each call to the package gets a fresh copy. Serially reusable packages re-initialize the values of shared variables. The only difference between a serially reusable variable and a constant is that a constant can never change its value, while a variable can. The change is lost on any subsequent call to the package when the package is serially reusable. As a rule of thumb, package specification variables should always be constants.

## Types

There are two generalized types that you can declare in packages: static data types and dynamic data types. Data types are typically PL/SQL structures, collections, reference cursors, and cursors. All of these can be dynamic or static data types. They are dynamic when their declaration anchors their type to a row or column definition. You use the `%ROWTYPE` to anchor to a row and the `%TYPE` to anchor to a column, as qualified in the "Attribute and Table Anchoring" section of Chapter 3. Types are static when they rely on explicitly declared SQL data types, such as `DATE`, `INTEGER`, `NUMBER`, or `VARCHAR2`.

As a general rule, package specifications are independent of other schema-level objects. You build dependencies when you anchor types declared in package specifications to catalog objects, like tables and views. If something changes in the dependent table or view, the package specification becomes invalid. As discussed later in the chapter, in the section "Managing Packages in the Database Catalog," changes in package specifications can create a *cascade reaction* that invalidates numerous package bodies and stand-alone schema-level programs.
