Many developers use the OTHERS keyword as a catch-all handler, but good coding practices recommend using specific exception handlers. You should always place the specific exception handler before the OTHERS handler. PL/SQL also enables us to define user-defined exceptions and write dynamic exceptions. The next two subsections discuss how.

# User-Defined Exceptions

You can declare user-defined exceptions in either of two ways: declare an EXCEPTION variable only or declare an EXCEPTION variable and EXCEPTION_INIT compiler directive. The EXCEPTION variable by itself lets you catch a user-defined exception with an others exception handler and if statement. The if statement checks for the user-defined exception number (oddly enough, 1 is a number). The combination of an EXCEPTION variable and EXCEPTION_INIT compiler directive lets you create a customer exception handler. As you’ll see shortly, the EXCEPTION_INIT compiler directive maps an exception handler name to a known Oracle error code.

```
SQL> DECLARE
  2   lv_error EXCEPTION;
  3   BEGIN
  4   RAISE lv_error;
  5   dbms_output.put_line('Can't get here.');
  6   EXCEPTION
  7   WHEN OTHERS THEN
  8   IF SQLCODE = 1 THEN
  9   dbms_output.put_line('This is ['||SQLERRM||']');
  10  END IF;
  11  END;
  12  /
```

The example declares a user-defined exception of lv_error on line 2 and raises it as an exception on line 4. The generic OTHERS exception traps the error on line 7, and the if statement checks for a user-defined exception on line 8.

The program raises the exception and prints:

![](bbox=[0.103, 0.646, 0.503, 0.686])

A two-step declaration process lets you declare an exception and map it to a number. The first step declares the variable and the second step maps the variable to a PRAGMA, EXCEPTION_INIT precompiler instruction:

```
SQL> DECLARE
  2   lv_sys_context VARCHAR2(20);
  3   lv_error EXCEPTION;
  4   PRAGMA EXCEPTION_INIT(lv_error,-20003);
  5   BEGIN
  6   lv_sys_context := SYS_CONTEXT('USERENV','PROXY_PUSHER');
  7   RAISE lv_error;
  8   dbms_output.put_line('Can't get here.');
  9   EXCEPTION
  10  WHEN lv_error THEN
```