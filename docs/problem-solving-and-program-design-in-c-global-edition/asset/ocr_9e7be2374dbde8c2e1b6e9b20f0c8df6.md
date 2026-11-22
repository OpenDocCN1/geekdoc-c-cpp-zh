# 8.6 Character Operations

When we develop programs that involve string processing, often we must work with the individual characters that make up the string. C provides character input/output routines as part of the stdio library, and an extensive collection of facilities for character analysis and conversion is available in the library we #include as <ctype.h>.

# Character Input/Output

The stdio library includes a routine named getchar that is used to get the next character from the standard input source, the same input source that scanf uses. Unlike scanf, getchar does not expect the calling module to pass as an argument the address of a variable in which to store the input character. Rather, getchar takes no arguments and returns the character as its result. Either of the following two expressions can be used to store the next available input character in ch.

```
scanf("%c", &ch) ch = getchar()
```

There is, however, a difference between the two fragments, because the values of the expressions themselves are different. You will recall that scanf returns as its value an integer representing the number of values it took from the input stream for storage through its output parameters. When scanf encounters the end of the input file, it returns the value associated with EOF. In the expression that calls getchar, we have an assignment operator, so the value of the expression is the value assigned, namely the character that getchar found in standard input. What if there were no characters for getchar to take? What if getchar came across the end of the data? When we look up a full description of the getchar facility, we discover that the type of the value it returns is not char but int. This should not surprise us because we have already seen that in a computer, characters are represented by integer codes, and we can cast a char to an int.

Although character codes are, in fact, integers, in most C implementations the char data type is allotted only enough space to store the range of integers actually used by the implementation’s character set. This range does not include the negative value associated with the name EOF. The data type int must be able to represent a much larger range of integers that includes both the full range of character codes and the EOF value. For this reason, we use a type int variable to store the result of a call to getchar, at least until we verify that getchar did not return EOF.

To get a single character from a file, use the facility getc. The call

```
getc(inp)
```

is comparable to a call to getchar, except that the character returned is obtained from the file accessed by file pointer inp.