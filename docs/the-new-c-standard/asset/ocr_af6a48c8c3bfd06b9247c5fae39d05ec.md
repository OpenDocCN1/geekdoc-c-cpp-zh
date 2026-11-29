# Commentary

Such an expression is a *primary-expression*. Both the form and value of an integer constant determines its type, so an integer constant is not simpler than an identifier.

474 the type is specified in the declaration of the identifier.)

# Commentary

C99 does not support the implicit declaration of any identifier. Labels may be used before they are defined, but they must still be defined.

# Common Implementations

The behavior of some implementations on encountering an identifier that has not been declared is to provide a default declaration (as well as issuing the required diagnostic). Declaring the identifier to be an object of type **int** often prevents cascading diagnostics from being generated. A more sophisticated error-recovery strategy is to examine the token immediately to the left of identifier (adding the identifier as a member of the structure or union type if it is a selection operator).

475 Types are partitioned into *object types* (types that fully describe objects), *function types* (types that describe functions), and *incomplete types* (types that describe objects but lack information needed to determine their sizes).

# Commentary

This defines the terms *object types*, *function types*, and *incomplete types*. Function types can never be transformed into another type, although a pointer-to-function type is an object type. When an incomplete type is completed, it becomes an object type. In the case of array types it is possible for its complete/incomplete status to alternate. For instance:

```
1    extern int ar[];    /* ar has an incomplete type here. */
2    void f_1(void)
3    {
4    extern int ar[10]; /* ar has a complete type here. */
5    }
6    /* ar has an incomplete type here. */
```

Structure and union types can only be completed in the same scope as the original, incomplete declaration.

# C++

> Incompletely-defined object types and the void types are incomplete types (3.9.1).

So in C++ the set of incomplete types and the set of object types overlap each other.

> An object type is a (possibly cv-qualified) type that is not a function type, not a reference type, and not a void type.

A sentence in the C++ Standard may be word-for-word identical to one appearing in the C Standard and yet its meaning could be different if the term *object type* is used. The aim of these C++ subclasses is to point out such sentences where they occur.

# Other Languages

Many languages only have object types. Some languages support pointers to function types, but don't necessarily refer to a function definition as a function type. Incomplete types, in C, were originally needed to overcome the problems associated with defining mutually recursive structure types. Different languages handle this issue in different ways. The Java class method can be viewed as a kind of function type.





types partitioned object types incomplete types

declaration a keyword type specifier

primary-expression integer constant types 475 in list

3.9,96

3,9,9