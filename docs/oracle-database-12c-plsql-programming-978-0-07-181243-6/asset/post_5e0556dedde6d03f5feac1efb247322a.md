
SELF isn't case sensitive like Java's this. CONSTRUCTOR functions can also use PRAGMA instructions to restrict their behaviors. As for the MAP and ORDER functions, you can only implement one or the other in any object type.

You can define functions with a CONSTRUCTOR, MEMBER, or STATIC keyword. A MEMBER function or procedure works with instance data, while a STATIC function or procedure works without instantiating an instance of the object. Parameter lists for MEMBER or STATIC functions and procedures follow the same rules as those for stand-alone functions and procedures, as qualified in Chapter 6.

Attributes (instance variables) and methods are listed in a single parameter list that applies to the object type. You can't declare object variables as you can package variables. All attributes are instance-only variables, which means you can access them only after you construct an object instance.

You need to list elements in the following order: attributes, constructors, functions, procedures, and the MAP or ORDER function. If you try to put an attribute at the end of the list, you'll receive a PLS-00311 error telling you that the declaration of the object type is malformed because you have elements out of sequence.

The prototype for object types is

```
CREATE [ OR REPLACE ] OBJECT TYPE object_name [UNDER parent_object_type]
{EDITIONABLE | NONEDITIONABLE}
[AUTHID {DEFINER | CURRENT_USER}]
{ACCESSIBLE BY
({ [FUNCTION | PROCEDURE | PACKAGE] [TYPE] {schema.}unit_name
| { [FUNCTION | PROCEDURE | PACKAGE | TYPE] {schema.}unit_name}
[, ... ]] ) IS OBJECT
[{INSTANCE variables (sql_datatype | plsql_datatype)
| {CONSTRUCTOR FUNCTION constructor_name
({parameter_list}) RETURN RESULT AS SELF
| {{OVERRIDING} MEMBER | STATIC} FUNCTION function_name
({parameter_list}) RETURN {sql_datatype | plsql_datatype }
| {OVERRIDING} MEMBER PROCEDURE procedure_name
({parameter_list})
| {MAP FUNCTION map_name RETURN {CHAR | DATE | NUMBER | VARCHAR2 } |
[ORDER FUNCTION order_name RETURN { sql_data_type | plsql_data_type }])}
[NOT] INSTANTIABLE [NOT] FINAL;
/
```

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_488_0.png)

> NOTE
> The OR REPLACE clause is very important because without it you must drop the object type before attempting to redeclare it.

Oracle object types are EDITIONABLE from Oracle Database 11g, Release 2 forward. The EDITIONABLE clause lets you create concurrent versions of object types. With concurrent versions of object types you can support current and future software requirements. Together, they let you concurrently test and migrate users from the old edition to the new edition by simply switching editions.

The ACCESSIBLE BY clause, which is new to Oracle Database 12c, lets you white list the callers of the object type. The “White Listing Object Types” section later in this chapter shows you how to white list your object types.

Any MEMBER or STATIC function can return a scalar or composite data type. The composite data types can be any object type or SQL collection data type. A MEMBER or STATIC function can’t return a collection of a PL/SQL record type.

The INSTANTIABLE clause is the default behavior. The INSTANTIABLE clause makes it possible for you to create instances of an object type. You limit an object type to only STATIC functions and STATIC procedures when you make an object type NOT INSTANTIABLE.

Objects also are FINAL by default. You can’t subclass a FINAL object type. That’s why all the object type examples use a NOT FINAL clause, which makes object types subclassable.

You can build an object type with the following statement:

```
Attributes are declared as
privately scoped class
instance variables.

CREATE OR REPLACE TYPE hello_there IS OBJECT
  ( who VARCHAR2(20),
  CONSTRUCTOR FUNCTION hello_there
  RETURN SELF AS RESULT
  , CONSTRUCTOR FUNCTION hello_there
  ( who VARCHAR2 )
  RETURN SELF AS RESULT
  MEMBER PROCEDURE to_string )
INSTANTIABLE NOT FINAL;
/
A MEMBER function works
only for a class instance.

Constructor functions can be overloaded,
meaning they can have the same name as
the name of the Object type.

Constructor functions always
return an instance
of an object.
```

The hello_there basic class has two CONSTRUCTOR functions and only the to_string instance method. CONSTRUCTOR function names must match the object type name, like Java classes. One CONSTRUCTOR function creates an instance of the object without actual call parameters, while the other requires a mandatory parameter to create an instance of the object type. If you changed the mandatory parameter in the CONSTRUCTOR function to an optional parameter, you could trigger a PLS-00307 exception at runtime. This happens because the signature of a no-parameter CONSTRUCTOR function and that of a CONSTRUCTOR function with one optional parameter are equal at runtime when you don’t supply a value. A call made with a parameter would resolve and construct an object instance.

> NOTE
> The compiler raises a PLS-00658 error when you forget to match your CONSTRUCTOR function to the name of the object type.

The MEMBER procedure is only accessible once you've created an object instance. This object is instantiable (capable of creating an object instance) and NOT FINAL (capable of being extended or subtyped). Subtypes of object types are also called type dependents by the Oracle documentation. All object type variables are instance variables. As such, they are not available through static functions and procedures.

After you create an object type, you examine it by using the DESCRIBE command, like

```
SQL> describe HELLO_THERE
```

You get the following back to your console:

```
HELLO_THERE is NOT FINAL
Name Null? Type
----------------------------------------
WHO VARCHAR2 (20)
METHOD
FINAL CONSTRUCTOR FUNCTION HELLO_THERE RETURNS SELF AS RESULT
METHOD
FINAL CONSTRUCTOR FUNCTION HELLO_THERE RETURNS SELF AS RESULT
Argument Name Type In/Out Default?
----------------------------------------
WHO VARCHAR2 IN
MEMBER PROCEDURE TO_STRING
```

The output is different from what you get describing a table, view, function, procedure, or package. You get a list of all instance variables, class CONSTRUCTOR functions, and member functions and procedures.

The next section shows you how to implement this declaration. You'll also see how to construct an instance and use it in a PL/SQL block.

## Implementing Object Bodies

PL/SQL object bodies, like package bodies, must implement their declarations exactly. This means you must provide an implementation in the object body for everything you have in the object type. Unlike when implementing declarations for package bodies, you can't add private methods known only to the object body. Nor can you add the equivalent of package-level variables inside an object body implementation. The only attributes, functions, and procedures in object bodies are those declared in the object type. This will become clearer later in this chapter when we discuss how you create subtypes or specializations of your object types.

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_490_0.png)

> NOTE Unlike the object types in some OOPLs, Oracle Database 12c object types don't support inner classes.

Inside of functions and procedures, you can define named functions and procedures in the declaration block and define anonymous block programs in the execution block. You address the attributes of object types by prefixing them with SELF, a component selector (.), and the attribute name.

The following is the prototype for implementing an object body:

```
CREATE [ OR REPLACE ] OBJECT TYPE object_name
[AUTHID { DEFINER | CURRENT_USER } ] IS
[ ( CONSTRUCTOR FUNCTION constructor_name
[ ( parameter_list ] ) RETURN RESULT AS SELF IS
BEGIN
execution_statements;
END [ constructor_name ]; ]
[ MEMBER | STATIC ] FUNCTION function_name
[ ( parameter_list ) ] RETURN { sql_data_type | plsql_data_type } IS
BEGIN
execution_statements;
END [ function name ]; ]
[ MEMBER | STATIC ] PROCEDURE procedure_name IS
[ ( parameter_list ) ]
BEGIN
execution_statements;
END [ procedure name ];
[ ( MAP FUNCTION map_name RETURN { CHAR | DATE | NUMBER | VARCHAR2 } ) IS
BEGIN
execution_statements;
END [ procedure name ]; ]
[ ORDER FUNCTION order_name RETURN { sql_data_type | plsql_data_type } IS
BEGIN
execution_statements; ] )
END [ object_name ];
```

An object body implementation is very similar to a package body implementation, except it excludes local variables and components. As mentioned earlier, the MAP and ORDER functions are specialized units, and you can only implement whichever one was declared in the object type.

**TIP**
Exclude the object name at the end of the object body, because it sometimes suppresses meaningful errors and causes compilation failure.

There are a few subtle changes between traditional functions and procedures and object bodies. The least subtle is the idea of an object instance. An object instance is represented inside the object body as SELF. SELF is a departure from the traditional this keyword from Java and other OOPs. Object instance attributes are elements of SELF, just as field values are elements of
