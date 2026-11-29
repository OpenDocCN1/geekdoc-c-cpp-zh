# Example

```
1  /\\
2  * line splicing occurs before the comment is recognized
3  \*\\
4  /\\
5
6  /* ??) is a trigraph.  More importantly so is ???/
7  /
```

Except within a character constant, a string literal, or a comment, the characters // introduce a comment that includes all multibyte characters up to, but not including, the next new-line character.

# Commentary

Many comments occupy a single line. The only form of comment supported by C90 required an explicit end-of-comment delimiter. Experience showed that omission of this closing delimiter is a cause of program faults. Also source code editors often wrap long lines and the two characters needed to close a comment can generate the need to abbreviate a comment or to have to accept a wrapped line in the displayed source. This newly introduced form of commenting does not suffer from these problems.

The C preprocessor is often used as a general preprocessor for other languages. The introduction of // as a comment start sequence in C99 is likely to cause problems for some developers; for instance, Fortran format statements can contain sequences of these two characters.

# C90

Support for this style of comment is new in C99.

There are a few cases where a program's behavior will be altered by support for this style of commenting:

```
1  x = a / /* / b
2       + c;
3
4  #define f(x) #x
5
6  f(a/) + g(
7  });
```

Occurrences of these constructs are likely to be rare.

# C++

The C++ Standard does not explicitly specify the exceptions implied by the phases of translation.

# Other Languages

This style of comment is supported in BCPL, C++, Java, and many languages created in the last 10 years. Ada and Basic support the same commenting concept, they terminate at the end of line; the character sequences being used are -- and REM, respectively. Fortran has always supported this concept of commenting; source lines that contain the letter C in the fifth column are treated as comments.

# Common Implementations

Many implementations supported this style of commenting in their C90 translators.

The contents of such a comment are examined only to identify multibyte characters and to find the terminating new-line character.

# Commentary

As previously pointed out, this statement is a simplification.