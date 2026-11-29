
### Common Implementations

Many implementations write the output of the preprocessor to a file to be read back in by the next phase. Ensuring that declarations and statements retain the same line number as they had in the source file allows more specific diagnostic messages to be produced. To achieve this effect, some implementations convert preprocessing directives to blank lines, while others insert #line directives.

- 5. Each source character set member and escape sequence in character constants and string literals is converted to the corresponding member of the execution character set;

### Commentary

The execution character set is used by the host on which the translated program will execute. Up until this phase characters have been represented using the physical-to-source character set mapping that occurred in translation phase 1.

The translation and execution environments may, or may not, use the same values for character set members. This conversion relies on implementation-defined behavior. In the case of escape sequences, an implementation is required to use the value specified (provided this value is representable in the type char). For instance, the equality '\07' == 7 is true, independent of whether any member of the basic execution character set maps to the value seven. This issue is discussed in DR #040g8.

### Common Implementations

Probably the most commonly used conversion uses the values specified in the Ascii character set. Some mainframe hosted implementations continue to use EBCDIC.

### Coding Guidelines

Differences between the values of character set members in the translation and execution environments become visible if a relationship exists between two expressions, one appearing in a #if preprocessing directive and the other as a controlling expression. This issue is discussed elsewhere.

### Example

```c
1    void f(void)
2    {
3        char ch = 'a';
4        char dollar = '$';
5    }
```

The integer character constant 'a' is converted to its execution time value. It may have an Ascii value in the source character set and an EBCDIC value in the execution character set. The $ character will have been mapped to the source character set in translation phase 1. In the following example it can be mapped back to the $ character if the implementation so chooses.

```c
1    #if ('a' == 97) && ('Z' == 90)
2    #define PREPROCESSOR_USES_ASCII 1
3    #else
4    #define PREPROCESSOR_USES_ASCII 0
5    #endif
6
7    _Bool ascii_execution_character_set(void)
8    {
9        return ('a' == 97) && ('Z' == 90);
10   }
```

if there is no corresponding member, it is converted to an implementation-defined member other than the null (wide) character.7)

translation phase 5

214 execution character set members

116 translation phase 1

570 character constant

571 execution character set

572 execution character set

573 hexadecimal digits

574 footnote 141

corresponding member if no...

### Commentary

All source character set members and escape sequences, which have no corresponding execution character set member, may be converted to the same member, or they may be converted to different members. The behavior is required to be documented.

The null character is special in that it is used to terminate string literals. It is possible for a string literal to contain a null character through the use of an escape sequence, but such an occurrence has to be explicitly created by the developer. It is never added by the implementation.

### C90

The C90 Standard did not contain this statement. It was added in C99 to handle the fact that the UCN notation supports the specification of numeric values that may not represent any specified (by ISO 10646) character.

ISO 10646 2b

### C++

> The values of the members of the execution character sets are implementation-defined, and any additional members are locale-specific.

2.2p3

C++ handles implementation-defined character members during translation phase 1.

translation phase 1

### Common Implementations

Most implementations simply convert escape sequences to their numerical value. There is no check that the value maps to a character in the execution character set. Characters in the source character set, which are not in the execution character set, are often mapped to the value used to represent that value in the translation environment.

### Coding Guidelines

Why would source code contain an instance of a source character or escape sequence that did not have a corresponding member in the execution character set? The usage could be because of a fault in the program (and therefore outside the scope of these coding guidelines), or existing source is being ported to a new environment that does not support it.

Use of members of an extended character set is by its very nature dependent on particular environments. Porting source that contains such character usage does not fall within the scope of these guidelines.

extended character set

### Example

```c
char g_c = '$';
char my_address = "derek@99.C.ISO.Earth";

char e_c = '\007';

#if '0' == 64
char *char_set = "ASCII";
#else
char *char_set = "EBCDIC ;-)";
#endif
```

translation phase 6

## 6. Adjacent string literal tokens are concatenated.

6. Adjacent character string literal tokens are concatenated and adjacent wide string literal tokens are concatenated.

It was a constraint violation to concatenate the two types of string literals together in C90. Character and wide string literals are treated on the same footing in C99.

The introduction of the macros for I/O format specifiers in C99 created the potential need to support concatenation of character string literals with wide string literals. These macros are required to expand to character string literals. A program that wanted to use them in a format specifier, containing wide character string literals, would be unable to do so without this change of specification.

### Other Languages

Most languages that support string concatenation require that the appropriate operator be used to specify an operation to be performed. For instance, Ada uses the character &.

### Coding Guidelines

There is the possibility, in an initializer or argument list, that a missing comma causes two unrelated string literals to be concatenated. However, this is a fault and considered to be outside the scope of these coding guidelines.

### Example

```c
#include <stdio.h>
/*
 * Assign the same value, L"ab", to three different objects.
 */
wchar_t *s_p1 = L"a" L"b",
         *s_p2 = L"a" "b",
         *s_p3 = "a" L"b";
void f(void)
{
    printf("\" \"066"); /* Offset \066, escape sequences were processed earlier. */
}
```

### Usage

In the visible form of the .c files 4.9% (.h 15.6%) of string literals are concatenated.

## 7. White-space characters separating tokens are no longer significant.

### Commentary

White-space is not part of the syntax of the C language. It is only significant in separating characters in the lexical grammar and in some contexts in the preprocessor. This statement could have equally occurred in translation phase 5.

### Other Languages

In Fortran white space is never significant.

### Example

```c
#define mkstr(x) #x
char *a_space_plus_b = mkstr(a +b);
char *a_plus_b = mkstr(a+b);
```

preprocessing token converted to token

identifier 1st placed by 5

Each preprocessing token is converted into a token.

### Commentary

These are the tokens seen by the C language parser (the same conversion also occurs within #if preprocessing directives). It is possible for a preprocessing token to not be convertible to a token. For instance, in:

pp-number 2nd syntax

1.2.3.4.5 is a pp-number

```c
    1  float f = 1.2.3.4.5;
```

1.2.3.4.5 is a valid preprocessing token; it is a pp-number. However, it is not a valid token.

Preprocessing tokens that are skipped as part of conditional compilation need never be converted to tokens (because they never make it out of translation phase 4).

```c
    1  #if 0
    2  float f = 1.2.3.4.5; /* Never converted. */
    3  #endif
```

A preprocessing token that cannot be converted to a token is likely to cause a diagnostic to be issued. At the very least, there will be a syntax violation. It is a quality-of-implementation issue as to whether the translator issues a diagnostic for the failed conversion.

### Other Languages

Few other language contain a preprocessor. Any problems associated with creating a token are directly caused by the sequence of input characters.

The resulting tokens are syntactically and semantically analyzed and translated as a translation unit.

syntactically analyzed

### Commentary

This is what the bulk of the standard's language clause is concerned with.

### Common Implementations

This is the phase where the executable code usually gets generated.

source files 1/9

Luo, Chen, and Yu[^801] found that an equation of the form L^x, where L is the number of bytes in the source file (i.e., header file contents are not included) and x some constant, provided a good estimate for the elapsed time needed to translate a source file (an x value of approximately 0.66 was found for GCC 3.4.2) and to link it (an x value of approximately 0.1 was found for GCC).

### Coding Guidelines

Coding guidelines are not just about how the semantics phase of translation processes its input. Previous phases of translation are also important, particularly preprocessing. The visible source, the input to translation phase 1, is probably the most important topic for coding guidelines.

## 8. All external object and function references are resolved.

translation phase 8

### Commentary

This resolution is normally carried out by a program commonly known as a linker. Although the standard says nothing about what such resolution means its common usage (in linker terminology) is that references to declarations are made to refer to their corresponding definitions.

### C++

The C translation phase 8 is numbered as translation phase 9 in C++ (in C++, translation phase 8 specifies the instantiation of templates).
