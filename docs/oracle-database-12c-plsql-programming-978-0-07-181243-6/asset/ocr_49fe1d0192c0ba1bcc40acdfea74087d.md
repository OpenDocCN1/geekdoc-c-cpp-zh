```
24  -- Define published function and procedure.
25  FUNCTION get RETURN VARCHAR2 IS
26  BEGIN
27      RETURN variable;
28  END get;
29
30  PROCEDURE set (value VARCHAR2) IS
31  BEGIN
32      IF NOT locked THEN
33          variable := value;
34          dbms_output.put_line('The new value until release is '||'['||get||'].');
35      END IF;
36  END set;
37
38  /
```

The key action occurs in the set procedure. It locks the package to change, changes a shared variable, gets a copy of the temporary value (also known as a *transitive value*) of the shared variable, and unlocks the package. The unlock procedure resets the control key and resets the shared package variable.

You can test this by first creating a session or bind variable:

```
SQL> VARIABLE current_content VARCHAR2(20)
```

After setting the bind variable, you call the function and return the value into the bind variable. A SELECT statement lets you see the initial package value, as shown:

```
SQL> CALL components.get() INTO :current_content;
SQL> SELECT :current_content AS contents FROM dual;
```

It returns the following:

```
CONTENTS
----------
Initial Value
```

The temporary value is printed to console when you call the set procedure. At least, it is printed when you've enabled SERVEROUTPUT first.

```
SQL> SET SERVEROUTPUT ON SIZE UNLIMITED
SQL> EXECUTE components.set('New Value');
```

The output should look like this:

```
The new value until release is [New Value].
```

A subsequent call to the get function returns the original value of the package variable. The components package implements a Singleton pattern for shared package variables.

The locked function and unlock procedure ensure that the package state is always the same.

You are allowed to call the set procedure to change a variable, and then see the change with a call to the get function. This is not possible when the package is serially reusable. A call to the get function inside the set function always grabs a new copy of the package when the package is declared serially reusable.