
column that allows only two digits after the decimal point. Calculations with approximate values are approximate and subject to rounding error.

MySQL evaluates an expression using exact or approximate math according to the following rules:

- If any approximate value is present in the expression, it is evaluated as a floating-point (approximate) expression.
- For expressions containing only exact values that are all integers, evaluation uses BIGINT (64-bit) precision.
- For expressions containing only exact values but where one or more values have a fractional part, DECIMAL arithmetic is used with 65 digits of precision.
- If any string must be converted to a number to evaluate an expression, it is converted to a double-precision floating-point value. Consequently, the expression is approximate by the preceding rules.

## 3.1.12 Bit-Field Values

Bit-field values can be written as b'val' or 0bval, where val consists of one or more binary digits (0 or 1). For example, b'1001' and 0b1001 represent 9 decimal. These bit-value notations coincide with the introduction of the BIT data type in MySQL 5.0.3, but bit-field values can be used more generally in other contexts.

A BIT value in a result set displays as a binary string, which may not print well. To convert it to an integer, add zero or use CAST():

```
mysql> SELECT b'1001' + 0, CAST(b'1001' AS UNSIGNED);
+---------------------------------+---------------------------------+
| b'1001' + 0                     | CAST(b'1001' AS UNSIGNED)       |
+---------------------------------+---------------------------------+
| 9                               | 9                               |
+---------------------------------+---------------------------------+
```

## 3.1.2 String Values

Strings are values such as 'Madison, Wisconsin', 'patient shows improvement', or even '12345' (which looks like a number, but isn't). Usually, you can use either single or double quotes to surround a string value, but there are two reasons to prefer single quotes:

- The SQL standard specifies single quotes, so statements that use single-quoted strings are more portable to other database engines.
- If the ANSI_QUOTES SQL mode is enabled, MySQL treats the double quote as an identifier-quoting character, not as a string-quoting character. This means that a double-quoted value must refer to something like a database or table name. Consider the following statement:

```
SELECT "last_name" from president;
```

With ANSI_QUOTES disabled, the statement selects the literal string "last_name" once for each row in the president table. With ANSI_QUOTES enabled, the statement selects the values of the last_name column from the table.

For the examples following that use the double quote as a string quoting character, assume that ANSI_QUOTES mode is not enabled.

MySQL recognizes several escape sequences within strings that indicate special characters, as shown in Table 3.1. Each sequence begins with a backslash character (\) to signify a temporary escape from the usual rules for character interpretation. Note that a NULL byte is not the same as the SQL NULL value; NULL is a zero-valued byte, whereas NULL in SQL specifies the absence of a value.

**Table 3.1 String Escape Sequences**

| Sequence | Meaning |
| :--- | :--- |
| \0 | NULL (zero-valued byte) |
| \' | Single quote |
| \" | Double quote |
| \b | Backspace |
| \n | Newline (linefeed) |
| \r | Carriage return |
| \t | Tab |
| \\ | Single backslash |
| \% | % |
| \Z | Control-Z (Windows EOF character) |

The escape sequences shown in the table are case sensitive, and any character not listed in the table is interpreted as itself if preceded by a backslash. For example, \t is a tab, but \T is an ordinary "T" character.

Table 3.1 shows that you can escape single or double quotes using backslash sequences, but you actually have several options for including quote characters within string values:

- Double the quote character if the string itself is quoted using the same character:
  - 'I can't'
  - "He said, "I told you so.""
- Quote the string with the other quote character. In this case, you do not double the quote characters within the string:
  - 'I can't'
  - "He said, 'I told you so.'"
- Escape the quote character with a backslash; this works regardless of the quote characters used to quote the string:

```
'I can't'
"I can't"
'He said, \"I told you so.\"'
"He said, \"I told you so.\""
```

To turn off the special meaning of backslash and treat it as an ordinary character, enable the NO_BACKSLASH_ESCAPES SQL mode.

As an alternative to using quotes for writing string values, you can use two forms of hexadecimal notation. String values may be specified using the standard SQL notation X'val', where val consists of pairs of hexadecimal digits ('0' through '9' and 'A' through 'F'). For example, X'0a' is 10 decimal, and X'ffff' is 65535 decimal. The leading 'x' and the nondelimiter hex digits ('a' through 'f') can be specified in uppercase or lowercase:

```
mysql> SELECT X'4A', x'4a';
+--------+--------+
| X'4A'  | x'4a'  |
+--------+--------+
| J      | J      |
+--------+--------+
```

In string contexts, pairs of hexadecimal digits are interpreted as 8-bit numeric byte values in the range from 0 to 255, and the result is used as a string. In numeric contexts, a hexadecimal constant is treated as a number. The following statement illustrates the interpretation of a hex constant in each type of context:

```
mysql> SELECT X'61626364', X'61626364'+0;
+---------------+----------------+
| X'61626364' | X'61626364'+0 |
+---------------+----------------+
| abcd        | 1633837924     |
+---------------+----------------+
```

Hexadecimal values also may be written using 0x followed by one or more hexadecimal digits. The leading 0x is case sensitive. 0x0a and 0x0A are legal hexadecimal values, but 0X0a and 0X0A are not.

As with X'val' notation, 0x values are interpreted as strings, but may be used as numbers in numeric contexts:

```
mysql> SELECT 0x61626364, 0x61626364+0;
+---------------+----------------+
| 0x61626364    | 0x61626364+0   |
+---------------+----------------+
| abcd          | 1633837924     |
+---------------+----------------+
```

X'val' notation requires an even number of digits. A value such as X'a' is illegal. If a hexadecimal value written using 0x notation has an odd number of hex digits, MySQL treats it as though the value has a leading zero. For example, 0xa is treated as 0x0a.

### 3.1.2.1 Types of Strings and Character Set Support

String values fall into two general categories, binary and non-binary:

- A binary string is a sequence of bytes. These bytes are interpreted without respect to any concept of character set. A binary string has no specific comparison or sorting properties. Comparisons are done byte by byte based on numeric byte values; all bytes are significant, including trailing spaces.
- A non-binary string is a sequence of characters. It is associated with a character set, which determines the allowable characters that may be used and how MySQL interprets the string contents. Character strings have one or more collating (sorting) orders. The particular collation used for a string determines the ordering of characters in the character set, which affects comparison operations. The default character set and collation are latin1 and latin1_swedish_ci.

Trailing spaces in non-binary strings are not significant in comparisons, except that for the TEXT types, index-based comparisons are padded at the end with spaces and a duplicate-key error occurs if you attempt to insert into a unique-valued TEXT index a value that is different from an existing value only in the number of trailing spaces.

Character units vary in their storage requirements. A single-byte character set such as latin1 uses one byte per character, but there also are multi-byte character sets in which some or all characters require more than one byte. For example, the Unicode character sets available in MySQL are multi-byte. ucs2 is a double-byte character set in which each character requires two bytes, utf8 is a variable-length multi-byte character set with characters that take from one to three bytes. (As of MySQL 6.0.4, utf8 characters can require up to four bytes.)

To find out which character sets and collations are available in your server, use these two statements:

```
mysql> SHOW CHARACTER SET;
```

| Charset | Description | Default collation | Maxlen |
|---|---|---|---|
| big5 | Big5 Traditional Chinese | big5_chinese_ci | 2 |
| dec8 | DEC West European | dec8_swedish_ci | 1 |
| cp850 | DOS West European | cp850_general_ci | 1 |
| hp8 | HP West European | hp8_english_ci | 1 |
| koi8r | KOI8-R Relcom Russian | koi8r_general_ci | 1 |
| latin1 | cp1252 West European | latin1_swedish_ci | 1 |
| ... | ... | ... | ... |
| utf8 | UTF-8 Unicode | utf8_general_ci | 3 |
