A full expression is an expression that is not part of another expression or of a declarator.

# Commentary

This defines the term full expression. While the term may only be used once outside of this C paragraph, it can be of use in disambiguating what is meant during conversations between developers. Developers often use the shorter term expression. However, this term might also be applied to individual arguments in a function call, or an array index. The terms top-level expression or outer most expression are sometimes used to refer to what the C Standard calls a full expression. A component of an expression is often referred to as a subexpression. An expression that is part of a declarator is included within the definition of a full declarator.

The subexpression x+y is said to be a common subexpression of x+y + a[x+y] (it may also be a CSE of other expressions, provided the values of x and y are unchanged).

# C++

A full-expression is an expression that is not a subexpression of another expression.

The C++ Standard does not include declarators in the definition of a full expression. Source developed using a C++ translator may contain declarations whose behavior is undefined in C.

```
int i;
void f(void)
{
    int a[i++][i++]; /* undefined behavior */
    // a sequence point between modifications to i
}
```

Each of the following is a full expression:

# Commentary

These are all of the contexts in which an expression, that needs to be evaluated during program execution, can occur:

# C++

The C++ Standard does not enumerate the constructs that are full expressions.

Table 1713.1: Occurrence of full expressions in various contexts (as a percentage of all full expressions). Based on the translated form of this book's benchmark programs.

| Context of Full Expression | Occurrence | Context of Full Expression | Occurrence |
|---|---|---|---|
| expression statement | 65.9 | for expr-1 | 1.6 |
| if controlling expression | 16.4 | for controlling expression | 1.5 |
| return expression | 6.2 | for clause-1 | 1.5 |
| object declaration initializer | 4.2 | switch controlling expression | 0.6 |
| while controlling expression | 2.1 | | |

This is the complete expression appearing between braces, not the individual comma-separated expressions.