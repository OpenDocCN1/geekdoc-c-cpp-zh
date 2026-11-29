6. Adjacent character string literal tokens are concatenated and adjacent wide string literal tokens are concatenated.

It was a constraint violation to concatenate the two types of string literals together in C90. Character and wide string literals are treated on the same footing in C99.

The introduction of the macros for I/O format specifiers in C99 created the potential need to support concatenation of character string literals with wide string literals. These macros are required to expand to character string literals. A program that wanted to use them in a format specifier, containing wide character string literals, would be unable to do so without this change of specification.

# Other Languages

Most languages that support string concatenation require that the appropriate operator be used to specify an operation to be performed. For instance, Ada uses the character &.

# Coding Guidelines

There is the possibility, in an initializer or argument list, that a missing comma causes two unrelated string literals to be concatenated. However, this is a fault and considered to be outside the scope of these coding guidelines.

# Example

```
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

# Usage

In the visible form of the .c files 4.9% (.h 15.6%) of string literals are concatenated.

# 136 7. White-space characters separating tokens are no longer significant.

# Commentary

White-space is not part of the syntax of the C language. It is only significant in separating characters in the lexical grammar and in some contexts in the preprocessor. This statement could have equally occurred in translation phase 5.

# Other Languages

In Fortran white space is never significant.

# Example

```
#define mkstr(x) #x
char *a_space_plus_b = mkstr(a +b);
char *a_plus_b = mkstr(a+b);
```