```
[EXCEPTION
WHEN some_exception THEN
    some exception_handling_statement; -- Check rules in Chapter 7.
END [ procedure_name ];
END [ package_name ];
/
```

You must include the SERIALIZABLE_REUSABLE PRAGMA (precompiler directive) in the package body if the package specification uses it. This practice differs from the PRAGMA instructions covered earlier.

# Variables

Package-level variables declared in package bodies differ from those declared in package specifications. You can't access package-level variables outside of the package. That's why they're sometimes called _protected_ or _private_. Only functions and procedures published by the package specification can access package-level variables. This makes these variable very much like instance variables in an OOPL like Java, which would make them private variables. At least, package-level variables retain their state from the point of the first call to the package until the end of the session or they age out of the SGA.

Packages act like classes, and package functions and procedures act like methods in OOPL classes. In that vein, published functions and procedures are public, package-level functions and procedures are protected (or limited to the package scope), and local functions and procedures are private. Package-level variables are called _protected_ and _private_ interchangeably by developers, but they should be considered private to the package and protected to the functions and procedures of the package.

The following package specification creates a function and a procedure. The get function returns the value of a package body variable. The set procedure lets you reset a package body variable's value. This package is non-serially reusable, so it retains its variable values until the package ages out of the SGA.

```
SQL> CREATE OR REPLACE PACKAGE package_variables IS
2  /* Declare package components. */
3  PROCEDURE set (value VARCHAR2);
4  FUNCTION get RETURN VARCHAR2;
5  END package_variables;
6  /
```

Package specifications don't know which private components exist in package bodies. The implementation details of private components are not visible outside of the package body. Public functions and procedures can access any private component, such as private variables, data types, functions, and procedures. Other PL/SQL programs can also call any of the public functions and procedures. At least, other programs can call them if the programs are granted the EXECUTE privilege on the package or are included in the white list of authorized callers.

Package bodies declare private variables, data types, functions, and procedures. Any public function or procedure can access and use any of the private components because they share the same implementation scope. Private functions and procedures also can call other private functions and procedures. In both cases, functions and procedures in a package body can call