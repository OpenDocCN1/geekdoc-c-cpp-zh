
![](img/aa7147a8c7a0970cf5a25dba4ca89db6_1056_0.png)

The version of C that is used today is still mostly C89 (as described in the second edition of K&R), and that's what we are describing here. There is still some Classic C in use and some C99, but that should not cause you any problems when you know C++ and C89.

Both C and C++ were "born" in the Computer Science Research Center of Bell Labs in Murray Hill, New Jersey (for a while, my office was a couple of doors down and across the corridor from those of Dennis Ritchie and Brian Kernighan):

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_1056_1.png)

Both languages are now defined/controlled by ISO standards committees. For each, many supported implementations are in use. Often, an implementation supports both languages with the desired language chosen by a compiler switch or a source file suffix. Both are available on more platforms than any other language. Both were primarily designed for and are now heavily used for hard system programming tasks, such as

- Operating system kernels
- Device drivers
- Embedded systems
- Compilers
- Communications systems

There are no performance differences between equivalent C and C++ programs.

Like C++, C is very widely used. Taken together, the C/C++ community is the largest software development community on earth.

## 27.1.1 C/C++ compatibility

It is not uncommon to hear references to “C/C++.” However, there is no such language, and the use of “C/C++” is typically a sign of ignorance. We use “C/C++” only in the context of C/C++ compatibility issues and when talking about the large shared C/C++ technical community.

C++ is largely, but not completely, a superset of C. With a few very rare exceptions, constructs that are both C and C++ have the same meaning (semantics) in both languages. C++ was designed to be “as close as possible to C, but no closer”:

- For ease of transition
- For coexistence

Most incompatibilities relate to C++’s stricter type checking.

An example of a program that is legal C but not C++ is one that uses a C++ keyword that is not a C keyword as an identifier (see §27.3.2):

```
int class(int new, int bool); /* C, but not C++ */
```

Examples where the semantics differ for a construct that is legal in both languages are harder to find, but here is one:

```
int s = sizeof('a'); /* sizeof(int), often 4 in C and 1 in C++ */
```

The type of a character literal, such as "a", is int in C and char in C++. However, for a char variable ch we have sizeof(ch)==1 in both languages.

Information related to compatibility and language differences is not exactly exciting. There are no new neat programming techniques to learn. You might like printf() (§27.6), but with that possible exception (and some feeble attempts at geek humor), this chapter is bone dry. Its purpose is simple: to allow you to read and write C if you need to. This includes pointing out the hazards that are obvious to experienced C programmers, but typically unexpected by C++ programmers. We hope you can learn to avoid those hazards with minimal grief.

Most C++ programmers will have to deal with C code at some point or another, just as most C programmers will have to deal with C++ code. Much of what we describe in this chapter will be familiar to most C programmers, but some will be considered “expert level.” The reason for that is simple: not everyone agrees about what is “expert level” and we just describe what is common in real-world code. Maybe understanding compatibility issues can be a cheap way of gaining an unfair reputation as a “C expert.” But do remember: real expertise is in the use of language (in this case C), rather than in understanding esoteric language rules (as are exposed by considering compatibility issues).

## References

- ISO/IEC 9899:1999. Programming Languages – C. This defines C99; most implementations implement C89 (often with a few extensions).
- ISO/IEC 9899:2011. Programming Languages – C. This defines C11.
- ISO/IEC 14882:2011. Programming Languages – C++.
- Kernighan, Brian W., and Dennis M. Ritchie. The C Programming Language. Prentice Hall, 1988. ISBN 0131103628.
- Stroustrup, Bjarne. “Learning Standard C++ as a New Language.” C/C++ Users Journal, May 1999.
- Stroustrup, Bjarne. “C and C++: Siblings”, “C and C++: A Case for Compatibility”, and “C and C++: Case Studies in Compatibility.” The C/C++ Users Journal, July, Aug., and Sept. 2002.

The papers by Stroustrup are most easily found on my publications home page.

## 27.1.2 C++ features missing from C

From a C++ perspective, C (i.e., C89) lacks a lot of features, such as

- Classes and member functions
  - Use struct and global functions.
- Derived classes and virtual functions
  - Use structs, global functions, and pointers to functions (§27.2.3).
- Templates and inline functions
  - Use macros (§27.8).
- Exceptions
  - Use error codes, error return values, etc.
- Function overloading
  - Give each function a distinct name.
- new/delete
  - Use malloc()/free() and separate initialization/cleanup code.
- References
  - Use pointers.
- const, constexpr, or functions in constant expressions
  - Use macros.
- bool
  - Use int.
- static_cast, reinterpret_cast, and const_cast
  - Use C-style casts, e.g., (int)a rather than static_cast<int>(a).

Lots of useful code is written in C. So this list should remind us that no one language feature is absolutely necessary. Most language features – even most C language features – are there for the convenience (only) of the programmer. After all, given sufficient time, cleverness, and patience, every program can be written in assembler. Note that because C and C++ share a machine model that is very close to the real machine, they are well suited to emulate varieties of programming styles. The rest of this chapter explains how to write useful programs without those features. Our basic advice for using C is:

- Emulate the programming techniques that the C++ features were designed to support with the facilities provided by C.
- When writing C, write in the C subset of C++.
- Use compiler warning levels that ensure function argument checking.
- Use lint for large programs (see §27.2.2).

Many of the details of C/C++ incompatibilities are rather obscure and technical. However, to read and write C, you don't actually have to remember most of those:

- The compiler will remind you when you are using a C++ feature that is not in C.
- If you follow the rules above, you are unlikely to encounter anything that means something different in C from what it means in C++.

With the absence of all those C++ facilities, some facilities gain importance in C:

- Arrays and pointers
- Macros
- typedef (the C and C++98 equivalent to simple using declarations; see §20.5, §A.16)
- sizeof
- Casts

We give examples of a few such uses in this chapter.

I introduced the // comments into C++ from C's ancestor BCPL when I got really fed up with typing /* ... */ comments. The // comments are accepted by most C dialects including C99 and C11, so it is probably safe just to use them. Here, we will use /* ... */ exclusively in examples meant to be C. C99 and C11 introduced a few more C++ features (as well as a few features that are incompatible with C++), but here we will stick to C89, because that's far more widely used.

## 27.1.3 The C standard library

Naturally, a C++ library facility that depends on classes and templates is not available in C. This includes

- vector
- map
- set
- string
- The STL algorithms: e.g., sort(), find(), and copy()
- iostreams
- regex

For these, there are often C libraries based on arrays, pointers, and functions to help compensate. The main parts of the C standard library are

- <stdlib.h>: general utilities (e.g., malloc() and free()); see §27.4)
- <stdio.h>: standard I/O; see §27.6
- <string.h>: C-style string manipulation and memory manipulation; see §27.5
- <math.h>: standard floating-point mathematical functions; see §24.8
- <errno.h>: error codes for <math.h>; see §24.8
- <limits.h>: sizes of integer types; see §24.2
- <time.h>: date and time; see §26.6.1
- <assert.h>: debug assertions; see §27.9
- <ctype.h>: character classification; see §11.6
- <stdbool.h>: Boolean macros

For a complete description, see a good C textbook, such as K&R. All of these libraries (and header files) are also available in C++.

## 27.2 Functions

In C:

- There can be only one function of a given name.
- Function argument type checking is optional.
- There are no references (and therefore no pass-by-reference).
- There are no member functions.
- There are no inline functions (except in C99).
- There is an alternative function definition syntax.

Apart from that, things are much as you are used to in C++. Let us explore what that means.

## 27.2.1 No function name overloading

Consider:

```
void print(int);             /* print an int */
void print(const char *);    /* print a string */ /* error! */
```

The second declaration is an error because there cannot be two functions with the same name. So you'll have to invent a suitable pair of names:
