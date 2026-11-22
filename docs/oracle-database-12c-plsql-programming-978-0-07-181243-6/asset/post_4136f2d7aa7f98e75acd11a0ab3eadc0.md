
All of the LENGTH function variations work the same way: they take a string and calculate its length as a return value.

The following demonstrates the LENGTH variation of the functions:

```sql
SQL> DECLARE
 2   text VARCHAR2(12) := 'Hello World!';
 3  BEGIN
 4   dbms_output.put_line('Length ['||LENGTH(text)||']');
 5  END;
 6  /
```

It prints

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_932_0.png)

The LENGTH functions are useful when you want to parse strings into substrings. You should probably stick to using LENGTH or LENGTHC when writing production code, and you should avoid LENGTHB because it counts only the number of bytes.

## LOWER Function

The LOWER function lets you demote a string to match a lowercase string literal. There is also NLS_LOWER for Unicode strings. This is convenient when you don't know the case of stored data.

The following demonstrates the LOWER function:

```sql
SQL> DECLARE
 2   text VARCHAR2(12) := 'Hello World!';
 3  BEGIN
 4   dbms_output.put_line(LOWER(text));
 5  END;
 6  /
```

It prints

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_932_1.png)

This function and the UPPER function let you easily enter and match string literals against values of unknown case in database columns. There is no processing difference between demoting strings to lowercase and promoting strings to uppercase. You should pick one and use it consistently.

## LPAD Function

The LPAD function lets you add a character one or more times at the beginning of a string. The prototype is

```
LPAD(output_string, output_length, padding_character)
```

The following demonstrates how you left-pad a string. The output_length sets the new length of the string and pads copies of the padding_character until the string reaches the new length. The number of padding characters is equal to the output_length minus the number of characters in the beginning output_string.

```sql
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

The square brackets ensure that padded white space prints, because the procedure DBMS_OUTPUT.PUT_LINE normally removes leading white space. Other characters are not impacted by the padding of strings before printing them.

## LTRIM Function

The LTRIM function lets you remove a set of characters from the beginning of a string. The prototype is

```
LTRIM(base_string, set_of_values)
```

The LTRIM function imposes a limit on what is trimmed from a string. The set of values must contain all values from the beginning of the string to where you want to pare it. If any character in that stream is missing, the trimming stops at that point.

The following demonstrates the LTRIM function:

```sql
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

## REPLACE Function

The REPLACE function lets you search and replace a substring in any CHAR, VARCHAR2, NCHAR, NVARCHAR2, CLOB, or NCLOB string. It returns the modified string. The prototype is

```
REPLACE(base_string, search_string, replace_string)
```

The following demonstrates how to use the function:

```sql
SQL> DECLARE
  2   base_string   VARCHAR2(40) := 'The Republican President said ...';
  3   search_string  VARCHAR2(40) := 'Republican';
  4   replace_string VARCHAR2(40) := 'Democratic';
  5  BEGIN
  6   dbms_output.put_line(
  7    REPLACE(base_string,search_string,replace_string));
  8  END;
  9  /
```

It prints

The Democratic President said ...

The word "Democratic" has been substituted for the word "Republican." You should ensure that you're using uniform character sets for all actual parameters, because the REPLACE function is sensitive to character set.

## REVERSE Function

The REVERSE function lets you reverse a string literal, like

```sql
SQL> COLUMN reverse FORMAT A10
SQL> SELECT REVERSE('String') AS "Reverse" FROM dual;
```

It returns

| Reverse |
|---------|
| gnirts |

This is a handy function when you want to reverse a string because it avoids looping through the string and reordering it.

## RPAD Function

Like the LPAD function, the RPAD function lets you add a character one or more times to a string. The difference is that RPAD adds the characters to the end of the string. The prototype is

```
RPAD(output_string, output_length, padding_character)
```

The following demonstrates right-padding a string:

```sql
SQL> DECLARE
  2   output      VARCHAR2(10) := 'Wowie';
  3   whitespace  VARCHAR2(1) := ' ';
  4  BEGIN
  5   dbms_output.put_line('[' || RPAD(output,10,whitespace) || ']');
  6  END;
  7  /
```

It prints

[Wowie ]

The square brackets highlight the padded white space. While the procedure DBMS_OUTPUT.PUT_LINE removes leading white space, it does not remove trailing white space.

## RTRIM Function

The RTRIM function lets you remove a set of characters from the end of a string. The prototype is

```
RTRIM(base_string, set_of_values)
```

The RTRIM function imposes a limit on what is trimmed from a string. The set of values must contain all values from the end of the string to where you want to pare it. If any character in that stream is missing, the trimming stops at that point.

The following demonstrates the RTRIM function:

```sql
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

## UPPER Function

The UPPER function lets you demote a string to match a lowercase string literal. There is also NLS_UPPER for Unicode strings. This is convenient when you don’t know the case of stored data.

The following demonstrates the UPPER function:

```sql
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

## Data Type Conversion Functions

Data type conversion is simply casting, which is the process of taking a variable defined as one data type and changing it to another data type. Implicit casting makes the change for you automatically but only works when the rules are simple and well understood. Explicit casting lets you instruct the programming language how to assign one data type to another when the programming language has no rule that applies to how the data type can be converted implicitly, or without formal programming instructions.

Data type conversion is often done implicitly in PL/SQL. Unlike other strongly typed programming languages, PL/SQL does implicit conversions even when there is a potential loss of precision. For example, you can assign a complex number in a NUMBER data type to a SIMPLE_INTEGER data type and lose any values to the right of the decimal point. Chapter 2 provides an example of this type of implicit conversion.

The data type conversion functions are useful when you want to make a conversion that requires you to provide instructions. You have to manually convert strings to dates when strings don’t adhere to default format mask conventions. Likewise, some specialized types require you to take specific actions before you can convert data.

The examples that follow focus on demonstrating how to use these functions. You’ll notice that there are no conversions between user-defined object types and standard types. You should include conversion methods in your object type definitions.

### CAST Function

The CAST function is very useful because it converts built-in data types to another built-in data type, or converts collection-typed variables to another collection-typed variable. The CAST function does have some limits; for instance, it uses only the default date conversion format mask, as discussed in Chapter 3. Unlike most functions, CAST works with all but the LONG, LONG RAW, ROWID, and UROWID built-in data types. CAST also limits how it casts data from BLOB and CLOB types into a RAW data type because it relies on an implicit database behavior. You raise an exception when CAST tries to convert a large object into a RAW type when it is too large to fit inside a RAW data type.

There are two prototypes: one for scalar built-in variables and another for collections. The scalar variable built-in prototype is

```
CAST(type1_variable_name AS type2_variable_name)
```

and the collection prototype is

```
CAST(MULTISET(subquery) AS collection_type_variable_name)
```

The following program shows how to cast a date to a string:

```sql
SQL> DECLARE
  2   source DATE := TO_DATE('30-SEP-07');
  3   target VARCHAR2(24);
  4   BEGIN
  5   target := CAST(source AS VARCHAR2);
  6   dbms_output.put_line(target);
  7   END;
  8   /
