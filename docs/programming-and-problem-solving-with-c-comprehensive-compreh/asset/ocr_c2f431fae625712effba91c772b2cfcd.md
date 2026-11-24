consists of a set of unbounded values, each of which addresses the location of a variable of a given type.

**Pointer type** A simple data type consisting of an unbounded set of values, each of **which** addresses or otherwise indicates the location of a variable of **a given** type. Among the operations defined on pointer variables are assignment and testing for equality.

Let’s begin this discussion by looking at how pointer variables are declared in C++.

# Pointer Variables

Surprisingly, the word “pointer” isn’t used in declaring pointer variables; the symbol * (asterisk) is used instead. The declaration `int* intPtr;` states that **intPtr** is a variable that can point to (that is, contain the address of) an **int** variable. Here is the syntax template for declaring pointer variables:

# PointerVariableDeclaration

```
{DataType *Variable ;
{DataType *Variable , *Variable ... ;
```

This syntax template shows two forms, one for declaring a single variable and the other for declaring several variables. In the first form, the compiler does not care where the asterisk is placed; it can be placed either to the right of the data type or to the left of the variable. Both of the following declarations are equivalent:
`int* intPtr;`
`int *intPtr;`

Although C++ programmers use both styles, we prefer the first. Attaching the asterisk to the data type name instead of the variable name readily suggests that **intPtr** is of type “pointer to int.”

According to the syntax template, if you declare several variables in one