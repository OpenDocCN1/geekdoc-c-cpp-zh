The behavior of managing a default CONSTRUCTOR function can be tricky, but they simplify the construction of object instances. The default CONSTRUCTOR function hides (_from the eyes of the consuming developer_) the details of creating an object instance. The overriding CONSTRUCTOR function provides the values to build an object instance but hides the details of how to do so.

# Object Type Arguments and CONSTRUCTOR Functions Must Agree

As mentioned, the names of CONSTRUCTOR function parameters must match the names and data types defined in the object type's CONSTRUCTOR function prototype. Let's say you violate this rule when you define the object type, like this change to the example shown in the previous illustration:

```
SQL> CREATE OR REPLACE TYPE hello_there IS OBJECT
  2  ( who VARCHAR2 (20)
  3  , CONSTRUCTOR FUNCTION hello_there
  4  RETURN SELF AS RESULT
  5  , CONSTRUCTOR FUNCTION hello_there
  6  ( bad VARCHAR2 )
  7  RETURN SELF AS RESULT
  8  ...
  9  INSTANTIABLE NOT FINAL,
 10 /

```

Line 2 defines who as the only attribute of the hello_there object type. Line 6 violates the rule of name agreement between object type attributes and CONSTRUCTOR function parameter names. Oddly, it compiles without a problem. Personally, I believe this behavior should be considered a bug, but it's been the same through several Oracle Database releases. The hello_there object type compiles successfully.

You get a compilation error when you breach the rule of name agreement between object type attributes and CONSTRUCTOR function parameter names. Let's say you try to write a CONSTRUCTOR function that uses parameter name that violates the rule of name agreement, like:

```
SQL> CREATE OR REPLACE TYPE BODY hello_there IS
  10 ...
  11 CONSTRUCTOR FUNCTION hello_there
  12 (bad VARCHAR2) RETURN SELF AS RESULT IS
  13 BEGIN
  14 self.who := bad;
  15 RETURN;
  16 END hello_there;
  17 ...
  32 END;
  33 /

```