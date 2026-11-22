
The choice of invalid_userenv_parameter also mirrors its actual definition in the sys.standard package body. The code prints the standard Oracle error message:

```
ORA-02003: invalid USERENV parameter
```

Our prior example relies on a predefined Oracle exception. Let's examine what happens when we map a user-defined error code to a local exception. Again, it's important to note that you must declare user-defined error codes in the range of -20001 to -20999.

The following maps a local exception to a user-defined error code:

```
SQL> DECLARE
  2   e EXCEPTION;
  3   PRAGMA EXCEPTION_INIT(e, -20001);
  4   BEGIN
  5     RAISE e;
  6   EXCEPTION
  7     WHEN e THEN
  8     dbms_output.put_line(SQLERRM);
  9   END;
 10  /
```

Line 3 maps the local exception to a valid user-defined error code. Line 5 raises or throws the exception. Line 7 catches our local exception and prints

```
ORA-20001:
```

The SQLERRM function returns only the user-defined error code because there's no standard message associated with user-defined error codes. The next section shows you how to fix that deficit with the RAISE_APPLICATION_ERROR function.

## Dynamic User-Defined Exceptions

This section shows you how to declare an exception, assign it a number, and provide it with a user-defined error message. This is the third type of exception, a dynamic user-defined exception. This section also introduces the idea of an error stack, which is a collection of cascading exceptions.

The RAISE_APPLICATION_ERROR function lets you raise an exception and provide a customized error message. The prototype for the dynamic RAISE_APPLICATION_ERROR function is

```
RAISE_APPLICATION_ERROR(error_number, error_message [, keep_errors])
```

The function's first formal parameter is an error number, which must be in the range of -20001 to -20999. You raise an ORA-21000 error when you provide any other value. The second formal parameter is a user-defined error message. You can provide any string message value you'd like, but try to keep it under 68 characters, because SQLERRM returns a nine-character error code, a semicolon, and white space before the error message. The last formal parameter is optional. The optional parameter has a default value of FALSE. You override it by providing a TRUE value, in which case you're instructing the function to add the new error message to any existing error stack.

It's possible to show how to use the dynamic RAISE_APPLICATION_ERROR function without declaring an exception or compiler directive. The following raises a dynamic exception without a local exception or compiler directive:

```
SQL> BEGIN
2   RAISE_APPLICATION_ERROR(-20001, 'A not too original message.');
3   EXCEPTION
4   WHEN others THEN
5     dbms_output.put_line(SQLERRM);
6   END;
7   /
```

Line 2 raises the dynamic exception. Line 4 catches any exception because it uses the generic others keyword. The program prints

ORA-20001: A not too original message.

The next program combines declaring an EXCEPTION variable and a compiler directive with declaring a dynamic exception. It shows you how they work together in a program. Why bother declaring an EXCEPTION variable and compiler directive when dynamic exceptions don't need them? Because you can create a custom exception handler when you combine them with a dynamic exception.

The anonymous block code follows:

```
SQL> DECLARE
2   e EXCEPTION;
3   PRAGMA EXCEPTION_INIT(e, -20001);
4   BEGIN
5   RAISE_APPLICATION_ERROR(-20001, 'A less original message.');
6   EXCEPTION
7   WHEN e THEN
8     dbms_output.put_line(SQLERRM);
9   END;
10  /
```

Line 2 declares the exception variable. Line 3 declares the compiler directive with a user-defined error code value. Line 5 throws the exception with the same user-defined error code. Line 7 catches the dynamic error because the error code values on lines 3 and 5 couple the behavior of the exception variable and handler exception.

The specialized error handler prints the same dynamic error message:

ORA-20001: A less original message.

Unlike the message files for standard Oracle errors, this message is dynamic to your PL/SQL program units. The SQLERRM built-in function does not look up the message in an external file for a dynamic exception. Instead, it uses the string literal value provided as the second parameter to the RAISE_APPLICATION_ERROR function.

**TIP** Oracle stores error messages by language in several of the Oracle home directories, and all the error messages have a *.msg file type.

Building on what you now know, let's add and shift some code from a prior example and then look at how to generate an error stack with the RAISE_APPLICATION_ERROR function.

The following program simply throws and captures a value_error exception:

```
SQL> DECLARE
  2  lv_a    VARCHAR2(1);
  3  lv_b    VARCHAR2(2) := 'AB';
  4  BEGIN
  5  lv_a := lv_b;
  6  dbms_output.put_line('Never reaches this line.');
  7  EXCEPTION
  8  WHEN value_error THEN
  9  RAISE_APPLICATION_ERROR(-20001,'A specific message.');
 10  WHEN others THEN
 11  dbms_output.put_line(SQLERRM);
 12  END;
 13  /
```

Line 5 throws a value_error exception by attempting a two-character assignment to a one-character variable. The value_error exception handler raises a dynamic exception on line 9, which suppresses the original exception:

```
DECLARE
*
ERROR at line 1:
ORA-20001: A specific message.
ORA-06512: at line 9
```

This is the default behavior of the RAISE_APPLICATION_ERROR function. The last element of the exception is an ORA-06512 error. It reports the line number that threw the exception, which is line 9, where you raise the application error. You can change the default behavior of the RAISE_APPLICATION_ERROR function by replacing the default value of the optional third parameter.

The modified line 11 would look like this:

```
11  RAISE_APPLICATION_ERROR(-20001,'A specific message.',TRUE);
```

It would raise the following error stack:

```
DECLARE
*
ERROR at line 1:
ORA-20001: A specific message.
ORA-06512: at line 9
ORA-06502: PL/SQL: numeric or value error: character string buffer too small
```

What's lost in this approach is the original line number of the error. What's gained is a list of all raised exceptions. In real code, the RAISE_APPLICATION_ERROR function would provide a meaningful error to your support personnel, who could then proceed to troubleshoot the problem.

This section has demonstrated how to declare exceptions and use them. You have seen how to map existing Oracle errors and error message definitions to user-defined exceptions. You have also seen how to provide your own error messages dynamically.

## Review Section

This section has described the following points about user-defined exceptions:

- You can declare user-defined exceptions in any declaration block.
- You can declare a PRAGMA, which is a precompiler instruction or compiler directive that maps an error code to a user-defined exception.
- The RAISE statement lets you throw an exception.
- A RAISE statement with an Oracle error code lets the SQLERRM function return an error code and message.
- A RAISE statement with a user-defined error code lets the SQLERRM function return only an error code because there's no external message file that supports the error code.
- The RAISE_APPLICATION_ERROR function lets you raise a dynamic error code and message with or without an exception stack.

## Exception Stack Functions

The exception stack is a first-in, last-out data structure. The first error thrown becomes the last error displayed. This is analogous to a stack of printed paper. The first page printed is at the bottom of the stack, and the last page printed is at the top.

PL/SQL throws an exception in the execution block when a failure occurs. The failure triggers or fires any exception handlers in the local exception block. Program units re-throw exceptions when they're not handled locally. This re-throwing can occur once, twice, or several times. It continues until control returns to the outermost PL/SQL block.

The behavior of re-throwing exceptions creates an error stack. You analyze the error stack to find the root cause. The root cause is always the first error thrown.

There are two approaches to managing errors in PL/SQL. Which approach you should choose depends on your application transaction control requirements. You raise an exception to stop the process when you run into a fatal business logic gap. Such an exception stops the business process and rolls back the transaction to a state where the data is safe and consistent. Alternatively, you log a nonfatal business process error by using an autonomous block of code. The best way to do that is to use a database trigger, which Chapter 12 covers.

Oracle Database 12c introduces the utl_call_stack package, which contains the functions and procedures listed in Table 7-3. Oracle Database 10g forward only has the format_error_backtrace function, which you find in the dbms_utility package.

We need to create a couple of stored procedures before we use the utl_call_stack package. They're kept very short to show a three-level call stack:

```
SQL> CREATE OR REPLACE PROCEDURE pear IS
  2  /* Declare two variables. */
  3  lv_one_character  VARCHAR2(1);
```
