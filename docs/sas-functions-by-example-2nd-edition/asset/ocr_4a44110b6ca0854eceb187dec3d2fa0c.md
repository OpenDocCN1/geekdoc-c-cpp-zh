```
listing of Data Set VERY_FI

ID      Answer   P   OK
001     ACBED    0   1
002     ABXDE    3   0
003     12CCE    1   0
004     ABC E    4   0
```

# Functions That Extract Parts of Strings

The functions described in this section can extract parts of strings. When used on the left-hand side of the equal sign, the SUBSTR function can also be used to insert characters into specific positions of an existing string.

**Function:** SUBSTR

**Purpose:** To extract part of a string. When the SUBSTR function is used on the left side of the equal sign, it can place specified characters into an existing string.

```
SUBSTR(character-value, start <,length>)
```

`character-value` is any SAS character value.
`start` is the starting position within the string.
`length`, if specified, is the number of characters to include in the substring. If this argument is omitted, the SUBSTR function will return all the characters from the start position to the end of the string.

If a length has not been previously assigned, the length of the resulting variable will be the length of the `character-value`.

# Examples

For these examples, STRING = "ABC123XYZ".