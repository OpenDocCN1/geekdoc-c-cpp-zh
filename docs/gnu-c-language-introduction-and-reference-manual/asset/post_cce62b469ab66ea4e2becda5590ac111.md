
- 4. unsigned long int
- 5. long long int
- 6. unsigned long long int

and that isn't excluded by the following rules.

If the constant has 'l' or 'L' as a suffix, that excludes the first two types (non-long).

If the constant has 'll' or 'LL' as a suffix, that excludes first four types (non-long long).

If the constant has 'u' or 'U' as a suffix, that excludes the signed types.

Otherwise, if the constant is decimal (not binary, octal, or hexadecimal), that excludes the unsigned types.

Here are some examples of the suffixes.

```
3000000000u // three billion as unsigned int.
0LL // zero as a long long int.
04031 // 259 as a long int.
```

Suffixes in integer constants are rarely used. When the precise type is important, it is cleaner to convert explicitly (see Section 24.1 [Explicit Type Conversion], page 154).

See Section 11.1 [Integer Types], page 46.

## 12.3 Floating-Point Constants

A floating-point constant must have either a decimal point, an exponent-of-ten, or both; they distinguish it from an integer constant.

To indicate an exponent, write 'e' or 'E'. The exponent value follows. It is always written as a decimal number; it can optionally start with a sign. The exponent n means to multiply the constant's value by ten to the nth power.

Thus, '1500.0', '15e2', '15e+2', '15.0e2', '1.5e+3', '.15e4', and '15000e-1' are six ways of writing a floating-point constant whose value is 1500. They are all equivalent in principle.

Here are more examples with decimal points:

```
1.0
1000.
3.14159
.05
.0005
```

For each of them, here are some equivalent constants written with exponents:

```
1e0, 1.0000e0
100e1, 100e+1, 100E+1, 1e3, 10000e-1
3.14159e0
5e-2, .0005e+2, 5E-2, .005E2
.05e-2
```

A floating-point constant normally has type double. You can force it to type float by adding 'f' or 'F' at the end. For example,

```
3.14159f
3.14159E0f
1000.f
100E1F
.0005f
.05e-2f
```

Likewise, 'l' or 'L' at the end forces the constant to type `long double`.

You can use exponents in hexadecimal floating constants, but since 'e' would be interpreted as a hexadecimal digit, the character 'p' or 'P' (for 'power') indicates an exponent.

The exponent in a hexadecimal floating constant is an optionally signed decimal integer that specifies a power of 2 (_not_ 10 or 16) to multiply into the number.

Here are some examples:

```
0xAp2 // 40 in decimal
0xAp-1 // 5 in decimal
0x2.0Bp4 // 32.6875 decimal
0xE.2p3 // 113 decimal
0x123.ABCp0 // 291.6708984375 in decimal
0x123.ABCp4 // 4666.734375 in decimal
0x100p-8 // 1
0x10p-4 // 1
0x1p+4 // 16
0x1p+8 // 256
```

See Section 11.2 [Floating-Point Data Types], page 48.

## 12.4 Imaginary Constants

A complex number consists of a real part plus an imaginary part. (You may omit one part if it is zero.) This section explains how to write numeric constants with imaginary values. By adding these to ordinary real-valued numeric constants, we can make constants with complex values.

The simple way to write an imaginary-number constant is to attach the suffix 'i' or 'I', or 'j' or 'J', to an integer or floating-point constant. For example, `2.5fi` has type `_Complex float` and `3i` has type `_Complex int`. The four alternative suffix letters are all equivalent.

The other way to write an imaginary constant is to multiply a real constant by `_Complex_I`, which represents the imaginary number i. Standard C doesn't support suffixing with 'i' or 'j', so this clunky method is needed.

To write a complex constant with a nonzero real part and a nonzero imaginary part, write the two separately and add them, like this:

```
4.0 + 3.0i
```

That gives the value 4 + 3i, with type `_Complex double`.

Such a sum can include multiple real constants, or none. Likewise, it can include multiple imaginary constants, or none. For example:

```
_Complex double foo, bar, quux;
```

```
foo = 2.0i + 4.0 + 3.0i; /* Imaginary part is 5.0. */
bar = 4.0 + 12.0; /* Imaginary part is 0.0. */
quux = 3.0i + 15.0i; /* Real part is 0.0. */
```

See Section 11.3 [Complex Data Types], page 49.

## 12.5 Invalid Numbers

Some number-like constructs which are not really valid as numeric constants are treated as numbers in preprocessing directives. If these constructs appear outside of preprocessing, they are erroneous. See Section 26.3 [Preprocessing Tokens], page 160.

Sometimes we need to insert spaces to separate tokens so that they won't be combined into a single number-like construct. For example, 0xE+12 is a preprocessing number that is not a valid numeric constant, so it is a syntax error. If what we want is the three tokens 0xE + 12, we have to insert two spaces as separators.

## 12.6 Character Constants

A character constant is written with single quotes, as in 'c'. In the simplest case, c is a single ASCII character that the constant should represent. The constant has type int, and its value is the character code of that character. For instance, 'a' represents the character code for the letter 'a': 97, that is.

To put the ' character (single quote) in the character constant, escape it with a backslash ('\'). This character constant looks like '\''. The backslash character here functions as an escape character, and such a sequence, starting with '\', is called an escape sequence.

To put the '\' character (backslash) in the character constant, escape it with '\' (another backslash). This character constant looks like '\\'.

Here are all the escape sequences that represent specific characters in a character constant. The numeric values shown are the corresponding ASCII character codes, as decimal numbers.

| Escape Sequence | Value | Description |
| :--- | :--- | :--- |
| `\a` | 7 | /* alarm, CTRL-g */ |
| `\b` | 8 | /* backspace, BS, CTRL-h */ |
| `\t` | 9 | /* tab, TAB, CTRL-i */ |
| `\n` | 10 | /* newline, CTRL-j */ |
| `\v` | 11 | /* vertical tab, CTRL-k */ |
| `\f` | 12 | /* formfeed, CTRL-l */ |
| `\r` | 13 | /* carriage return, RET, CTRL-m */ |
| `\e` | 27 | /* escape character, ESC, CTRL-[ */ |
| `\\` | 92 | /* backslash character, \ */ |
| `\'` | 39 | /* single quote character, ' */ |
| `\"` | 34 | /* double quote character, " */ |
| `\?` | 63 | /* question mark, ? */ |

'\e' is a GNU C extension; to stick to standard C, write '\33'. (The number after 'backslash' is octal.) To specify a character constant using decimal, use a cast; for instance, (unsigned char) 27.

You can also write octal and hex character codes as '\octalcode' or '\xhexcode'. Decimal is not an option here, so octal codes do not need to start with '0'.

The character constant's value has type int. However, the character code is treated initially as a char value, which is then converted to int. If the character code is greater than 127 (0177 in octal), the resulting int may be negative on a platform where the type char is 8 bits long and signed.

## 12.7 String Constants

A string constant represents a series of string. Quoting it starts with "" and ends with ""; in between are the contents of the string special characters such as "\n", "\" and newline in the contents works in string constants as in character constants. In a string constant, "" does not need to be quoted.

A string constant defines an array of characters which contains the specified characters followed by the null character (code 0). Using the string constant is equivalent to using the name of an array with those contents. In simple cases, where there are no backslash escape sequences, the length in bytes of the string constant is one greater than the number of characters written in it.

As with any array in C, using the string constant in an expression converts the array to a pointer (see Chapter 14 [Pointers], page 62) to the array's zeroth element (see Section 16.1 [Accessing Array Elements], page 91). This pointer will have type char * because it points to an element of type array of char. char * is an example of a type designator for a pointer type (see Section 14.4 [Pointer Type Designators], page 63). That type is used for strings generally, not just the strings expressed as constants in a program.

Thus, the string constant "Foo!" is almost equivalent to declaring an array like this

```
char string_array_1[] = {'F', 'o', 'o', '!', '\0' };
```

and then using string_array_1 in the program. There are two differences, however:

- The string constant doesn't define a name for the array.
- The string constant is probably stored in a read-only area of memory.

Newlines are not allowed in the text of a string constant. The motive for this prohibition is to catch the error of omitting the closing "". To put a newline in a constant string, write it as \n in the string constant.

A real null character in the source code inside a string constant causes a warning. To put a null character in the middle of a string constant, write \0 or \000.

Consecutive string constants are effectively concatenated. Thus,

```
"Foo" "o!" is equivalent to "Foo!"
```

This is useful for writing a string containing multiple lines, like this:

```
"This message is so long that it needs more than\n"
"a single line of text. C does not allow a newline\n"
"to represent itself in a string constant, so we have to\n"
"write \n to put it in the string. For readability of\n"
"the source code, it is advisable to put line breaks in\n"
"the source where they occur in the contents of the\n"
"constant.\n"
```

The sequence of a backslash and a newline is ignored anywhere in a C program, and that includes inside a string constant. Thus, you can write multi-line string constants this way:

```
"This is another way to put newlines in a string constant\nand break the line after them in the source code."
```

However, concatenation is the recommended way to do this.

You can also write perverse string constants like this,

```
"Fo\
