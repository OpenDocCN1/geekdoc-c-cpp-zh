
defined with the spelling of keywords or the name __func__. It also enables a translator to have an identifier name and type predefined internally, ready to be used when this reserved identifier is encountered. Translation phase 5 is also where characters get converted to their corresponding members in the execution character set, an essential requirement for spelling a function name. In many implementations the function name written to the object file, or program image, is different from the one appearing in the source. This translation phase 5 requirement ensures that it is not any modified name that is used.

![](img/6ea6e31db55f4232776e312caa41a33e_811_0.png)

## Example

```
#include <stdio.h>
#define __func__ __CNIF__
#define __CNIF__ "g"
void f(void)
{
/*
 * The implicit declaration does not appear until after preprocessing.
 * So there is no declaration 'static const char __func__[] = "f";'
 * visible to the preprocessor (which would result in __func__ being
 * mapped to __CNIF__ and 'f' rather than 'g' being output).
 */
printf("Name of function is %s\n", __CNIF__);
}
```

## EXAMPLE Consider the code fragment:

```
#include <stdio.h>
void myfunc(void)
{
printf("s\n", __func__);
/* ... */
}
```

Each time the function is called, it will print to the standard output stream:

## myfunc

## Commentary

This assumes that the standard output stream is not closed (in which case the behavior would be undefined).

## Forward references: function definitions (6.9.1).

61) Since the name __func__ is reserved for any use by the implementation (7.1.3), if any other identifier is explicitly declared using the name __func__, the behavior is undefined.

## Commentary

The name is reserved because it begins with two underscores. The fact that the standard defines an interpretation for this name in the identifier name space in block scope does not give any license to the developer to use it in other name spaces or at file scope. This name is still reserved for use in other name spaces and scopes.

## C90

Names beginning with two underscores were specified as reserved for any use by the C90 Standard. The following program is likely to behave differently when translated and executed by a C99 implementation.

```
#include <stdio.h>
int main(void)
{
    int __func__ = 1;
}
printf("%d\n", __func__);
}
```

## C++

Names beginning with __ are reserved for use by a C++ implementation. This leaves the way open for a C++ implementation to use this name for some purpose.

## 6.4.3 Universal character names

```
universal-character-name:
    \u hex-quad
    \U hex-quad hex-quad

hex-quad:
    hexadecimal-digit hexadecimal-digit
    hexadecimal-digit hexadecimal-digit
```

## Commentary

It is intended that this syntax notation not be visible to the developer, when reading or writing source code that contains instances of this construct. That is, a universal-character-name aware editor displays the ISO 10646 glyph representing the numeric value specified by the hex-quad sequence. Without such editor support, the whole rationale for adding these characters to C, allowing developers to read and write identifiers in their own language, is voided.

## C99

Support for this syntactic category is new in C99.

## Other Languages

Java calls this lexical construct a UnicodeInputCharacter (and does not support the \U form, only the \u one).

## Coding Guidelines

It is difficult to imagine developers regularly using UCNs with an editor that does not display UCNs in some graphical form. A guideline recommending the use of such an editor would not be telling developers anything they did not already know.

A number of theories about how people recognize words have been proposed. One of the major issues yet to be resolved is the extent to which readers make use of whole word recognition versus mapping character sequences to sound (phonological coding). Support for UCNs increases the possibility that developers will encounter unfamiliar characters in source code. The issue of developer performance in handling unfamiliar characters is discussed elsewhere.

## Example

```
#define foo(x)
void f(void)
{
    foo("\u0123") /* Does not contain a UCN. */
6 foo(\\u0123); /* Does contain a UCN. */
7 }
```

## Constraints

A universal character name shall not specify a character whose short identifier is less than 00A0 other than 0024 ($), 0040 (@), or 0060 (`), or one in the range D800 through DFFF inclusive.

### Commentary

The ISO 10646 Standard defines the ranges 0000 through 001F, and 007F through 009F, as the 8-bit control codes (what it calls _C0_ and _C1_). Most of the UCNs with values less than 00A0 represent characters in the basic source character set. The exceptions listed enumerate characters that are in the Ascii character set, but not in the basic source character set. The ranges D800 through DBFF and DC00 through DFFF are known as the surrogate ranges. The purpose of these ranges is to allow representation of rare characters in future versions of the Unicode standard. This constraint means that source files cannot contain the UCN equivalent for any members of the basic source character set.

UCNs are not permitted to designate characters from the basic source character set in order to permit fast compilation times for C programs. For some real world programs, compilers spend a significant amount of time merely scanning for the characters that end a quoted string, or end a comment, or end some other token. Although, it is trivial for such loops in a compiler to be able to recognize UCNs, this can result in a surprising amount of overhead.

A UCN is constrained not to specify a character short identifier in the range 0000 through 0020 or 007F through 009F inclusive for the same reason: this avoids allowing a UCN to designate the newline character. Since different implementations use different control characters or sequences of control characters to represent newline, UCNs are prohibited from representing any control character.

## C++

If the hexadecimal value for a universal character name is less than 0x20 or in the range 0x7F-0x9F (inclusive), or if the universal character name designates a character in the basic source character set, then the program is ill-formed.

The range of hexadecimal values that are not permitted in C++ is a subset of those that are not permitted in C. This means that source which has been accepted by a conforming C translator will also be accepted by a conforming C++ translator, but not the other way around.

## Other Languages

Java has no such restrictions on the hexadecimal values.

## Common Implementations

Support for UCNs is new in C99. It remains to be seen whether translator vendors decide to support any UCN hexadecimal value as an extension.

## Example

```
'\\u0069\\u006E\\u006C\\u0069\\u006E\\u0067 glob; /* Constraint violation. */
```

## Description

Universal character names may be used in identifiers, character constants, and string literals to designate characters that are not in the basic character set.

### Commentary

UCNs may also appear in comments. However, comments do not have a lexical structure to them. Inside a comment character, sequences starting with \u are not treated as UCNs by a translator, although other tools may choose to do so, in this context. The mapping of UCNs in character constants and string literals to the execution character set occurs in translation phase 5.

The constraint on the range of values that a UCN may take prevents them from being used to represent keywords.

## C++

The C++ Standard also supports the use of universal character names in these contexts, but does not say in words what it specifies in the syntax (although 2.2p2 comes close for identifiers).

## Other Languages

In Java, UnicodeInputCharacters can represent any character and is mapped in lexical translation step 1. It is possible for every character in the source to appear in this form. The mapping only occurs once, so \u005cu005a becomes \u005a, not Z (005c is the Unicode value for \\ and 005a is the Unicode character for Z).

## Coding Guidelines

UCNs in character constants and string literals are used to represent characters that are output when a program is executed, or in identifiers to provide more readable source code. In the former case it is possible that UCNs from different natural languages will need to be represented. In the latter case it might be surprising if source code contained UCNs from different languages. This usage is a complex one involving issues outside of these coding guidelines (e.g., configuration management and customer requirements) and your author has insufficient experience to know whether any guideline recommendations might be worthwhile.

Some of the coding guideline issues relating to the use of characters outside of the basic execution character set are discussed elsewhere.

## Example

```
1 #include <wchar.h>
2
3 int \u0386\u0401;
4 wchar_t *hello = L"\u0580\u0901";
```

## Semantics

The universal character name \Unnnnnnnn designates the character whose eight-digit short identifier (as specified by ISO/IEC 10646) is nnnnnnnn.

### Commentary

The standard specifies how UCNs are represented in source code. A development environment may choose to provide, to developers, a visible representation of the UCN that matches the glyph with the corresponding numeric value in ISO 10646. The ISO 10646 BNF syntax for short identifiers is:

{ U | u } [{+}(xxxx | xxxxxx | xxxxxx) | {-}xxxxxxxx ]

where x represents a hexadecimal digit.
