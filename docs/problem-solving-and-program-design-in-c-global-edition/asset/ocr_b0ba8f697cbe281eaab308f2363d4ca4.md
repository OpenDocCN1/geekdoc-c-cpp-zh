The number of input characters consumed by the scanf function depends on the current format placeholder, which should reflect the type of the variable in which the data will be stored. Only one input character is used for a %c (type char variable). For a %lf or %d (type double or int variable), the program first skips any spaces and then scans characters until it reaches a character that cannot be part of the number. Usually, the program user indicates the end of a number by pressing the space bar or by pressing the <return> or <enter> key.

If you would like scanf to skip spaces before scanning a character, put a blank in the format string before the %c placeholder. If you type more data characters on a line than are needed by the current call to scanf, the extra characters will be processed by the next call to scanf.

Some C compilers require you to use the format string "\n%c" to read the first character of a data line. The \n causes scanf to skip over any extra characters (including the newline character) not scanned from the previous data line.

# Syntax Display for scanf Function Call

```
SYNTAX: scanf ( format string, input list );
```

```
EXAMPLE: scanf ( "%c%d", &first_initial, &age );
```

INTERPRETATION: The scanf function copies into memory data typed at the keyboard by the program user during program execution. The format string is a quoted string of placeholders, one placeholder for each variable in the input list. Each int, double, or char variable in the input list is preceded by an ampersand (&). Commas are used to separate variable names. The order of the placeholders must correspond to the order of the variables in the input list.

You must enter data in the same order as the variables in the input list. You should insert one or more blank characters or carriage returns between numeric items. If you plan to insert blanks or carriage returns between character data, you must include a blank in the format string before the %c placeholder.

# The return Statement

The last line in the main function (Fig. 2.1)

```
return ( 0 );
```

transfers control from your program to the operating system. The value in parentheses, 0, is considered the result of function main's execution, and it indicates that your program executed without error.