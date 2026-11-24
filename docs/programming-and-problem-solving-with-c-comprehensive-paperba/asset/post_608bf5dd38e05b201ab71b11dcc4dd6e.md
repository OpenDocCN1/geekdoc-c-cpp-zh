
**isxdigit (ch)**
Argument: A char value ch
Function return value: An int value that is
- nonzero (true), if ch is a hexadecimal digit ('0'-'9', 'A'-'F', 'a'-'f')
- 0 (false), otherwise

**tolower (ch)**
Argument: A char value ch
Function return value: A character that is
- the lowercase equivalent of ch, if ch is an uppercase letter
- ch, otherwise

**toupper (ch)**
Argument: A char value ch
Function return value: A character that is
- the uppercase equivalent of ch, if ch is a lowercase letter
- ch, otherwise

## C.3 The Header File cfloat

This header file supplies named constants that define the characteristics of floating-point numbers on your particular machine. Among these constants are the following:

| FLT_DIG | Approximate number of significant digits in a `float` value on your machine |
| --- | --- |
| FLT_MAX | Maximum positive `float` value on your machine |
| FLT_MIN | Minimum positive `float` value on your machine |
| DBL_DIG | Approximate number of significant digits in a `double` value on your machine |
| DBL_MAX | Maximum positive `double` value on your machine |
| DBL_MIN | Minimum positive `double` value on your machine |
| LDBL_DIG | Approximate number of significant digits in a `long double` value on your machine |
| LDBL_MAX | Maximum positive `long double` value on your machine |
| LDBL_MIN | Minimum positive `long double` value on your machine |

## C.4 The Header File climits

This header file supplies named constants that define the limits of integer values on your particular machine. Among these constants are the following:

| CHAR_BITS | Number of bits in a byte on your machine (8, for example) |
| --- | --- |
| CHAR_MAX | Maximum `char` value on your machine |
| CHAR_MIN | Minimum `char` value on your machine |
| SHRT_MAX | Maximum `short` value on your machine |
| SHRT_MIN | Minimum `short` value on your machine |
| INT_MAX | Maximum `int` value on your machine |
| INT_MIN | Minimum `int` value on your machine |
| LONG_MAX | Maximum `long` value on your machine |
| LONG_MIN | Minimum `long` value on your machine |
| UCHAR_MAX | Maximum `unsigned char` value on your machine |
| USHRT_MAX | Maximum `unsigned short` value on your machine |
| UINT_MAX | Maximum `unsigned int` value on your machine |
| ULONG_MAX | Maximum `unsigned long` value on your machine |

## C.5 The Header File <math.h>

In the math routines listed below, the following notes apply.

- Error handling for incalculable or out-of-range results is system dependent.
- All arguments and function return values are technically of type double (double-precision floating-point). However, single-precision (float) values may be passed to the functions.

- **acos(x)**
  Argument: A floating-point expression x, where -1.0 <= x <= 1.0
  Function return value: Arc cosine of x, in the range 0.0 through π

- **asin(x)**
  Argument: A floating-point expression x, where -1.0 <= x <= 1.0
  Function return value: Arc sine of x, in the range -π/2 through π/2

- **atan(x)**
  Argument: A floating-point expression x
  Function return value: Arc tangent of x, in the range -π/2 through π/2

- **ceil(x)**
  Argument: A floating-point expression x
  Function return value: "Ceiling" of x (the smallest whole number >= x)

- **cos (angle)**
  Argument: A floating-point expression angle, measured in radians
  Function return value: Trigonometric cosine of angle

- **cosh(x)**
  Argument: A floating-point expression x
  Function return value: Hyperbolic cosine of x

- **exp(x)**
  Argument: A floating-point expression x
  Function return value: The value e (2.718...) raised to the power x

- **fabs(x)**
  Argument: A floating-point expression x
  Function return value: Absolute value of x

- **floor(x)**
  Argument: A floating-point expression x
  Function return value: "Floor" of x (the largest whole number <= x)

- **log(x)**
  Argument: A floating-point expression x, where x > 0.0
  Function return value: Natural logarithm (base e) of x

- **log10(x)**
  Argument: A floating-point expression x, where x > 0.0
  Function return value: Common logarithm (base 10) of x

- **pow(x, y)**
  Arguments: Floating-point expressions x and y. If x = 0.0, y must be positive; if x <= 0.0, y must be a whole number
  Function return value: x raised to the power y

- **sin(angle)**
  Argument: A floating-point expression angle, measured in radians
  Function return value: Trigonometric sine of angle

- **sinh(x)**
  Argument: A floating-point expression x
  Function return value: Hyperbolic sine of x

- **sqrt(x)**
  Argument: A floating-point expression x, where x >= 0.0
  Function return value: Square root of x

- **tan(angle)**
  Argument: A floating-point expression angle, measured in radians
  Function return value: Trigonometric tangent of angle

- **tanh(x)**
  Argument: A floating-point expression x
  Function return value: Hyperbolic tangent of x

## C.6 The Header File cstddef

This header file defines a few system-dependent constants and data types. From this header file, the only item we use in this book is the following symbolic constant:

- **NULL** The null pointer constant 0

## C.7 The Header File ctype.lib

- **abs(i)**
  Argument: An int expression i
  Function return value: An int value that is the absolute value of i

- **atof(str)**
  Argument: A C string (null-terminated char array) str representing a floating point number, possibly preceded by whitespace characters and a '+' or '-'.
  Function return value: A double value that is the floating-point equivalent of the characters in str
  Note: Conversion stops at the first character in str that is inappropriate for a floating-point number. If no appropriate characters were found, the return value is system dependent.

- **atoi(str)**
  Argument: A C string (null-terminated char array) str representing an integer number, possibly preceded by whitespace characters and a '+' or '-'.
  Function return value: An int value that is the integer equivalent of the characters in str
  Note: Conversion stops at the first character in str that is inappropriate for an integer number. If no appropriate characters were found, the return value is system dependent.

- **atol(str)**
  Argument: A C string (null-terminated char array) str representing a long integer, possibly preceded by whitespace characters and a '+' or '-'.
  Function return value: A long value that is the long integer equivalent of the characters in str
  Note: Conversion stops at the first character in str that is inappropriate for a long integer number. If no appropriate characters were found, the return value is system dependent.

- **exit(exitStatus)**
  Argument: An int expression exitStatus
  Effect: Program execution terminates immediately with all files properly closed
  Function return value: None (a void function)
  Note: By convention, exitStatus is 0 to indicate normal program completion and is nonzero to indicate an abnormal termination.

- **labs(l)**
  Argument: A long expression l
  Function return value: A long value that is the absolute value of l

- **rand()**
  Argument: None
  Function return value: A random int value in the range 0 through RAND_MAX, a constant defined in cstdlib (RAND_MAX is usually the same as INT_MAX)
  Note: See srand below.

- **srand(seed)**
  Argument: An int expression seed, where seed >= 0
  Effect: Using seed, the random number generator is initialized in preparation for subsequent calls to the rand function.
  Function return value: None (a void function)
  Note: If srand is not called before the first call to rand, a seed value of 1 is assumed.

- **system(str)**
  Argument: A C string (null-terminated char array) str representing an operating system command, exactly as it would be typed by a user on the operating system command line
  Effect: The operating system command represented by str is executed.
  Function return value: An int value that is system dependent
  Note: Programmers often ignore the function return value, using the syntax of a void function call rather than a value-returning function call.

## C.8 The Header File cstring

The header file cstring (not to be confused with the header file named string) supports manipulation of C strings (null-terminated char arrays).

- **strcat(toStr, fromStr)**
  Arguments: C strings (null-terminated char arrays) toStr and fromStr, where toStr must be large enough to hold the result
  Effect: fromStr, including the null character '\0', is concatenated (joined) to the end of toStr.
  Function return value: The base address of toStr
  Note: Programmers usually ignore the function return value, using the syntax of a void function call rather than a value-returning function call.

- **strcmp(str1, str2)**
  Arguments: C strings (null-terminated char arrays) str1 and str2
  Function return value: An int value < 0, if str1 < str2 lexicographically
  The int value 0, if str1 = str2 lexicographically
  An int value > 0, if str1 > str2 lexicographically

- **strcpy(toStr, fromStr)**
  Arguments: toStr is a char array and fromStr is a C string (null-terminated char array), and toStr must be large enough to hold the result
  Effect: fromStr, including the null character '\0', is copied to toStr, overwriting what was there.
  Function return value: The base address of toStr
  Note: Programmers usually ignore the function return value, using the syntax of a void function call rather than a value-returning function call.

- **strlen(str)**
  Argument: A C string (null-terminated char array) str
  Function return value: An int value >= 0 that is the length of str (excluding the '\0')
