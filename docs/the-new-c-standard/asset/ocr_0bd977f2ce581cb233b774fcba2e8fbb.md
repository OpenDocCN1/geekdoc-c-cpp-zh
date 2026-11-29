36) Since object types do not include incomplete types, an array of incomplete type cannot be constructed.

# Commentary

Object types do not include function types either. But they do include pointer-to-function types.

# C++

> Incompletely-defined object types and the void types are incomplete types (3.9.1).

The C++ Standard makes a distinction between incompletely-defined object types and the void type.

> The declared type of an array object might be an array of incomplete class type and therefore incomplete; if the class type is completed later on in the translation unit, the array type becomes complete; the array type at those two points is the same type.

The following deals with the case where the size of an array may be omitted in a declaration:

> When several “array of” specifications are adjacent, a multidimensional array is created; the constant expressions that specify the bounds of the arrays can be omitted only for the first member of the sequence.

Arrays of incomplete structure and union types are permitted in C++.

```
{
typedef struct st_0 A[4]; /* Undefined behavior */
/* May be well- or ill-formed */
typedef struct st_1 B[4]; /* Undefined behavior */
/* May be well- or ill-formed */
struct st_0 { /* nothing has changed */
    int mem; /* declaration of A becomes well-formed */
};
/* nothing has changed */
// declaration of B is now known to be ill-formed
```

# Other Languages

Most languages require that the size of the element type of the array be known at the point the array type is declared.

— A pointer type may be derived from a function type, an object type, or an incomplete type, called the referenced type.

# Commentary

This defines the terms pointer type (a term commonly used by developers) and referenced type (a term not commonly used by C developers). Pointers in C have maximal flexibility. They can point at any kind of type (developers commonly use the term pointer at).

# C++

C++ includes support for what it calls reference types (8.3.2), so it is unlikely to use the term referenced type in this context (it occurs twice in the standard). There are requirements in the C++ Standard (5.3.1p1) that apply to pointers to object and function types, but there is no explicit discussion of how they might be created.