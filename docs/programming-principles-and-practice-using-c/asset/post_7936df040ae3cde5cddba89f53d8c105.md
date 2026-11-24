
- 27.1 C and C++: siblings
- 27.1.1 C/C++ compatibility
- 27.1.2 C++ features missing from C
- 27.1.3 The C standard library
- 27.2 Functions
- 27.2.1 No function name overloading
- 27.2.2 Function argument type checking
- 27.2.3 Function definitions
- 27.2.4 Calling C from C++ and C++ from C
- 27.2.5 Pointers to functions
- 27.3 Minor language differences
- 27.3.1 struct tag namespace
- 27.3.2 Keywords
- 27.3.3 Definitions
- 27.3.4 C-style casts
- 27.3.5 Conversion of void*
- 27.3.6 enum
- 27.3.7 Namespaces

- 27.4 Free store
- 27.5 C-style strings
- 27.5.1 C-style strings and const
- 27.5.2 Byte operations
- 27.5.3 An example: strcpy()
- 27.5.4 A style issue
- 27.6 Input/output: stdio
- 27.6.1 Output
- 27.6.2 Input
- 27.6.3 Files
- 27.7 Constants and macros
- 27.8 Macros
- 27.8.1 Function-like macros
- 27.8.2 Syntax macros
- 27.8.3 Conditional compilation
- 27.9 An example: intrusive containers

## 27.1 C and C++: siblings

The C programming language was designed and implemented by Dennis Ritchie at Bell Labs and popularized by the book The C Programming Language by Brian Kernighan and Dennis Ritchie (colloquially known as “K&R”), which is arguably still the best introduction to C and one of the great books on programming (§22.2.5). The text of the original definition of C++ was an edit of the text of the 1980 definition of C, supplied by Dennis Ritchie. After this initial branch, both languages evolved further. Like C++, C is now defined by an ISO standard.

We see C primarily as a subset of C++. Thus, from a C++ point of view, the problem of describing C boils down to two issues:

- Describe where C isn’t a subset of C++.
- Describe which C++ features are missing in C and which facilities and techniques can be used to compensate.

Historically, modern C and modern C++ are siblings. Both are direct descendants of “Classic C,” the dialect of C popularized by the first edition of Kernighan and Ritchie’s The C Programming Language plus structure assignment and enumerations:

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_1018_0.png)

The version of C that is used almost exclusively today is C89 (as described in the second edition of K&R), and that's what we are describing here. There is still some Classic C in use and a few examples of C99, but those should not cause you any problems when you know C++ and C89.

Both C and C++ were "born" in the Computer Science Research Center of Bell Labs in Murray Hill, New Jersey (for a while, my office was a couple of doors down and across the corridor from those of Dennis Ritchie and Brian Kernighan):

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_1018_1.png)

Both languages are now defined/controlled by ISO standards committees. For each, many supported implementations are in use. Often, an implementation supports both languages with the desired language chosen by a compiler switch or a source file suffix. Both are available on more platforms than any other language. Both were primarily designed for and are now heavily used for hard system programming tasks, such as

- Operating system kernels
- Device drivers
- Embedded systems
- Compilers
- Communications systems

There are no performance differences between equivalent C and C++ programs.

Like C++, C is very widely used. Taken together, the C/C++ community is the largest software development community on earth.

### 27.1.1 C/C++ compatibility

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

The type of a character literal, such as 'a', is int in C and char in C++. However, for a char variable ch we have sizeof(ch)==1 in both languages.

Information related to compatibility and language differences is not exactly exciting. There are no new neat programming techniques to learn. You might like printf() (§27.6), but with that possible exception (and some feeble attempts at geek humor), this chapter is bone dry. Its purpose is simple: to allow you to read and write C if you need to. This includes pointing out the hazards that are obvious to experienced C programmers, but typically unexpected by C++ programmers. We hope you can learn to avoid those hazards with minimal grief.

Most C++ programmers will have to deal with C code at some point or another, just as most C programmers will have to deal with C++ code. Much of what we describe in this chapter will be familiar to most C programmers, but some will be considered “expert level.” The reason for that is simple: not everyone agrees about what is “expert level” and we just describe what is common in real-world code. Maybe understanding compatibility issues can be a cheap way of gaining an unfair reputation as a “C expert.” But do remember: real expertise is in the use of a language (in this case C), rather than in understanding esoteric language rules (as exposed by considering compatibility issues).

## References

- ISO/IEC 8989:1999. Programming Languages – C. This defines C99; most implementations implement C89 (often with a few extensions).
- ISO/IEC 14882:2003-04-01 (second edition). Programming Languages – C++. From a programmer’s point of view, this standard is identical to the 1997 version.
- Kernighan, Brian W., and Dennis M. Ritchie. The C Programming Language. Addison-Wesley, 1988. ISBN 0131103628.
- Stroustrup, Bjarne. “Learning Standard C++ as a New Language.” C/C++ Users Journal, May 1999.
- Stroustrup, Bjarne. “C and C++: Siblings”; “C and C++: A Case for Compatibility”; and “C and C++: Case Studies in Compatibility.” The C/C++ Users Journal, July, Aug., and Sept. 2002.

The papers by Stroustrup are most easily found on my publications home page.

### 27.1.2 C++ features missing from C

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
- const in constant expressions
  - Use macros.
- Declarations in for-statements and declarations as statements
  - Place all declarations at the top of a block or introduce a new block for each set of definitions.
- bool
  - Use int.
- static_cast, reinterpret_cast, and const_cast
  - Use C-style casts, e.g., (int)a rather than static_cast<int>(a).
- // comments
  - Use /* ... */ comments.

Lots of useful code is written in C, so this list should remind us that no one language feature is absolutely necessary. Most language features – even most C language features – are there for the convenience (only) of the programmer. After all, given sufficient time, cleverness, and patience, every program can be written in assembler. Note that because C and C++ share a machine model that is very close to the real machine, they are well suited to emulate varieties of programming styles.
