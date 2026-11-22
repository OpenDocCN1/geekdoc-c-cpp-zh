The square brackets highlight the padded white space. While the procedure DBMS_OUTPUT .PUT_LINE removes leading white space, it does not remove trailing white space.

# RTRIM Function

The RTRIM function lets you remove a set of characters from the end of a string. The prototype is

```
RTRIM(base_string, set_of_values)
```

The RTRIM function imposes a limit on what is trimmed from a string. The set of values must contain all values from the end of the string to where you want to pare it. If any character in that stream is missing, the trimming stops at that point.

The following demonstrates the RTRIM function:

```
SQL> DECLARE
2    comment VARCHAR2(12) := 'Wowie Howie!';
3    BEGIN
4      dbms_output.put_line('[' || RTRIM(comment,' Howie!') || ']');
5    END;
6    /
```

The example contains all the characters to remove the first word, but the characters “owie” are found twice in the string. Also, there is no intervening character not found in the set. Therefore, this function pares more than what you might expect, printing

```
[W]
```

This has shown you how to trim the trailing part of a string. It has also showed you that one character can be removed multiple times, provided there is no intervening character that is not found in the set of values.

You can also trim the left side of a string with the LTRIM function, covered earlier in this appendix. Trimming characters more than once also applies to the LTRIM function.

# UPPER Function

The UPPER function lets you demote a string to match a lowercase string literal. There is also NLS_UPPER for Unicode strings. This is convenient when you don’t know the case of stored data.

The following demonstrates the UPPER function:

```
SQL> DECLARE
2    text VARCHAR2(12) := 'Hello World!';
3    BEGIN
4      dbms_output.put_line(UPPER(text));
5    END;
6    /
```

It prints

```
HELLO WORLD!
```

This function and the LOWER function let you easily enter and match string literals against values of unknown case in database columns. There is no processing difference between promoting strings to uppercase and demoting them to lowercase. You should pick one and use it consistently.