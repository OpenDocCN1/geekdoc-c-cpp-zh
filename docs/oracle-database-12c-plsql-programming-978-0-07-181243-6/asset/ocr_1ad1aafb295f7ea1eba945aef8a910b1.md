This section has demonstrated how to declare exceptions and use them. You have seen how to map existing Oracle errors and error message definitions to user-defined exceptions. You have also seen how to provide your own error messages dynamically.

# Review Section

This section has described the following points about user-defined exceptions:

+   - You can declare user-defined exceptions in any declaration block.
+   - You can declare a PRAGMA, which is a precompiler instruction or compiler directive that maps an error code to a user-defined exception.
+   - The RAISE statement lets you throw an exception.
+   - A RAISE statement with an Oracle error code lets the SQLERRM function return an error code and message.
+   - A RAISE statement with a user-defined error code lets the SQLERRM function return only an error code because there's no external message file that supports the error code.
+   - The RAISE_APPLICATION_ERROR function lets you raise a dynamic error code and message with or without an exception stack.

# Exception Stack Functions

The exception stack is a first-in, last-out data structure. The first error thrown becomes the last error displayed. This is analogous to a stack of printed paper. The first page printed is at the bottom of the stack, and the last page printed is at the top.

PL/SQL throws an exception in the execution block when a failure occurs. The failure triggers or fires any exception handlers in the local exception block. Program units re-throw exceptions when they're not handled locally. This re-throwing can occur once, twice, or several times. It continues until control returns to the outermost PL/SQL block.

The behavior or re-throwing exceptions creates an error stack. You analyze the error stack to find the root cause. The root cause is always the first error thrown.

There are two approaches to managing errors in PL/SQL. Which approach you should choose depends on your application transaction control requirements. You raise an exception to stop the process when you run into a fatal business logic gap. Such an exception stops the business process and rolls back the transaction to a state where the data is safe and consistent. Alternatively, you log a nonfatal business process error by using an autonomous block of code. The best way to do that is to use a database trigger, which Chapter 12 covers.

Oracle Database 12c introduces the utl_call_stack package, which contains the functions and procedures listed in Table 7-3. Oracle Database 10g forward only has the format_error_backtrace function, which you find in the dbms_utility package.

We need to create a couple of stored procedures before we use the utl_call_stack package. They're kept very short to show a three-level call stack:

```
SQL> CREATE OR REPLACE PROCEDURE pear IS
  2  /* Declare two variables. */
  3  lv_one_character  VARCHAR2(1);
```