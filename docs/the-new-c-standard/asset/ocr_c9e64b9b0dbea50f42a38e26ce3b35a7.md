# Common Implementations

Some implementations perform a modulo operation on the value of the escape sequence to ensure it is within the representable range of the type unsigned char.

# Example

```
1 unsigned char uc_1 = '\xfff';
2 signed char sc_1 = '\xff';
```

# Semantics

An integer character constant has type int.

# Commentary

A character constant is essentially a way of representing the value of a character in the execution character set in a notation that is translator independent. C does not consider a character constant to be a special case of a string literal of length one (as some other languages do).

# C++

> An ordinary character literal that contains a single c-char has type char, ...

The only visible effect of this difference in type, from the C point of view, is the value returned by sizeof. In the C++ case the value is always 1, while in C the value is the same as sizeof(int), which could have the value 1 (for some DSP chips), but for most implementations is greater than 1.

> A multicharacter literal has type int and implementation-defined value.

The behavior in this case is identical to C.

# Other Languages

In most other languages a character constant has a character type.

# Coding Guidelines

A common developer misconception is that integer character constants have type char rather than int. Apart from the C++ compatibility issue and character constants appearing as the immediate operand of the sizeof operator, it is unlikely that there will be any cascading consequences following from this misconception.

The value of an integer character constant containing a single character that maps to a single-byte execution character set is the numerical value of the representation of the mapped character interpreted as an integer.

# Commentary

This mapping can occur in one of two contexts— translation phase 1, the results of which are used during preprocessing, and during translation phase 5. There is no requirement that the two mappings be the same.

```
1 #include <stdio.h>
2 void f(void)
3 {
4     if ('a' == 97)
5         printf("'a' == 97 in translation phase 5\n");
6     if 'a' == 97
7         printf("'a' == 97 in translation phase 1\n");
8     #endif
9 #if 'a' == 97
10 #endif
11 }
```