
Return value: A string containing whatever has been appended to oss

oss.str(arg)

Argument: A string

Effect: Assigns the value of the argument to oss. Using the empty string as the argument effectively sets the content of the ostringstream object to be empty.

## Appendix D Using This Book with a Prestandard Version of C++

### D.1 Standard Header Files and Namespaces

Historically, the standard header files in both C and C++ had file names ending in .h (meaning “header file”). Certain header files—for example, iostream.h, iomanip.h, and fstream.h—related specifically to C++. Others, such as math.h, stddef.h, stdlib.h, and string.h, were carried over from the C standard library and were available to both C and C++ programs. When you used an #include directive such as #include <math.h> near the beginning of your program, all identifiers declared in math.h were introduced into your program in global scope (as discussed in Chapter 8). With the advent of the namespace mechanism in ISO/ANSI standard C++ (see Chapter 2 and, in more detail, Chapter 8), all of the standard header files were modified so that identifiers are declared within a namespace called std. In standard C++, when you #include a standard header file, the identifiers therein are not automatically placed into global scope.

To preserve compatibility with older versions of C++ that still need the original files iostream.h, math.h, and so forth, the new standard header files are renamed as follows: The C++-related header files have the .h removed, and the header files from the C library have the .h removed and the letter c inserted at the beginning. Here is a list of the old and new names for some of the most commonly used header files.

| Old Name | New Name |
| --- | --- |
| iostream.h | iostream |
| iomanip.h | iomanip |
| fstream.h | fstream |
| assert.h | cassert |
| ctype.h | cctype |
| float.h | cfloat |
| limits.h | climits |
| math.h | cmath |
| stddef.h | cstddef |
| stdlib.h | cstdlib |

Be careful: The last entry in the list above refers to the C language concept of a string and is unrelated to the string type defined in the C++ standard library.

If you are working with a prestandard compiler that does not recognize the new header file names or namespaces, simply substitute the old header file names for the new ones as you encounter them in the book. For example, where we have written #include <iostream> using namespace std; you would write

```
#include <iostream.h>
```

For compatibility, C++ systems are likely to retain both versions of the header files for some time to come.

### D.2 The fixed and showpoint Manipulators

Chapter 3 introduces five manipulators for formatting the output: endl, setw, fixed, showpoint, and setprecision. If you are using a prestandard compiler with the header file iostream.h, the fixed and showpoint manipulators may not be available.

In place of the following code shown in Chapter 3,

```
#include <iostream>
using namespace std;
cout << fixed << showpoint;    // Set up floating-pt.
                                    // output format
```

you can substitute the following code:

```
#include <iostream.h>
;
cout.setf(ios::fixed, ios::floatfield);
cout.setf(ios::showpoint);
```

These two statements employ some advanced C++ notation. Our advice is simply to use the statements just as you see them and not worry about the details. Here's the general idea. setf is a void function associated with the cout stream. (Note that the dot, or period, between cout and setf is required.) The first function call ensures that floating-point numbers are always printed in decimal form rather than scientific notation. The second function call specifies that the decimal point should always be printed, even for whole numbers. In other words, these two function calls accomplish the same effect as the fixed and showpoint manipulators.

Note: If your compiler complains about the syntax ios::fixed, ios::floatfield, or ios::showpoint, you may have to replace ios with ios_base as follows:
cout.setf(ios_base::fixed, ios_base::floatfield);
cout.setf(ios_base::showpoint);

### D.3 The bool Type

Before the ISO/ANSI C++ language standard, C++ did not have a bool data type. Some prestandard compilers implemented the bool type before the standard was approved, but others did not. If your compiler does not recognize the bool type, the following discussion will assist you in writing programs that are compatible with those in this book.

In versions of C++ without the bool type, the value 0 represents false, and any nonzero value represents true. It is customary in pre-standard C++ to use the int dataOK;

```
int dataOK;
dataOK = 1; // Store "true" into dataOK
dataOK = 0; // Store "false" into dataOK
```

To make the code more self-documenting, many pre-standard C++ programmers define their own Boolean data type by using a typedef statement. This statement allows you to introduce a new name for an existing data type:
typedef int bool;

All this statement does is tell the compiler to substitute the word int for every occurrence of the word bool in the rest of the program. Thus, when the compiler encounters a statement such as bool dataOK;, it translates the statement into
int dataOK;

With the typedef statement and declarations of two named constants, true and false, the code at the beginning of this discussion becomes the following:
typedef int bool;
const int true = 1;
const int false = 0;
bool dataOK;
dataOK = true;
dataOK = false;

Throughout the book, our programs use the words bool, true, and false when manipulating Boolean data. If your compiler recognizes bool as a built-in type, there is nothing you need to do. Otherwise, here are three steps you can take.

- 1. Use your system's editor to create a file containing the following lines:

```
#ifndef BOOL_H
#define BOOL_H
typedef int bool;
const int true = 1;
const int false = 0;
#endif
```

Don't worry about the meaning of the first, second, and last lines. Simply type the lines as you see them above.

- 2. Save the file you created in step 1, giving it the name bool.h. Save this file into the same directory in which you work on your C++ programs.

- 3. Near the top of every program in which you need bool variables, type the line #include “bool.h”

Be sure to surround the file name with double quotes, not angle brackets (< >). The quotes tell the preprocessor to look for bool.h in your current directory rather than the C++ system directory.

With bool, true, and false defined in this fashion, the programs in this book run correctly, and you can use bool in your own programs, even if it is not a built-in type.

## Appendix E Character Sets

The following charts show the ordering of characters in two widely used character sets: ASCII (American Standard Code for Information Interchange) and EBCDIC (Extended Binary Coded Decimal Interchange Code). The internal representation for each character is shown in decimal. For example, the letter A is represented internally as the integer 65 in ASCII and as 193 in EBCDIC. The space (blank) character is denoted by a “␣”.

| Left Digit(s) | Right Digit | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | | NUL LF | SOH VT | STX FF | ETX CR | EOT SO | ENQ SI | ACK DLE | BEL DC1 | BS DC2 | HT DC3 |
| 1 | | DC4 NAK | RS US | SYN | ETB ! | CAN " | EM # | SUB $ | ESC % | FS & | GS ' |
| 2 | | RS | US | [ ] | ! | " | # | $ | % | & | ' |
| 3 | | ( | ) | * | + | , | - | . | / | 0 | 1 |
| 4 | | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | : | ; |
| 5 | | < | = | > | ? | @ | A | B | C | D | E |
| 6 | | F | G | H | I | J | K | L | M | N | O |
| 7 | | P | Q | R | S | T | U | V | W | X | Y |
| 8 | | Z | [ | \\ | ] | ^ | _ | ` | a | b | c |
| 9 | | d | e | f | g | h | i | j | k | l | m |
| 10 | | n | o | p | q | r | s | t | u | v | w |
| 11 | | x | y | z | { | | | } | ~ | DEL | |
| 12 | | | | | | | | | | | |

Codes 00–31 and 127 are the following nonprintable control characters:

- NUL Null character
- SOH Start of header
- STX Start of text
- ETX End of text
- EOT End of transmission
- ENQ Enquiry
- ACK Acknowledge
- BEL Bell character (beep)
- BS Back space
- HT Horizontal tab
- LF Line feed
- VT Vertical tab
- FF Form feed
- CR Carriage return
- SO Shift out
- SI Shift in
- DLE Data link escape
- DC1 Device control one
- DC2 Device control two
- DC3 Device control three
- DC4 Device control four
