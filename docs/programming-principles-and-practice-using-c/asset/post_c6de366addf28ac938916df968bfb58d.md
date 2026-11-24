
In general, the correspondence between a % conversion directive and the type to which it is applied cannot be checked, and when it can, it usually is not. For example:

```
printf("the value of x is %d and the value of s is %s\n", s, x); // oops
```

The set of conversion specifications is quite large and provides a great degree of flexibility (and possibilities for confusion). Following the %, there may be:

- - an optional minus sign that specifies left adjustment of the converted value in the field.
- + an optional plus sign that specifies that a value of a signed type will always begin with a + or - sign.
- 0 an optional zero that specifies that leading zeros are used for padding of a numeric value. If – or a precision is specified, this 0 is ignored.
- # an optional # that specifies that floating-point values will be printed with a decimal point even if no nonzero digits follow, that trailing zeros will be printed, that octal values will be printed with an initial 0, and that hexadecimal values will be printed with an initial 0x or 0X.
- d an optional digit string specifying a field width; if the converted value has fewer characters than the field width, it will be blank-padded on the left (or right, if the left-adjustment indicator has been given) to make up the field width; if the field width begins with a zero, zero padding will be done instead of blank padding.
- . an optional period that serves to separate the field width from the next digit string.
- dd an optional digit string specifying a precision that specifies the number of digits to appear after the decimal point, for e- and f-conversion, or the maximum number of characters to be printed from a string.
- * a field width or precision may be * instead of a digit string. In this case, an integer argument supplies the field width or precision.
- h an optional character h, specifying that a following d, o, x, or u corresponds to a short integer argument.
- l an optional character l (the letter l), specifying that a following d, o, x, or u corresponds to a long integer argument.
- L an optional character L, specifying that a following e, E, g, G, or f corresponds to a long double argument.
- % indicating that the character % is to be printed; no argument is used.

A character that indicates the type of conversion to be applied. The conversion characters and their meanings are:

- - **d** The integer argument is converted to decimal notation.
- - **i** The integer argument is converted to decimal notation.
- - **o** The integer argument is converted to octal notation.
- - **x** The integer argument is converted to hexadecimal notation.
- - **X** The integer argument is converted to hexadecimal notation.
- - **f** The float or double argument is converted to decimal notation in the style [-]ddd.ddd. The number of d's after the decimal point is equal to the precision for the argument. If necessary, the number is rounded. If the precision is missing, six digits are given; if the precision is explicitly 0 and # isn't specified, no decimal point is printed.
- - **e** The float or double argument is converted to decimal notation in the scientific style [-]d.ddd+e dd or [-]d.ddd-dd, where there is one digit before the decimal point and the number of digits after the decimal point is equal to the precision specification for the argument. If the precision is missing, six digits are given; if the precision is explicitly 0 and # isn't specified, no digits and no decimal point are printed.
- - **E** as e, but with an uppercase E used to identify the exponent.
- - **g** The float or double argument is printed in style d, in style f, or in style e, whichever gives the greatest precision in minimum space.
- - **G** as g, but with an uppercase E used to identify the exponent.
- - **c** The character argument is printed. Null characters are ignored.
- - **s** The argument is taken to be a string (character pointer), and characters from the string are printed until a null character or until the number of characters indicated by the precision specification is reached; however, if the precision is 0 or is missing, all characters up to a null are printed.
- - **p** The argument is taken to be a pointer. The representation printed is implementation dependent.
- - **u** The unsigned integer argument is converted to decimal notation.
- - **n** The number of characters written so far by the call of printf(), fprintf(), or sprintf() is written to the int pointed to by the pointer to int argument.

In no case does a nonexistent or small field width cause truncation of a field; padding takes place only if the specified field width exceeds the actual width.

Because C does not have user-defined types in the sense that C++ has, there are no provisions for defining output formats for user-defined types, such as complex, vector, or string.

The C standard output, stdout, corresponds to cout. The C standard input, stdin, corresponds to cin. The C standard error output, stderr, corresponds to cerr. This correspondence between C standard I/O and C++ I/O streams is so close that C-style I/O and I/O streams can share a buffer. For example, a mix of cout and stdout operations can be used to produce a single output stream (that's not uncommon in mixed C and C++ code). This flexibility carries a cost. For better performance, don't mix stdio and iostream operations for a single stream and call ios_base::sync_with_stdio(false) before the first I/O operation.

The stdio library provides a function, scanf(), that is an input operation with a style that mimics printf(). For example:

```
int x;
char s[buf_size];
int i = scanf("%d %s", &x, s);
```

Here, scanf() tries to read an integer into x and a sequence of non-whitespace characters into s. Non-format characters specify that the input should contain that character. For example,

the value of x is '123' and the value of s is 'string \n'

will read 123 into x and string followed by a \0 into s. If the call of scanf() succeeds, the result value (in the call above) will be the number of argument pointers assigned to (hopefully 2 in the example); otherwise, EOF. This way of specifying input is error-prone (e.g., what would happen if you forgot the space after string that that input line?). All arguments to scanf() must be pointers. We strongly recommend against the use of scanf().

So what can we do for input if we are obliged to use stdio? One popular answer is, “Use the standard library function gets()”.

```
// very dangerous code:
char s[buf_size];
char * p = gets(s); // read a line into s
```

The call p=gets(s) reads characters into s until a newline or an end of file is encountered and a \0 character is placed after the last character written to s. If an end of file is encountered or if an error occurred, p is set to NULL (that is, 0); otherwise it is set to s. Never use gets(s) or its rough equivalent (scanf("%s",s))!
For years, they were the favorites of virus writers: by providing an input that overflows the input buffer (s in the example), a program can be corrupted and a computer potentially taken over by an attacker. The sprintf() function suffers similar buffer-overflow problems.

The stdio library also provides simple and useful character read and write functions:

| Function | Description |
|---|---|
| x=getc(st) | Read a character from input stream st; return the character's integer value; x==EOF if end of file or an error occurred. |
| x=putc(c,st) | Write the character c to the output stream st; return the integer value of the character written; x==EOF if an error occurred. |
| x=getchar() | Read a character from stdin; return the character's integer value; x==EOF if end of file or an error occurred. |
| x=putchar(c) | Write the character c to stdout; return the integer value of the character written; x==EOF if an error occurred. |
| x=ungetc(c,st) | Put c back onto the input stream st; return the integer value of the character pushed; x==EOF if an error occurred. |

Note that the result of these functions is an int (not a char, or EOF couldn't be returned). For example, this is a typical C-style input loop:

```
int ch; /* not char ch; */
while ((ch=getchar())!=EOF) { /* do something */}
```

Don't do two consecutive ungetc(s) on a stream. The result of that is undefined and (therefore) non-portable.

There are more stdio functions; see a good C textbook, such as K&R, if you need to know more.

## B.10.3 C-style strings

A C-style string is a zero-terminated array of char. This notion of a string is supported by a set of functions defined in <cstring> (or <string.h>; note: not <string>) and <cstdlib>. These functions operate on C-style strings through char* pointers (const char* pointers for memory that's only read):
