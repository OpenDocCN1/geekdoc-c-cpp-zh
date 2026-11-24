
#ifdef or #ifndef directives behave as if the identifier were never defined.

## 9.2.10 The # Directive

This is a null directive and is ignored by the preprocessor.

## 9.3 Predefined Identifiers

The identifiers listed in Table A.8 are defined by the preprocessor.

| Identifier | Meaning |
| :--- | :--- |
| `__LINE__` | Current line number being compiled |
| `__FILE__` | Name of the current source file being compiled |
| `__DATE__` | Date the file is being compiled, in the format `"mm dd yyyy"` |
| `__TIME__` | Time the file is being compiled, in the format `"hh:mm:ss"` |
| `__STDC__` | Defined as 1 if the compiler conforms to the ANSI standard, 0 if not |
| `__STDC_HOSTED__` | Defined as 1 if the implementation is hosted, 0 if not |
| `__STDC_VERSION__` | Defined as 199901L |

Table A.8 Predefined Preprocessor Identifiers

## B. The Standard C Library

The standard C library contains a large selection of functions that might be called from a C program. This section does not list all of these functions, but rather most of the more commonly used ones. For a complete listing of all the functions that are available, consult the documentation that was included with your compiler, or check one of the resources listed in Appendix E, “Resources.”

Among the routines not described in this appendix are ones for manipulating the date and time (such as time, ctime, and localtime), performing nonlocal jumps (setjmp and longjmp), generating diagnostics (assert), handling a variable number of arguments (va_list, va_start, va_arg, and va_end), handling signals (signal and raise), dealing with localization (as defined in <locale.h>), and dealing with wide character strings.

### Standard Header Files

This section describes the contents of some standard header files: <stddef.h>, <stdbool.h>, <limits.h>, <float.h>, and <stdint.h>.

```
<stddef.h>
```

This header file contains some standard definitions, such as the following:

| Define | Meaning |
| :--- | :--- |
| NULL | A null pointer constant |
| offsetof (structure, member) | The offset in bytes of the member member from the start of the structure structure; the type of the result is size_t |
| ptrdiff_t | The type of integer produced by subtracting two pointers |
| size_t | The type of integer produced by the sizeof operator |
| wchar_t | The type of the integer required to hold a wide character (see Appendix A, “C Language Summary”) |

```
<limits.h>
```

This header file contains various implementation-defined limits for character and integer data types. Certain minimum values are guaranteed by the ANSI standard. These are noted at the end of each description inside parentheses.

| Define | Meaning |
| :--- | :--- |
| CHAR_BIT | Number of bits in a char (8) |
| CHAR_MAX | Maximum value for object of type char (127 if sign extension is done on chars, 255 otherwise) |
| CHAR_MIN | Minimum value for object of type char (-127 if sign extension is done on chars, 0 otherwise) |
| SCHAR_MAX | Maximum value for object of type signed char (127) |
| SCHAR_MIN | Minimum value for object of type signed char (-127) |
| UCHAR_MAX | Maximum value for object of type unsigned char (255) |
| SHRT_MAX | Maximum value for object of type short int (32767) |
| SHRT_MIN | Minimum value for object of type short int (-32767) |
| USHRT_MAX | Maximum value for object of type unsigned short int (65535) |
| INT_MAX | Maximum value for object of type int (32767) |
| INT_MIN | Minimum value for object of type int (-32767) |
| UINT_MAX | Maximum value for object of type unsigned int (65535) |
| LONG_MAX | Maximum value for object of type long int (2147483647) |
| LONG_MIN | Minimum value for object of type long int (-2147483647) |
| ULONG_MAX | Maximum value for object of type unsigned long int (4294967295) |
| LLONG_MAX | Maximum value for object of type long long int (9223372036854775807) |
| LLONG_MIN | Minimum value for object of type long long int (-9223372036854775807) |
| ULLONG_MAX | Maximum value for object of type unsigned long long int (18446744073709551615) |

```
<stdbool.h>
```

This header file contains definitions for working with Boolean variables (type _Bool).

| Define | Meaning |
| :--- | :--- |
| bool | Substitute name for the basic _Bool data type |
| true | Defined as 1 |
| false | Defined as 0 |

```
<float.h>
```

This header file defines various limits associated with floating-point arithmetic. Minimum magnitudes are noted at the end of each description inside parentheses. Note that all of the definitions are not listed here.

| Define | Meaning |
| :--- | :--- |
| FLT_DIG | Number of digits of precision for a float (6) |
| FLT_EPSILON | Smallest value that, when added to 1.0, does not compare equal to 1.0 (1e-5) |
| FLT_MAX | Maximum size of a float (1e+37) |
| FLT_MAX_EXP | Maximum size of a float (1e+37) |
| FLT_MIN | Minimum size of a normalized float (1e-37) |

Similar definitions exist for `double` and `long double` types. Just replace the leading `FLT` with `DBL` for doubles, and with `LDBL` for `long doubles`. For example, `DBL_DIG` gives the number of digits of precision for a `double`, and `LDBL_DIG` gives it for a `long double`.

You should also note that the header file `<fenv.h>` is used to get information and have more control over the floating-point environment. For example, there’s a function called `fesetround` that allows you to specify the direction of rounding to a value as defined in `<fenv.h>`: `FE_TONEAREST`, `FE_UPWARD`, `FE_DOWNWARD`, or `FE_TOWARDZERO`. You also have the ability to clear, raise, or test floating-point exceptions, using the `feclearexcept`, `feraiseexcept`, and `fetestexcept` functions, respectively.

### <stdint.h>

This header file defines various type definitions and constants that you can use to work with integers in a more machine-independent fashion. For example, the `typedef int32_t` can be used to declare a signed integer variable of exactly 32 bits, without having to know the exact 32-bit integer data type on the system on which the program is being compiled. Similarly, `int_least32_t` can be used to declare an integer with a width of at least 32 bits. Other types of `typedefs` allow you to select the fastest integer representations, for example. For more information, you can take a look at the file on your system or consult your documentation.

A few other useful definitions from this header file are as follows:

| Define | Meaning |
| :--- | :--- |
| intptr_t | Integer guaranteed to hold any pointer value |
| uintptr_t | Unsigned integer guaranteed to hold any pointer value |
| intmax_t | Largest signed integer type |
| uintmax_t | Largest unsigned integer type |

### String Functions

The following functions perform operations on character arrays. In the description of these routines, `s`, `s1`, and `s2` represent pointers to null-terminated character arrays, `c` is an `int`, and `n` represents an integer of type `size_t` (defined in `stddef.h`). For the `strnxxx` routines, `s1` and `s2` can point to character arrays that aren't null-terminated.

To use any of these functions, you should include the header file <string.h> in your program:

```
#include <string.h>
```

```
char *strcat (s1, s2)
```

Concatenates the character string s2 to the end of s1, placing a null character at the end of the final string. The function returns s1.

```
char *strchr (s, c)
```

Searches the string s for the first occurrence of the character c. If it is found, a pointer to the character is returned; otherwise, a null pointer is returned.

```
int strcmp (s1, s2)
```

Compares strings s1 and s2 and returns a value less than zero if s1 is less than s2, equal to zero if s1 is equal to s2, and greater than zero if s1 is greater than s2.

```
char *strcoll (s1, s2)
```

Is like strcmp, except s1 and s2 are pointers to strings represented in the current locale.

```
char *strcpy (s1, s2)
```

Copies the string s2 to s1, returning s1.

```
char *strerror (n)
```

Returns the error message associated with error number n.

```
size_t strcspn (s1, s2)
```

Counts the maximum number of initial characters in s1 that consist of any characters but those in s2, returning the result.

```
size_t strlen (s)
```

Returns the number of characters in s, excluding the null character.

```
char *strncat (s1, s2, n)
```

Copies s2 to the end of s1 until either the null character is reached or n characters have been copied, whichever occurs first. Returns s1.

```
int strncmp (s1, s2, n)
```

Performs the same function as strcmp, except that at most n characters
