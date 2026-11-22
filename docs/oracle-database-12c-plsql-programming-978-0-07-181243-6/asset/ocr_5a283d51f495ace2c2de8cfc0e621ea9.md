PLS-00103: Encountered the symbol "=" when expecting one of the following:
:= . ( @ % ;
The symbol ":=" was inserted before "=" to continue.

The error message points to the incorrect use of a comparison operator. This is an easy type of error message to read and understand.

You receive a less obvious error message when you trigger an error in the declaration block. The following example tries to assign a two-character string to a one-character variable in the declaration block:

```
SQL> DECLARE
  2  lv_a CHAR := 'AB';
  3  BEGIN
  4  dbms_output.put_line ('||lv_a||');
  5  END;
  6  /
```

The program raises the following error message, which would provide very little information if you were trying to apply the previously discussed rules:

```
DECLARE
*
ERROR at line 1:
ORA-06502: PL/SQL: numeric or value error: character string buffer too small
ORA-06512: at line 2
```

The error points to line 1. Unlike the earlier errors, this does not point to a problem before the DECLARE statement. It tells you that the error occurs in the declaration block. The statement following the ERROR at line 1 message describes the problem, and the following line tells you the line number where it occurs.

It's important to note that the last line is actually the first error written to the exception stack. The ORA-06512 error on the last line of the error message points to the line number where the problem occurs. The next line put in the stack describes the problem. The third message says the problem occurs in the declaration block.

The error occurs when the program tries to assign a string literal 'AB' into a single-character-sized variable. The error occurs after parsing the program when it attempts to bind any string and numeric literal values to variables.

# Runtime Errors

Runtime errors can happen in declaration, execution, and exception PL/SQL blocks. The easiest to catch and handle are those errors thrown from an execution block because they are caught first by any local exception block and next by any containing block. On the other hand, only an external exception block can catch errors thrown from declaration or exception blocks.

Exception blocks contain WHEN blocks, which catch specific errors or general errors. The prototype for the WHEN block is

```
WHEN [predefined_exception | user_defined_exception | OTHERS] THEN
[RETURN | EXIT ];
```