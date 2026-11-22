In the line above Table 2.6, the character value ' ** ' represents the character "; the character value ' ' represents the blank character, which is typed by pressing the apostrophe key, the space bar, and the apostrophe key.

Although a type char value in a program requires apostrophes, a type char data value should not have them. Thus, for example, when entering the letter z as a character data item to be read by a program, press the z key instead of the sequence ' z '.

# The ASCII Code

ASCII code a particular code that specifies the integer representing each char value

You should know that a character is represented in memory as an integer. The value stored is determined by the code used by your C compiler. The ASCII code (American Standard Code for Information Interchange) is the most common. Table 2.7 shows the ASCII code (pronounced "askey") code values for several characters. Appendix D shows the complete ASCII code.

The digit characters '0' through '9' have code values of 48 through 57 (decimal). The order relationship that follows holds for the digit characters (i.e., '0' < '1', '1' < '2', and so on).

```
'0' < '1' < '2' < '3' < '4' < '5' < '6' < '7' < '8' < '9'
```

In ASCII, uppercase letters have the decimal code values 65 through 90. The order relationship that follows holds for uppercase letters.

```
'A' < 'B' < 'C' < ... < 'X' < 'Y' < 'Z'
```

Lowercase letters have the consecutive decimal code values 97 through 122, and the following order relationship holds:

```
'a' < 'b' < 'c' < ... < 'x' < 'y' < 'z'
```

# TABLE 2.7 ASCII Codes for Characters

| Character | ASCII Code |
| :--- | :--- |
| ' ' | 32 |
| '*' | 42 |
| 'A' | 65 |
| 'B' | 66 |
| 'Z' | 90 |
| 'a' | 97 |
| 'b' | 98 |
| 'z' | 122 |
| '0' | 48 |
| '9' | 57 |