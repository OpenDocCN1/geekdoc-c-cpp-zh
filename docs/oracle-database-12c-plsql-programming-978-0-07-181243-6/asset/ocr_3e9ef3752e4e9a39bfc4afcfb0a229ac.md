Oracle Database 12c provides a number of built-in functions for working with character strings, dates, and numbers. It also provides you with data type conversion functions.

This appendix covers these functions as well as SQL built-in functions that Oracle Database 12c provides for object reference and error management. Last, it includes a miscellaneous section that covers additional built-in functions that initialize large objects, perform advanced comparisons, and audit system environment variables.

Alphabetically indexed, the built-in functions are organized by type. Only a subset of all functions is listed in this appendix. These should be the more frequently used functions in your programs. Small example programs demonstrate how to use the built-in functions in PL/SQL.

+   - Character functions
+   - Data type conversion functions
+   - Date-time conversion functions
+   - Collection management functions
+   - Collection set operators
+   - Number functions
+   - Error handling functions
+   - Miscellaneous functions

The built-in functions are a library of utilities to help you solve problems. They are often an underutilized resource for many developers.

# Character Functions

Character functions actually cover characters and strings. They are extremely useful when you want to concatenate, parse, replace, or sort characters and strings. Appendix E covers the regular expression functions that are also mentioned briefly in some of these descriptions.

# ASCII Function

The ASCII function returns an ASCII encoding number for a character. The following sample evaluates the first character of the string:

```
SQL> DECLARE
  2   text VARCHAR2(10) := 'Hello';
  3   BEGIN
  4   IF ASCII(SUBSTR(text,1,1)) = 72 THEN
  5   dbms_output.put_line('The first character of the string is [H].');
  6   END IF;
  7   END;
  8   /
```

The ASCII-encoded English alphabet starts with an uppercase A, which has an ASCII value of 65. The lowercase letter a has a value of 97. Therefore, the uppercase H has a value of 72 as the eighth letter in the encoding sequence. The program prints

The first character of the string is [H].