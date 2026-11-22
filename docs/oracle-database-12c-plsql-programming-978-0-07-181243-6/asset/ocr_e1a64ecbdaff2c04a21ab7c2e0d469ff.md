# Pass-by-Reference Functions

Pass-by-reference functions can exhibit many of the behaviors we've worked through earlier in the chapter. As discussed, they can have IN, IN OUT, or OUT mode parameters. An IN mode parameter passes in a value that can change but is consumed wholly. An IN OUT mode parameter passes in a reference that can change and be returned in a new state. An OUT mode parameter passes in nothing but can return something.

You use pass-by-reference functions when you want to perform an operation, return a value from the function, and alter one or more actual parameters. These functions can only act inside the scope of another program or environment. The SQL*Plus environment lets you define session-level variables (also known as bind variables) that you can use when you call these types of functions. You cannot pass *literals* (like dates, numbers, or strings) into a parameter defined as OUT or IN OUT mode.

PL/SQL pass-by-reference functions are defined by the following six rules:

+   - At least one formal parameter must be defined as a *read-only* or *read-write* variable by using the OUT mode or IN OUT mode, respectively.
+   - All formal parameters are locally scoped variables that you can change during operations inside the function.
+   - Any formal parameter can use any valid SQL or PL/SQL data type. Only functions with parameter lists that use SQL data types work in SQL statements.
+   - Any IN mode formal parameters can have a default initial value.
+   - The formal return variable can use any valid SQL or PL/SQL data type, but pipelined return tables must be used in SQL statements. You can't access pipelined table results in another PL/SQL scope.
+   - Any system reference cursor cast from a SQL query into a function is not writeable and therefore must be passed through an IN mode parameter.

The following pass-by-reference *counter* function demonstrates returning an altered parameter variable value and a discrete return variable. The IN OUT mode *pv_number* variable submits a number that's incremented inside the *counter* function. The counter function's formal return type is a VARCHAR2, and it holds a message about the incoming and outgoing value of the *pv_number* parameter.

```
SQL> CREATE OR REPLACE FUNCTION counter
 2   ( pv_number    IN OUT INTEGER
 3   , pv_increment_by IN    INTEGER DEFAULT 1 )
 4   RETURN VARCHAR2 IS
 5   /* Declare a return value. */
 6   lv_return  VARCHAR2(50) := 'Inbound [';
 7   BEGIN
 8   /* Add inbind value. */
 9   lv_return := lv_return || pv_number || '] ';
10  /* Replace a null value to ensure increment. */
11  IF pv_number IS NOT NULL THEN
12    pv_number := pv_number + pv_increment_by;
13  ELSE
14
```