You can also query the object type, as shown here:

```
SQL> SELECT base_t(1, 'Hello World!') FROM dual;
```

This produces the following results:

```
BASE_T(1,'BASE_T') (OBJ_ID, OBJ_NAME)
-----------------------------------
BASE_T(1, 'BASE_T')
```

You should note that the output from a query against a base type prints the flattened object—the object type name with the constructor call parameters in parentheses—and, new in Oracle Database 12c, renders the object signature. The formal parameter list for the default constructor. The default constructor exists for any object type until you define a constructor function and implement it in the object body.

Adding a constructor function is straightforward, but dropping one among several constructor functions isn't quite as simple. So, we're going to create one constructor function that we'll remove later, and create another constructor function that we'll keep. This is the one that we will drop:

```
SQL> ALTER TYPE base_t
2 ADD
3 CONSTRUCTOR FUNCTION base_t
4 ( obj_id NUMBER ) RETURN SELF AS RESULT
5 CASCADE INCLUDING TABLE DATA;
6 /
```

Here's how you add a constructor function that lets you set both of the columns in the base_t object type:

```
SQL> ALTER TYPE base_t
2 ADD
3 CONSTRUCTOR FUNCTION base_t
4 ( obj_id NUMBER
5 , obj_name VARCHAR2 ) RETURN SELF AS RESULT
6 CASCADE INCLUDING TABLE DATA;
7 /
```

You can also add a member function with the following syntax:

```
ALTER TYPE base_t
ADD MEMBER FUNCTION to_string RETURN VARCHAR2
CASCADE INCLUDING TABLE DATA;
```

Disconnecting and reconnecting to the database lets us DESCRIBE the object type:

```
SQL> desc base_t;
base_t is NOT FINAL
Name Null? Type
----------------------------------------
OBJ_ID NUMBER
OBJ_NAME VARCHAR2(30)
```