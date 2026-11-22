![](bbox=[0.12, 0.125, 0.88, 0.51])

FIGURE 7-1. Exception scope and routing

The following program should print a Hello World message, but it fails to compile because it is missing the statement terminator on line 2:

```
SQL> BEGIN
  2   dbms_output.put_line('Hello World.')
  3   END;
  4  /
```

This raises the following error message:

```
END;
*
ERROR at line 3:
ORA-06550: line 3, column 1:
PLS-00103: Encountered the symbol "END" when expecting one of the following:
:= . ( % ;
The symbol ";" was substituted for "END" to continue.
```

This error message may look undecipherable, but it is actually quite informative when you know how to read it. The first line of the error message provides either the line where the error occurred or the line after the error. The second line places an asterisk immediately below the error