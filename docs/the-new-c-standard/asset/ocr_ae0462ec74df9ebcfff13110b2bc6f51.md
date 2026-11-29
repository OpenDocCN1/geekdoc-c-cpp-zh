# 5.2.4.1 Translation limits

**C++**
The C++ Standard does not discuss declarator parentheses nesting limits.

**Common Implementations**
Nesting of parentheses is part of the language syntax and is usually implemented with a table-driven syntax analyzer. The same implementation details as nesting of blocks applies. The nesting of parentheses can occur within a nested block, slightly increasing the chances of reaching an internal implementation limit.

> 63 nesting levels of parenthesized expressions within a full expression

**Commentary**
While it is possible to keep within this limit in an expression containing one instance of every operator (C contains 47 unique operators), an expression containing more than one instance of two operators may need to exceed this limit—for instance, `((( (a0/x+a1)/(x+a2)/(x+a3)/(x+a4)/(x+a5)/x+... .`
This limit is rarely reached except in automatically generated code. Even then it is rare.

C90
31 nesting levels of parenthesized expressions within a full expression

**C++**
The following is a non-normative specification.

> Nesting levels of parenthesized expressions within a full expression [256]

**Common Implementations**
The same implementation details as nesting of declarators applies, with the difference that nesting of expressions is more common and likely to be deeper.

**Coding Guidelines**
Although some uses of parentheses may be technically redundant, they may be used to simplify the visual appearance of an expression, or to divide an expression into meaningful chunks. While minimizing the number of parentheses in an expression may be an interesting mathematical problem, minimization is not a desirable goal when writing source code. The top priority when considering the use of parentheses should always be comprehensibility of the resulting expression.

```
```
1  ((((a0 * x * a1) * x * a2) * x * a3) * x * a4) * x * a5) * x * a6
2  a * (b * c << (d * (e * f & (g ^ (h | (( && (j |) [k_1 ? k_2 : (l = (m , n )))))))))));
```
```

The issue of expression complexity is discussed elsewhere.

> 63 significant initial characters in an internal identifier or a macro name (each universal character name or extended source character is considered a single character)

**Commentary**
An internal identifier is one whose name is never visible outside of the source file in which it is declared. Because it is not necessary to worry about external representation issues, it is possible to count one UCN as one character.

This limit may be reached in automatically generated code.
This minimum limit may be increased in a future revision of the standard.

C90