other functions and procedures without prepending the package name and component selector (.). However, in some circles, it's considered a good practice to include the package name before calls to private functions and procedures. From my perspective, it certainly avoids ambiguity. Likewise, you can use the package name and component selector to qualify local or private variables and data types.

The package body implements the previous package specification as follows:

```
SQL> CREATE OR REPLACE PACKAGE BODY package_variables IS
 2  /* Declare package scope variable. */
 3  variable VARCHAR2(20) := 'Initial Value';
 4  /* Implement a public function. */
 5  FUNCTION get RETURN VARCHAR2 IS
 6  BEGIN
 7    RETURN variable;
 8  END get;
 9  /* Implement a public procedure. */
10  PROCEDURE set(value VARCHAR2) IS
11  BEGIN
12    variable := value;
13    END set;
14  END package_variables;
15  /
```

The get function returns the package-level variable. The set procedure resets the package-level variable. After you compile the program, you can test the behavior by declaring a session-level (bind) variable. Call the get function to return a value into the bind variable. You can then query the bind variable.

```
SQL> VARIABLE outcome VARCHAR2(20)
SQL> CALL package_variables.get() INTO :outcome;
SQL> SELECT :outcome AS outcome FROM dual;
```

The output is

```
OUTCOME
----------------------
Initial Value
```

Execute the set procedure to reset the variable's value. Call the get function again before you requery the bind variable. The test results are

```
SQL> EXECUTE package_variables.set('New Value');
SQL> CALL package_variables.get() INTO :outcome;
SQL> SELECT :outcome AS outcome FROM dual;
```

The output is

```
OUTCOME
----------------------
New Value
```