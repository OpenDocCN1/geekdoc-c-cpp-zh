
## LIBRARY FACILITIES BY HEADER FILE (continued)

```
unistd.h (continued)
pid_t fork(void);
pid_t getpid(void);
int pipe(int[]);
size_t read(int, void*, size_t);
size_t write(int, void*, size_t);
wait.h
pid_t wait(int*);
```

## MACRO CONSTANTS, VARIABLES, AND TYPES BY HEADER FILE

| Construct by Header File | Meaning |
| :--- | :--- |
| errno.h | |
| EDOM | Error code for math domain error |
| ERANGE | Error code for result out of range |
| errno | Variable whose value is set to indicate type of error when an error in a system call occurs |
| stddef.h | |
| NULL | Null pointer value |
| ptrdiff_t | Pointer difference data type |
| size_t | Type used for memory object sizes and repeat counts |
| wchar_t | Wide-character constant type |
| assert.h | |
| NDEBUG | If defined, assert is a true function; otherwise, assert is a macro. |
| locale.h | |
| LC_ALL | The first argument passed to setlocale specifies which aspect of the locale is changed: |
| LC_COLLATE | all behavior |
| LC_CTYPE | behavior of strcoll and strxfrm facilities |
| LC_MONETARY | character-handling functions |
| LC_NUMERIC | decimal point and nonmonetary information returned by localeconv |
| LC_TIME | behavior of strftime facility |
| NULL | When passed as second argument to setlocale, the function returns a pointer to a string that is the name of the current locale for the indicated category. |
| struct lconv | Type used to store strings that represent the settings for the current locale category. |
| math.h | |
| HUGE_VAL | Overflow value for math functions |
| setjmp.h | |
| jmp_buf | Type of buffer used to save and restore the program task state |

## MACRO CONSTANTS, VARIABLES, AND TYPES BY HEADER FILE (continued)

### signal.h

- **sig_atomic_t** Atomic entity type
- **SIG_DFL** Means that a signal should receive its "default" handling, which may cause the program to terminate
- **SIG_IGN** Means that a signal should be ignored, no action
- **SIG_ERR** Means that a signal error code should be returned

Each macro below stands for a standard signal:

- **SIGABRT** abnormal termination
- **SIGFPE** erroneous arithmetic operation
- **SIGILL** illegal computer instruction
- **SIGINT** interrupt or attention signal
- **SIGSEGV** invalid memory access
- **SIGTERM** a termination signal from a user or another program

### stdio.h

Each macro below expands to values that can be used for parameter type in a call to setbuf indicating:

- **IOFBF** fully buffered file
- **IOLBF** line buffered file
- **IONBF** unbuffered file
- **BUFSIZ** Default buffer size used by setbuf
- **EOF** Indicates that the end of a file has been reached
- **FILE** Type used to represent file control information
- **FILENAME_MAX** Maximum length for a file name
- **FOPEN_MAX** Number of streams that may be open simultaneously (at least 8)
- **fpos_t** A file position type
- **L_tmpnam** Size of an array large enough to hold a temporary file name string

In the following the constants below indicate from which point the offset should be measured:

- **SEEK_CUR** from the current position
- **SEEK_END** from the end of the file
- **SEEK_SET** from the beginning of the file
- **size_t** Type used for memory object sizes and repeat counts
- **stderr** Standard error output device
- **stdin** Standard input device
- **stdout** Standard output device
- **TMP_MAX** Maximum number of unique file names

### stdlib.h

Constants defining exit conditions for call to exit function:

- **EXIT_FAILURE** abnormal program termination
- **EXIT_SUCCESS** normal program termination
- **MB_CUR_MAX** Maximum number of bytes used to represent a multibyte character in the current locale
- **RAND_MAX** Maximum value returned by rand function
- **div_t** Integer division return type
- **ldiv_t** Long integer division return type

## MACRO CONSTANTS, VARIABLES, AND TYPES BY HEADER FILE (continued)

| Construct by Header File | Meaning |
|---|---|
| time.h | |
| CLOCKS_PER_SEC | The number of time units ("clock ticks") per second |
| clock_t | Type used to represent the processor time |
| time_t | Type used to represent the calendar time |
| struct tm | Structure type defining the broken-down calendar time |

## TABLE OF IMPLEMENTATION LIMITS

| Constant | Minimum Magnitude |
|---|---|
| limits.h | |
| CHAR_BIT | 8 |
| CHAR_MAX | UCHAR_MAX or SCHAR_MAX |
| CHAR_MIN | 0 or SCHAR_MIN |
| INT_MAX | +32767 |
| INT_MIN | -32767 |
| LONG_MAX | +2147483647 |
| LONG_MIN | -2147483647 |
| MB_LEN_MAX | 1 |
| SCHAR_MAX | +127 |
| SCHAR_MIN | -127 |
| SHRT_MAX | +32767 |
| SHRT_MIN | -32767 |
| UCHAR_MAX | 255 |
| UINT_MAX | 65535 |
| ULONG_MAX | 4294967295 |
| USHRT_MAX | 65535 |
| float.h | |
| DBL_DIG | 10 |
| DBL_MANT_DIG | |
| DBL_MAX_10_EXP | +37 |
| DBL_MAX_EXP | |
| DBL_MIN_10_EXP | -37 |
| DBL_MIN_EXP | |
| FLT_DIG | 6 |
| FLT_MANT_DIG | |
| FLT_MAX_10_EXP | +37 |
| FLT_MAX_EXP | |
| FLT_MIN_10_EXP | -37 |
| FLT_MIN_EXP | |
| FLT_RADIX | 2 |
| LDBL_DIG | 10 |
| LDBL_MANT_DIG | |
| LDBL_MAX_10_EXP | +37 |

## TABLE OF IMPLEMENTATION LIMITS (continued)

| Constant | Minimum Magnitude |
|---|---|
| float.h (continued) | |
| DBL_MAX_EXP | |
| LDBL_MIN_10_EXP | -37 |
| LDBL_MIN_EXP | |
| DBL_MAX | 1E+37 |
| FLT_MAX | 1E+37 |
| LDBL_MAX | 1E+37 |

| Constant | Maximum Value |
|---|---|
| float.h | |
| DBL_EPSILON | 1E-9 |
| DBL_MIN | 1E-37 |
| FLT_EPSILON | 1E-5 |
| FLT_MIN | 1E-37 |
| LDBL_EPSILON | 1E-9 |
| LDBL_MIN | 1E-37 |

this page intentionally left blank

Table C.1 shows the precedence and associativity of the full range of C operators. In this table, an ellipsis (...) at the beginning of a group of operators indicates that these operators have equal precedence with those on the previous line. The precedence table is followed by a table listing each operator along with its name, the number of operands required, and the section of the text that explains the operator. New operators are marked by lowercase Roman numerals keyed to the descriptions following Table C.2.

## TABLE C.1 Precedence and Associativity of Operations

| Precedence | Operation | Associativity |
| :--- | :--- | :--- |
| highest (evaluated first) | a [...] f(...) -> | left |
| | postfix ++ postfix -- | left |
| | prefix ++ prefix -- sizeof - ! | right |
| | ... unary & unary * | right |
| | * casts & | left |
| | binary + binary - | left |
| | << >> | left |
| | < <= > >= | left |
| | == != | left |
| | binary & | left |
| | binary ^ | left |
| | binary \| | left |
| | && | left |
| | || | left |
| | ?: | right |
| | = += -= *= /= %= &= ^= |= | right |
| | ... <<= >>= &= ^= |= | right |
| | , | left |
| lowest (evaluated last) | | |

## TABLE C.2 Where to Find Operators in Text

| Operator | Name | Number of Operands | Where Found |
|---|---|---|---|
| `a [ ... ]` | subscript | 2 | 7.1 |
| `f ( ... )` | function call | varies | 3.2 |
| `.` | direct selection | 2 | 10.1 |
| `->` | indirect selection | 2 | 10.2 |
| `++` | increment | 1 | 5.4 |
| `--` | decrement | 1 | 5.4 |
| `sizeof` | size of memory block | 1 | 11.2 |
| `-` | bitwise negation | 1 | App C |
| `!` | logical negation | 1 | 4.2 |
| `&` | address-of | 1 | 6.1 |
| `*` | indirection | 1 | 6.1 |
| `*` | or multiplication | 2 | 2.5 |
| `( type name )` | cast | 1 | 2.5 |
| `/` | division | 2 | 2.5 |
| `%` | remainder | 2 | 2.5 |
| `+` | unary plus | 1 | 2.5 |
| `+` | or addition | 2 | 2.5 |
| `-` | unary minus | 1 | 2.5 |
| `-` | or subtraction | 2 | 2.5 |
| `<<` | left shift | 2 | App C |
| `>>` | right shift | 2 | App C |
| `<` | less than | 2 | 4.2 |
| `<=` | less than or equal | 2 | 4.2 |
| `>` | greater than | 2 | 4.2 |
| `>=` | greater than or equal | 2 | 4.2 |
| `==` | equality | 2 | 4.2 |
| `!=` | inequality | 2 | 4.2 |
| `&` | bitwise and | 2 | App C |
| `^` | bitwise xor | 2 | App C |
| `|` | bitwise or | 2 | App C |
| `&&` | logical and | 2 | 4.2 |
| `||` | logical or | 2 | 4.2 |
| `?:` | conditional | 3 | App C |
| `=` | assignment | 2 | 2.3 |
| `+= -= *=` | compound assignment | | |
| `/= %=` | (arithmetic) | 2 | 5.3 |
| `<<= >>=` | (shifts) | 2 | App C |
| `&= ^= |=` | (bitwise) | 2 | App C |
| `,` | sequential evaluation | 2 | App C |
