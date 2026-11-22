These predefined exceptions are very handy tools for writing exception handlers. You should use these when they meet your exception handling needs. When they don't meet your needs, you should create user-defined exceptions.

# # User-Defined Exceptions

You can declare user-defined exceptions in the following three ways. This section explains all three and shows you how to implement and throw them.

+   - Declare an EXCEPTION variable in the declaration block, which you can throw by using the RAISE statement.
+   - Declare an EXCEPTION variable and map it to a standard Oracle exception with a PRAGMA (or precompiler) instruction in the declaration block. This type of error occurs when the code generates the standard Oracle exception.
+   - Use the raise_application_error function to create a dynamic exception. This technique doesn't require you to declare an EXCEPTION variable. The function lets you map a user-defined error code to a message. You can call the raise_application_error function in the execution or exception blocks. Calling the function throws a dynamic exception. It's important to note that you must use an integer in the range of -20000 to -20999 as the error number.

> > NOTE
> Oracle E-Business Suite and other software applications already use numbers in the -20000 to -20999 range for their exceptions. You should try to avoid conflicts when working with the Oracle E-Business Suite.

The “Declaring User-Defined Exceptions” subsection shows you how to work with the first two types of user-defined exceptions. The subsequent “Dynamic User-Defined Exceptions” subsection shows you how to use the third type of exception.

# ## Declaring User-Defined Exceptions

This section shows you how to declare an exception and raise it. It also shows you how to declare a precompiler instruction or compiler directive that lets you map an exception to an error code. Moreover, it covers the first two types of user-defined exceptions.

You declare an exception like any other variable in PL/SQL. After declaring it, you can raise the exception, but you have no way to catch it in the exception handler. The purpose behind your user-defined exception dictates which way you declare it.

The following program declares and raises an exception:

```
SQL> DECLARE
  2   e EXCEPTION;
  3  BEGIN
  4   RAISE e;
  5   dbms_output.put_line('Can't get here.');
  6  EXCEPTION
```