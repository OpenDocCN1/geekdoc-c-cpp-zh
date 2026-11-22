
## Modulo Arithmetic

Modulo arithmetic is a system of integer math. It is designed on the principle that numbers wrap around, like a clock. An example is how 60 seconds becomes a minute, and then the seconds reset to 0. It comes from the work of Carl Friedrich Gauss and was first published in 1801.

The example does a bit of casting to demonstrate clock arithmetic by leveraging the system clock function, SYSDATE:

```
SQL> DECLARE
2    c_time INTEGER;
3    e_time INTEGER;
4    n_time INTEGER;
5    s_time INTEGER;
6  BEGIN
7    /*
8    /* Use the MOD function. */
9    s_time := MOD(TO_NUMBER(TO_CHAR(SYSDATE, 'SS')), 60);
10   IF c_time IS NULL THEN
11     c_time := s_time;
12     e_time := s_time - 1;
13     n_time := s_time;
14     dbms_output.put_line(
15       '['||TO_CHAR(SYSDATE, 'MI:SS')||']'||'['||e_time||']');
16   ELSE
17     n_time := s_time;
18     IF n_time <> c_time THEN
19       dbms_output.put_line(
20         '['||TO_CHAR(SYSDATE, 'MI:SS')||']'||'['||n_time||']');
21       c_time := n_time;
22     END IF;
23   END IF;
24   IF e_time = e_time THEN
25     EXIT;
26   END IF;
27   END LOOP;
28 END;
29 /
```

This prints 59 values. It starts with the current time and ends 59 seconds later with the 24-hour clock value and modulo integer result. The following displays the rows immediately before and after the wrapping between minutes:

- [53:58] [58]
- [53:59] [59]
- [54:00] [0]
- [54:01] [1]
- [54:02] [2]

Modulo arithmetic lets you time events to the minute or hour with a divisor of 60. You can time events to the half-minute by using a divisor of 30, or quarter-minute by using a divisor of 15. As you explore your application needs, it is likely that you'll have several occasions to use the MOD function.

## POWER Function

The POWER function doubles for the exponential operator, **...**. It is really your preference whether you use the POWER function or the exponential operator, but you should pick one and stick with it. There's power in writing code consistently. The prototype of the POWER function is

```
POWER(base_number, exponent)
```

The following demonstrates cubing a number:

```
SQL> DECLARE
 2   n NUMBER := 3;
 3   m NUMBER := 3;
 4
 5   BEGIN
 6     dbms_output.put_line('Cube of [' || n || '] is [' || POWER(n,m) || ']');
 7   END;
 /
```

This prints

Cube of [3] is [27]

While the math libraries work well when you square or cube numbers, they do produce rounding errors when calculating cube roots, like the following:

```
SQL> DECLARE
 2   n NUMBER := 27;
 3   m NUMBER := 1/3;
 4
 5   BEGIN
 6     dbms_output.put_line('Cube of [' || n || '] is [' || POWER(n,m) || ']');
 7   END;
 /
```

This prints

Cube root of [27] is [2.99999999999999999999999999999999999998]

While it should print 3, it doesn't. The math error is not generally significant because you can use the ROUND function to get the whole number cube root, like

```
ROUND(POWER(n,m), 0)
```

You get 3 when you change the data types from NUMBER to BINARY_DOUBLE because the latter uses the server's local math libraries. The same program written with a BINARY_DOUBLE data type prints

Cube root of [2.7E+001] is [3.0E+00]

You should consider using data types tied to the server math libraries when the data types are scientific in nature, like finding cube roots.

## REMAINDER Function

The REMAINDER function lets you find the remainder of a division operation, like the MOD function. It returns a 0 when there is no remainder and returns the integer of any remainder when one exists. The prototype is

```
REMAINDER (dividend, divisor)
```

The REMAINDER function behaves differently depending on whether the dividend and divisor are NUMBER data types or data types linked to the local math libraries, like BINARY_FLOAT and BINARY_DOUBLE. More or less, the results are slightly more meaningful with BINARY_FLOAT and BINARY_DOUBLE because you get a NaN (not a number) when the divisor is 0. You get a numeric or value error (PLS-06502) when the actual parameters are NUMBER data types. You can use it as follows:

```
SQL> DECLARE
 2   n NUMBER := 16;
 3   m NUMBER := 3;
 4
 5   BEGIN
 6     dbms_output.put_line('Remainder ['||REMAINDER(n,m)||']');
 7   END;
 8   /
```

It prints

Remainder [1]

The difference between the REMAINDER and MOD functions can best be shown by using a real number as the divisor. This program uses both functions:

```
SQL> DECLARE
 2   n NUMBER := 16;
 3   m NUMBER := 3.24;
 4
 5   BEGIN
 6     dbms_output.put_line('Remainder ['||REMAINDER(n,m)||']');
 7     dbms_output.put_line('Remainder ['||MOD(n,m)||']');
 8   END;
 9   /
```

There are two perspectives on this problem. One divides the dividend by the divisor and returns either a positive integer as the remainder or 0. This works when the dividend and divisor are positive integers. The MOD function uses this method; when the divisor is 3.24 and the dividend is 4, there are four whole 3.24 values, or 12.96, in 16. The divisor minus the dividend times 4 yields a remainder of 3.04.

The other perspective approximates the least remainder of the division. This means that when the remainder is greater than half the dividend, it looks for the next whole division value. The remainder in this case is the difference between what the number is and what the next higher number would be without a remainder. The REMAINDER function uses the same divisor but finds the closest possible result, or the world as it should be. From this perspective, there should be five whole 3.24 values, or 16.2, in the dividend, which leaves a remainder of -0.2.

More likely than not, you'll use MOD more frequently than REMAINDER because application programming deals with reality. In rare cases, the other fits. You know why the REMAINDER function works the way it does.

## ROUND Function

The ROUND function has two roles. One works with dates and the other, described here, works with numbers. (For completeness, this definition also appears in the “Date-Time Functions” section.) The ROUND function lets you round a number to a whole number or a decimal equivalent. The following rounds 2.5 to a whole number:

```
SQL> SELECT ROUND(2.5, 0) FROM dual;
```

You should note that the ROUND function rounds up at 2.5 and rounds down with anything less than 2.5. The ROUND function is important when preparing reports, especially financial reports.

It's very useful when using Oracle's math libraries because some functions return incorrect values, like the POWER function (see its description a bit earlier in this appendix).

## Error Reporting Functions

The error reporting functions only work in the exception block of PL/SQL program units. The SQLCODE function returns the code number for the error, like ORA-01422. The SQLERRM function returns the error code and a brief message. The messages are defined by language, and you should note that in some earlier Oracle Database releases, some language translations have had incomplete message files.

Chapter 7 covers exception handling and contains additional examples that you may find useful. These two sections summarize the utility of the SQLCODE and SQLERRM functions.

## SQLCODE Function

The SQLCODE function returns the Oracle error number for standard exceptions and a 1 for user-defined exceptions. You can also raise a user-defined error and exception message by calling the RAISE_APPLICATION_ERROR function. This section demonstrates all three approaches.

The following program generates a standard exception:

```
SQL> DECLARE
   2   a NUMBER;
   3   b CHAR := 'A';
   4   BEGIN
   5     a := b;
   6   EXCEPTION
   7     WHEN others THEN
   8       dbms_output.put_line('SQLERRM ['||SQLERRM||']');
   9   END;
  10  /
```

It prints the following to console:

```
SQLERRM [ORA-06502: PL/SQL: numeric or value error: character to number ...
```

The next program generates a user-defined exception number:

```
SQL> DECLARE
 2   e EXCEPTION;
 3  BEGIN
 4   RAISE e;
 5  EXCEPTION
 6   WHEN others THEN
 7   dbms_output.put_line('SQLCODE ['||SQLCODE||']');
 8  END;
 9  /
```

It generates the following because user-defined exceptions always return 1:

```
SQLCODE [1]
```

The RAISE_APPLICATION_ERROR function lets you define a user exception number and exception. The SQLCODE value works for user-defined exceptions exactly as it does for standard exceptions.

## SQLERRM Function

The SQLERRM function mirrors the behaviors of the SQLCODE function with the exception of the value returned. SQLERRM returns the error code and a default message. The message files are read from a generic message file in the $ORACLE_HOME/rdbms/msg directory. The message files are found in the oraus.msg file for American English exceptions. They are language-specific files when you install Oracle in a different language. You can also evaluate error messages in Linux or Unix by using the orerr utility.

You execute the err utility by providing the three-character error type and five-number error message, like

```
# orerr ora 01422
```

The orerr utility treats the three-character error type string as case insensitive. Unfortunately, it isn't available on the Windows operating system port of the database.

The SQLERRM function works the same for standard exceptions and user-defined exceptions. It reads the message file. The next program demonstrates raising a user-defined exception:

```
SQL> DECLARE
 2   e EXCEPTION;
 3  BEGIN
 4   RAISE e;
 5  EXCEPTION
 6   WHEN others THEN
 7   dbms_output.put_line('SQLERRM ['||SQLERRM||']');
 8  END;
 9  /
```

This program generates the following:

```
SQLERRM [User-Defined Exception]
```
