The following assigns a string literal to a local variable:

```
SQL> VARIABLE sv_reader VARCHAR2 (20)
SQL> SELECT 'Hello reader.' AS "Output"
  2  INTO :sv_reader
  3  FROM   dual;
```

It prints

Output
---------------
Hello reader.

While the right-to-left assignment differs from the routine, it does present you with a valuable option. It’s most frequently used when returning a single scalar value or set of columns in a single row from a SQL cursor. A SQL cursor is a PL/SQL structure that lets you access the result of a query row by row or as a bulk operation.

Dynamic assignments also have other behaviors that we need to manage in our programs. For example, suppose you attempt to assign a real number of 4.67 to a variable with a NUMBER data type, like this:

```
SQL> DECLARE
  2   lv_input  INTEGER;
  3  BEGIN
  4   lv_input := 4.67;
  5   dbms_output.put_line('['||lv_input||']');
  6  EXCEPTION
  7   WHEN OTHERS THEN
  8   dbms_output.put_line('['||SQLERRM||']');
  9  END;
 10  /
```

It doesn’t trigger an exception even though the value is equivalent to a DOUBLE, FLOAT, or NUMBER data type while the assignment target (left operand) variable’s data type is an INTEGER.

The program simply prints

Value is [5]

This happens because Oracle Database 12c and its predecessors implicitly cast the value between the two data types. The assignment on line 4 inherits the data type of the target variable on the left of the assignment, and because integers don’t have decimals, the assignment rounds the value up. This process is known as casting, and the value suffers a loss of precision when you cast from a decimal number to an integer. Oracle Database 12c would round down if we were to rewrite the program and assign a value of 4.49.

Oracle Database 12c performs many implicit casting operations. They fail to follow the common rule of programming: implicitly cast only when there is no loss of precision. This means you can assign a complex number like 4.67 to an integer and lose the .67 portion of the number.