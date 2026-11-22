```
SQL> DECLARE
  2    output      VARCHAR2(10) := 'owie';
  3    whitespace  VARCHAR2(1)  := ' ';
  4   BEGIN
  5    dbms_output.put_line('[' || LPAD(output,10,whitespace) || ']');
  6   END;
  7   /
```

It prints

```
[ Wowie]
```

The square brackets ensure that padded white space prints, because the procedure DBMS_OUTPUT.PUT_LINE normally removes leading white space. Other characters are not impacted by the paring of strings before printing them.

# LTRIM Function

The LTRIM function lets you remove a set of characters from the beginning of a string. The prototype is

```
LTRIM(base_string, set_of_values)
```

The LTRIM function imposes a limit on what is trimmed from a string. The set of values must contain all values from the beginning of the string to where you want to pare it. If any character in that stream is missing, the trimming stops at that point.

The following demonstrates the LTRIM function:

```
SQL> DECLARE
  2    comment  VARCHAR2(12) := 'Wowie Howie!';
  3    BEGIN
  4    dbms_output.put_line('[' || LTRIM(comment, ' eiwoW') || ']');
  5    END;
  6   /
```

The example contains all the characters to remove the first word plus an extra o. However, it cannot remove the second o because the H is not found in the set. So it removes only the first word and white space, printing

```
[Howie!]
```

A second o in the set of values is unnecessary because the function trims all instances of any character in the set, provided there is no intervening character that is not found in the set (such as H in this example).

This has shown you how to trim the leading part of a string. You can also trim the right side of a string with the RTRIM function, covered later in this appendix.

# REPLACE Function

The REPLACE function lets you search and replace a substring in any CHAR, VARCHAR2, NCHAR, NVARCHAR2, CLOB, or NCLOB string. It returns the modified string. The prototype is

```
REPLACE(base_string, search_string, replace_string)
```