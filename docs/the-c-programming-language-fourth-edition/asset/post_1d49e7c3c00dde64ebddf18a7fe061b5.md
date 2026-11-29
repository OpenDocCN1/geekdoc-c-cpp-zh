
## Section 42.5 Advice

- [10] Value simplicity; §42.4.
- [11] Return a result using a **promise** and get a result from a **future**; §42.4.1.
- [12] Don't `set_value()` or `set_exception()` to a **promise** twice; §42.4.2.
- [13] Use **packaged_tasks** to handle exceptions thrown by tasks and to arrange for value return; §42.4.3.
- [14] Use a **packaged_task** and a **future** to express a request to an external service and wait for its response; §42.4.3.
- [15] Don't `get()` twice from a **future**; §42.4.4.
- [16] Use `async()` to launch simple tasks; §42.4.6.
- [17] Picking a good granularity of concurrent tasks is difficult: experiment and measure; §42.4.7.
- [18] Whenever possible, hide concurrency behind the interface of a parallel algorithm; §42.4.7.
- [19] A parallel algorithm may be semantically different from a sequential solution to the same problem (e.g., **pfind_all()** vs. **find()**); §42.4.7.
- [20] Sometimes, a sequential solution is simpler and faster than a concurrent solution; §42.4.7.

## Chapter 43: The C Standard Library

> C is a strongly typed, weakly checked language.
>
> - D. M. Ritchie

- Introduction
- Files
- The printf() Family
- C-Style Strings
- Memory
- Date and Time
- Etc.
- Advice

### 43.1 Introduction

The standard library for the C language is with very minor modifications incorporated into the C++ standard library. The C standard library provides quite a few functions that have proven useful over the years in a wide variety of contexts – especially for relatively low-level programming.

There are more C standard-library functions than are presented here; see a good C textbook, such as “Kernighan and Ritchie” [Kernighan,1988] or the ISO C standard [C,2011], if you need to know more.

### 43.2 Files

The `<stdio>` I/O system is based on files. A file (a `FILE*`) can refer to a file or to one of the standard input and output streams: stdin, stdout, and stderr. The standard streams are available by default; other files need to be opened:

### File Open and Close

| Function | Description |
| --- | --- |
| `f=fopen(s,m)` | Open a file stream for a file named s with the mode m. f is the `FILE*` for the opened file if successful or nullptr. |
| `x=fclose(f)` | Close file stream f; return 0 if successful. |

A file opened with fopen() must be closed by fclose() or the file will remain open until the operating system closes it. If that is a problem (is considered a leak), use an fstream (§38.2.1).

A mode is a C-style string containing one or more characters specifying how a file is to be opened (and used after opening):

### File Modes

| Mode | Description |
| --- | --- |
| `"r"` | Reading |
| `"w"` | Writing (discard previous contents) |
| `"a"` | Append (add at end) |
| `"r+"` | Reading and writing |
| `"w+"` | Reading and writing (discard previous contents) |
| `"b"` | Binary; use together with one or more other modes |

There may be (and usually are) more options on a specific system. For example, x is sometimes used to mean “the file must not exist before this open operation.” Some options can be combined, for example, `fopen("foo", "rb")` tries to open a file called foo for binary reading. The I/O modes should be the same for stdio and iostreams (§38.2.1).

### 43.3 The printf() Family

The most popular C standard library functions are the output functions. However, I prefer iostreams because that library is type-safe and extensible. The formatted output function, printf(), is widely used (also in C++ programs) and widely imitated in other programming languages:

| Function | Description |
| --- | --- |
| `n=printf(fmt,args)` | Print the format string fmt to stdout, inserting the arguments args as appropriate. |
| `n=fprintf(f,fmt,args)` | Print the format string fmt to file f, inserting the arguments args as appropriate. |
| `n=sprintf(s,fmt,args)` | Print the format string fmt to the C-style string s, inserting the arguments args as appropriate. |

For each version, n is the number of characters written or a negative number if the output failed.

The return value from printf() is essentially always ignored.

The declaration of printf() is:

```c
int printf(const char* format, ...);
```

In other words, it takes a C-style string (typically a string literal) followed by an arbitrary number of arguments of arbitrary type. The meaning of those “extra arguments” is controlled by conversion specifications, such as %c (print as character) and %d (print as decimal integer), in the format string. For example:

```c
int x = 5;
const char* s = "Pedersen";
printf("the value of x is '%d' and the value of s is '%s'\n", x, s);
```

A character following a % controls the handling of an argument. The first % applies to the first “extra argument” (here, %d applies to x), the second % to the second “extra argument” (here, %s applies to s), and so on. In particular, the output of that call to printf() is the value of x is ‘5’ and the value of s is ‘Pedersen’ followed by a newline.

In general, the correspondence between a % conversion directive and the type to which it is applied cannot be checked, and when it can, it usually is not. For example:

```c
printf("the value of x is '%s' and the value of s is '%s'\n", x, s); // oops
```

The set of conversion specifications is quite large (and growing over the years) and provides a great degree of flexibility. Various systems support options beyond the ones offered by the C standard.

See also the set of options used for strftime() formatting (§43.6). Following the %, there may be:

- an optional minus sign that specifies left-adjustment of the converted value in the field;
- an optional plus sign that specifies that a value of a signed type will always begin with a + or - sign;
- an optional zero that specifies that leading zeros are used for padding of a numeric value. If - or a precision is specified this 0 is ignored;
- an optional # that specifies that floating-point values will be printed with a decimal point even if no nonzero digits follow, that trailing zeros will be printed, that octal values will be printed with an initial 0, and that hexadecimal values will be printed with an initial 0x or 0X;
- an optional digit string specifying a field width; if the converted value has fewer characters than the field width, it will be blank-padded on the left (or right, if the left-adjustment indicator has been given) to make up the field width; if the field width begins with a zero, zero-padding will be done instead of blank-padding;
- an optional period that serves to separate the field width from the next digit string;
- an optional digit string specifying a precision that specifies the number of digits to appear after the decimal point, for e- and f-conversion, or the maximum number of characters to be printed from a string;
- a field width or precision may be * instead of a digit string. In this case an integer argument supplies the field width or precision;
- an optional character h, specifying that a following d, i, o, u, x, or X corresponds to a (signed or unsigned) short integer argument;
- an optional pair of characters hh, specifying that a following d, i, o, u, x, or X argument is treated as a (signed or unsigned) char argument;
- an optional character l (ell), specifying that a following d, i, o, u, x, or X corresponds to a (signed or unsigned) long integer argument;
- an optional pair of characters ll (ell ell), specifying that a following d, i, o, u, x, or X corresponds to a (signed or unsigned) long long integer argument;
- an optional character L, specifying that a following a, A, e, E, f, F, g, or G corresponds to a long double argument;
- j, specifying that a following d, i, o, u, x, or X corresponds to a intmax_t or uintmax_t argument;
- z, specifying that a following d, i, o, u, x, or X corresponds to a size_t argument;
- t, specifying that a following d, i, o, u, x, or X corresponds to a ptrdiff_t argument;
- %, indicating that the character % is to be printed; no argument is used;
- c, a character that indicates the type of conversion to be applied. The conversion characters and their meanings are:
  - d: The integer argument is converted to decimal notation;
  - i: The integer argument is converted to decimal notation;
  - o: The integer argument is converted to octal notation;
  - x: The integer argument is converted to hexadecimal notation;
