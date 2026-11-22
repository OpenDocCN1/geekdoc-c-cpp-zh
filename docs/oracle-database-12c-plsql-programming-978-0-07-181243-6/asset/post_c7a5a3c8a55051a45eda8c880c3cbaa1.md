
| Package Function | Description |
| :--- | :--- |
| backtrace_depth | Returns the number of backtrace items in the backtrace. It returns a PLS_INTEGER of 1 or greater, and returns a 0 in the absence of an exception. |
| backtrace_line | Returns the line number of the backtrace unit at the specified backtrace depth. It takes a single input parameter, which is the result from the backtrace_depth function. It returns the line number where the error occurred at that particular depth of execution. |
| backtrace_unit | Returns the name of the unit at the specified backtrace depth. It takes a single input parameter, which is the result from the backtrace_depth function. It returns a module name or a null value for an anonymous block. |
| current_edition | Returns the current edition name of the unit of the subprogram at the specified dynamic depth. It takes a single input parameter, which is the result from the backtrace_depth function. It returns the edition name of the program where the database employs edition-based redefinition. |
| concatenate_subprogram | Returns a concatenated form of a unit-qualified name. Takes the qualified name as an input parameter and returns the fully qualified program name. |
| dynamic_depth | Returns the number of subprograms on the call stack. |
| error_depth | Returns the number of errors on the error stack. |
| error_msg | Returns the error message of the error at the specified error depth. |
| error_number | Returns the error number of the error at the specified error depth. It takes a single input parameter, which is the result from the backtrace_depth function. |
| lexical_depth | Returns the lexical nesting level of the subprogram at the specified dynamic depth. It takes a single input parameter, which is the result from the backtrace_depth function. |
| owner | Returns the owner name of the unit of the subprogram at the specified dynamic depth. It takes a single input parameter, which is the result from the backtrace_depth function. |
| unit_line | Returns the line number of the unit of the subprogram at the specified dynamic depth. It takes a single input parameter, which is the result from the backtrace_depth function. |
| subprogram | Returns the unit-qualified name of the subprogram at the specified dynamic depth. It takes a single input parameter, which is the result from the backtrace_depth function. |

```
4   lv_two_character   VARCHAR2(2) := 'AB';
5   BEGIN
6   lv_one_character := lv_two_character;
7   END pear;
8   /
```

Staying with the simple example of assigning a two-character string to a one-character variable, the pear procedure declares lv_one_character and lv_two_character variables on lines 3 and 4, respectively. The assignment of the two-character value to the one-character variable on line 6 will throw an error whenever you call the pear procedure. The lack of an exception handler in the pear procedure means it throws the error back to its caller.

```
SQL> CREATE OR REPLACE PROCEDURE orange IS
2   BEGIN
3   pear();
4   END orange;
5   /
```

The call to the pear procedure on line 3 causes the pear procedure to throw an exception. That exception can't be handled because the orange procedure doesn't have any exception handlers for the error.

The apple procedure mimics the orange procedure. It only calls the orange procedure. Like the orange procedure, the apple procedure doesn't have any exception handlers, which means it re-throws any exception from the orange procedure to its calling scope program:

```
SQL> CREATE OR REPLACE PROCEDURE apple IS
2   BEGIN
3   orange();
4   END apple;
5   /
```

There's no surprise with the apple procedure. Like the preceding orange procedure, the apple procedure calls the orange procedure. The apple procedure re-throws the caught exception to its calling scope because it lacks an exception handler. The calling scope is the following anonymous block program:

```
SQL> BEGIN
2   apple();
3   EXCEPTION
4   WHEN OTHERS THEN
5   FOR i IN REVERSE 1..utl_call_stack.backtrace_depth LOOP
6   /* Check for an anonymous block. */
7   IF utl_call_stack.backtrace_unit(i) IS NULL THEN
8   /* utl_call_stack doesn't show an error, manually override. */
9   dbms_output.put_line(
10 'ORA-06512: at Anonymous Block, line '||
11 utl_call_stack.backtrace_line(i));
12 ELSE
13 /* utl_call_stack doesn't show an error, manually override. */
14 dbms_output.put_line(
15      'ORA-06512: at '||utl_call_stack.backtrace_unit(i)||
16      ', line '||utl_call_stack.backtrace_line(i));
17  END IF;
18
19  /* The backtrace and error depth are unrelated, and the depth of
20  calls can be and generally is higher than the depth of errors. */
21  IF i = utl_call_stack.error_depth THEN
22      dbms_output.put_line(
23      'ORA-'||LPAD(utl_call_stack.error_number(i),5,0)
24      ||' '||utl_call_stack.error_msg(i));
25  END IF;
26  END LOOP;
27  END;
28  /
```

Line 2 calls the apple procedure, which ultimately returns an exception. The anonymous block program does have an exception handler. The exception handler manages any exception by starting a decrementing loop on line 5 and ending on line 26. Line 7 checks to see if the backtrace_unit function returns a null value. It returns a null when the calling program is an anonymous block program and has the qualified name of a stored function or procedure.

Lines 10 and 15 place the traditional ORA-06512 error code before the program units that raise the exception because it's not captured by the utl_call_stack package. You only find the original thrown error in the error stack managed by the utl_call_stack package. This can be illustrated when you try to call for the exception at a backtrace depth rather than an error depth. For example, this program has a backtrace depth of 4 and an error depth of 1. That's why line 21 exists.

Line 21 checks whether the error depth is equal to the backtrace depth. If you removed the IF block on lines 21 and 25, the program would fail because it would make a call to a nonexistent error depth on line 23, like this:

```
23      'ORA-'||LPAD(utl_call_stack.error_number(i),5,0)
```

It would result in the following exception:

```
BEGIN
*
ERROR at line 1:
ORA-64610: bad depth indicator
ORA-06512: at "SYS.UTL_CALL_STACK", line 130
ORA-06512: at line 21
ORA-06502: PL/SQL: numeric or value error: character string buffer too small
```

Suffice it to say: you always need to differentiate between the backtrace depth and error depth to avoid errors like that. As a rule of thumb, the error depth is always less than the backtrace depth. This is a new feature, so it may evolve between releases.

Let's move back to analyzing the earlier program. Line 22 left-pads the error number with zeros to return a five-digit number because the function returns the number as an integer. Line 22 also pulls an 'ORA-' string in front of the left-padded error code and appends the error message after the error code.

## The foregoing program prints

```
ORA-06512: at VIDEO.PEAR, line 6
ORA-06512: at VIDEO.ORANGE, line 3
ORA-06512: at VIDEO.APPLE, line 3
ORA-06512: at Anonymous Block, line 2
ORA-06502: PL/SQL: numeric or value error: character string buffer too small
```

You can raise the same stack trace with a call to the format_error_backtrace function, which is found in the dbms_utility package. That means switching lines 22 through 24 with the following lines 22 and 23 would replace all the preceding logic for a stack trace:

```
SQL> DECLARE
  2   lv_length   NUMBER;
  3   lv_counter  NUMBER := 0;
  4   lv_begin    NUMBER := 1;
  5   lv_end      NUMBER;
  6   lv_index    NUMBER := 0;
  7   lv_trace    VARCHAR2(2000);
  8
  9   BEGIN
 10   apple;
 11
 12   EXCEPTION
 13   WHEN OTHERS THEN
 14   FOR I IN REVERSE 1..utl_call_stack.backtrace_depth LOOP
 15   /* The backtrace and error depth are unrelated, and the depth of
 16   calls can be and generally is higher than the depth of errors. */
 17   IF i = utl_call_stack.error_depth THEN
 18   /* Capture the stack trace. */
 19   lv_trace := dbms_utility.format_error_backtrace;
 20
 21   /* Count the number of line returns - ASCII 10s. */
 22   lv_length := REGEXP_COUNT(lv_trace,CHR(10),1);
 23
 24   /* Read through the stack to remove line returns. */
 25   WHILE (lv_counter < lv_length) LOOP
 26   /* Increment the counter at the top. */
 27   lv_counter := lv_counter + 1;
 28
 29   /* Get the next line return. */
 30   lv_end := REGEXP_INSTR(lv_trace,CHR(10),lv_begin,1);
 31   /* Cut out the first substring from the stack trace. */
 32   dbms_output.put_line(SUBSTR (lv_trace,lv_begin,lv_end - lv_begin));
```
