# Coding Guidelines

The type of a constant, unlike object types, can vary between implementations. For instance, the integer constant 40000 can have either the type int or long int. The suffix on the integer constant 40000U only ensures that it has one of the listed unsigned integer types. The coding guideline issues associated with the possibility that the type of a constant can vary between implementations is discussed elsewhere.

# 6.4.4.1 Integer constants

```
825
integer-constant:
    decimal-constant integer-suffix_opt
    octal-constant integer-suffix_opt
    hexadecimal-constant integer-suffix_opt

decimal-constant:
    nonzero-digit
    decimal-constant digit

octal-constant:
    0
    octal-constant octal-digit

hexadecimal-constant:
    hexadecimal-prefix hexadecimal-digit
    hexadecimal-constant hexadecimal-digit

hexadecimal-prefix: one of
    0x 0X

nonzero-digit: one of
    1 2 3 4 5 6 7 8 9

octal-digit: one of
    0 1 2 3 4 5 6 7

hexadecimal-digit: one of
    0 1 2 3 4 5 6 7 8 9
    a b c d e f
    A B C D E F

integer-suffix:
    unsigned-suffix long-suffix_opt
    unsigned-suffix long-long-suffix
    long-suffix unsigned-suffix_opt
    long-long-suffix unsigned-suffix_opt

unsigned-suffix: one of
    u U

long-suffix: one of
    l L

long-long-suffix: one of
    ll LL
```

# Commentary

Integer constants are created in translation phase 7 when the preprocessing tokens pp-number are converted into tokens denoting various forms of constant. Integer-constants always denote positive values. The character sequence -1 consists of the two tokens { -, 1}, a constant expression.

An integer-suffix can be used to restrict the set of possible types the constant can have, it also specifies the lowest rank an integer constant may have (which for ll or LL leaves fewer further possibilities). The U, or u, suffix indicates that the integer constant is unsigned.

All translation time integer constants are nonnegative. The character sequence -1 consists of the token sequence unary minus followed by the decimal-constant 1. Support for translation time negative constants