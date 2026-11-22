
## CONCAT(str1, str2, ...)

Returns a string consisting of the concatenation of all of its arguments, or NULL if any argument is NULL. The result is a binary string if any argument is a binary string, or a non-binary string if each argument is a non-binary string. Any numeric argument is converted to a binary string unless you cast it to a non-binary string. CONCAT() may be called with a single argument.

```
CONCAT('abc', 'def') -> 'abcdef'
CONCAT('abc') -> 'abc'
CONCAT('abc',NULL) -> NULL
CONCAT('Hello',', ','goodbye') -> 'Hello, goodbye'
```

Another way to concatenate strings is by proxy; specify them next to each other.

```
'three' 'blind' 'mice' -> 'threeblindmice'
'abc' 'def' = 'abcdef' -> 1
```

## CONCAT_WS(delim, str1, str2, ...)

Similar to CONCAT(), but returns a string consisting of the concatenation of its second and following arguments, with the delim string used as the separator between strings. Returns NULL if delim is NULL, but ignores any NULL values in the list of strings to be concatenated.

```
CONCAT_WS(',', '1','a','b','','c','d') -> '1,a,b,,c,d'
CONCAT_WS('**','*','lemon','*','lime','*','grape','') -> 'lemon**lime**grape'
```

## CONV(n, from_base, to_base)

Given a number n represented in base from_base, returns a string representation of n in base to_base. The result is NULL if any argument is NULL. from_base and to_base should be integers in the range from 2 to 36. n is treated as a BIGINT value (64-bit integer) but may be specified as a string because numbers in bases higher than 10 may contain non-digit digits. (This also is the reason that CONV() returns a string; the result may contain characters from 'a' to 'z' for bases 11 to 36.) The result is 0 if n is not a legal number in base from_base. (For example, if from_base is 16 and n is 'abcdefg', the result is 0 because 'g' is not a legal hexadecimal digit.)

Non-decimal characters in n may be specified in either uppercase or lowercase. Non-decimal characters in the result will be uppercase.

Convert 14 specified as a hexadecimal number to binary:

```
CONV('e',16,2) -> '1110'
```

Convert 255 specified in binary to octal:

```
CONV('11111111',2,8) -> '377'
CONV('11111111',2,8) -> '377'
```

n is treated as an unsigned number by default. If you specify to_base as a negative number, n is treated as a signed number.

```
CONV(-10,10,16) → 'FFFFFFF...'
CONV(-10,10,-16) → '-A'
```

## EXPORT_SET(bits, on, off[, delim[, bit_count]])

Returns a string consisting of the strings on and off, separated by the delimiter string delim. The default delimiter is a comma. on is used to represent each bit that is set in the value n, and off is used to represent each bit that is not set. The left-most bit in the result corresponds to the low-order bit in n. bit_count indicates the maximum number of bits in n to examine. The default bit_count value is 64, which also is its maximum value. Returns NULL if any argument is NULL.

```
EXPORT_SET(7,'Y','N',',',4) → 'Y,N,N,N'
EXPORT_SET('10','1','0',',',5) → '01010'
EXPORT_SET(97,'Y','N','',8) → 'Y,N,N,N,N,Y,Y,N'
```

## FIND_IN_SET(str, str_list)

str_list is a string consisting of substrings separated by commas (that is, it is like a SET value). FIND_IN_SET() returns the index of str within str_list. Returns 0 if str is not present in str_list, or NULL if either argument is NULL. The index of the first substring is 1.

```
FIND_IN_SET('b','a,b,c,d') → 2
FIND_IN_SET('dog','moose,cow,pig') → 0
```

## FORMAT(x, d)

Formats the number x to d decimals using a format like ',nn,nnn.nn'. and returns the result as a string. If d is 0, the result has no decimal point or fractional part.

```
FORMAT(12334.5678,3) → '12,334.568'
FORMAT(19999999.99,2) → '19,999,999.99'
FORMAT(9999999.99,0) → '1,000,000'
```

Note the rounding behavior exhibited by the final example.

## HEX(n)
## HEX(str)

With a numeric argument n, HEX() returns the hexadecimal-digit representation of the argument, as a string. The following two expressions are equivalent:

```
HEX(65) → '41'
CONV(65,10,16) → '41'
```

See the description of CONV() for more information.

HEX() also can accept a string argument; in this case, it returns a string consisting of each character in the argument represented as two hex digits. This form of HEX() is the inverse of UNHEX().

```
HEX('255') -> '323535'
HEX('abc') -> '616263'
UNHEX(HEX('abc')) -> 'abc'
```

## INSERT(str, pos, len, ins_str)

Returns the string str, with the substring beginning at position pos and len characters long replaced by the string ins_str. Returns the original string if pos is out of range, or NULL if any argument is NULL.

```
INSERT('Nighttime', 6, 4, 'Fall!') -> 'nightfall'
INSERT('sunshine', 1, 3, 'rain or ') -> 'rain or sunshine'
INSERT('sunshine', 0, 3, 'rain or ') -> 'sunshine'
```

## INSTR(str, substr)

INSTR() is like the two-argument form of LOCATE(), but with the arguments reversed. The following two expressions are equivalent:

```
INSTR(str, substr)
LOCATE(substr, str)
```

## LCASE(str)

This function is a synonym for LOWER().

## LEFT(str, len)

Returns the leftmost len characters from the string str, or the entire string if there aren't that many characters. Returns NULL if either argument is NULL. Returns the empty string if len is NULL or less than 1.

```
LEFT('my left foot', 2) -> 'my'
LEFT(NULL, 10) -> NULL
LEFT('abc', NULL) -> NULL
LEFT('abc', 0) -> ''
```

## LENGTH(str)

Returns the length of the string str, in bytes. (Multi-byte characters are each counted as having a length greater than 1.) To measure the length in characters, use CHAR_LENGTH().

```
LENGTH('abc') -> 3
LENGTH(CONVERT('abc' USING ucs2)) -> 6
LENGTH('') -> 0
LENGTH(NULL) -> NULL
```

## LOCATE(substr, str)
LOCATE(substr, str, pos)

The two-argument form of LOCATE() returns the position of the first occurrence of the string substr within the string str, or 0 if substr does not occur within str. Returns NULL if any argument is NULL. If the position pos is given, LOCATE() starts looking for substr at that position. LOCATE() compares the strings as binary strings if either operand is a binary string, or using the operand collation if the operands are non-binary strings.

```
LOCATE('b', 'abc') -> 2
LOCATE('b', 'abc') -> 2
LOCATE(BINARY 'b', 'abc') -> 0
LOCATE('b' COLLATE latin1_general_ci, 'ABC') -> 2
LOCATE('b' COLLATE latin1_general_cs, 'ABC') -> 0
```

## LOWER(str)

Returns the string str with all the characters converted to lowercase, or NULL if str is NULL.

```
LOWER('New York, NY') -> 'new york, ny'
LOWER(NULL) -> NULL
```

Lettercase conversion is based on the collation of the argument's character set. If the argument is a binary string, there is no character set or collation and LOWER() returns the argument unchanged.

```
LOWER(BINARY 'New York, NY') -> 'New York, NY'
LOWER(0x414243) -> 'ABC'
```

To deal with this, convert or cast the argument to a non-binary string that has an appropriate collation.

```
LOWER(CONVERT(BINARY 'New York, NY' USING latin1)) -> 'new york, ny'
LOWER(_latin1 0x414243) -> 'abc'
```

## LPAD(str, len, pad_str)

Returns a string consisting of the value of the string str, left-padded with the string pad_str to a length of len characters. Returns NULL if any argument is NULL.

```
LPAD('abc', 10, 'def') -> 'defdefdefabc'
LPAD('abc', 10, '.') -> '.........abc'
```

LPAD() shortens the result to len characters if str has a length greater than len.

```
LPAD('abc', 2, '.') -> 'ab'
```

## LTRIM(str)

Returns the string str with leftmost (leading) spaces removed, or NULL if str is NULL.

```
LTRIM(' abc ') -> 'abc '
```

## MAKE_SET(n, bit0_str, bit1_str, ...)

Constructs a SET value (a string consisting of substrings separated by commas) based on the value of the integer n and the strings bit0_str, bit1_str, .... For each bit that is set in the value of n, the corresponding string is included in the result. (If bit 0 is set, the result includes bit0_str; and so on.) If n is 0, the result is the empty string. If n is NULL, the result is NULL. If any string in the list is NULL, it is ignored.

```
MAKE_SET(1,'a','b','c','d','e') -> 'a'
MAKE_SET(2 | 4,'a','b','c','d','e') -> 'a,b,c'
MAKE_SET(2 | 16,'a','b','c','d','e') -> 'b,e'
MAKE_SET(-1,'a','b','c','d','e') -> 'a,b,c,d,e'
```

## MATCH(col_list) AGAINST(str [search_modifier])
MATCH(col_list) AGAINST(str IN BOOLEAN MODE)
MATCH(col_list) AGAINST(str WITH QUERY EXPANSION)

MATCH performs a search operation using a FULLTEXT index. The MATCH list consists of one or more column names separated by commas. These must be the columns that make up a FULLTEXT index on the table you are searching. The str argument to AGAINST() indicates the word or words to search for in the given columns. Words are sequences of characters made up of letters, digits, apostrophes, underscores. The parentheses are optional for MATCH, but not for AGAINST.

By default, the search is performed in natural language mode. An explicit search_modifier argument can have one of the following values:

- IN NATURAL LANGUAGE MODE
- IN BOOLEAN MODE
- WITH QUERY EXPANSION
- IN NATURAL LANGUAGE MODE WITH QUERY EXPANSION

The modes that include IN NATURAL LANGUAGE MODE were introduced in MySQL 5.1.7.

For a natural language search, MATCH() produces a relevance ranking for each row. Ranks are non-negative floating-point numbers, with a rank of zero indicating that the search words were not found. Positive values indicate that at least one search word was found. Words that are present in more than half the rows of the table are considered to have zero relevance because they are so common. In addition, MySQL has an internal list of stopwords that are never considered relevant (for example, "the" and "but").
