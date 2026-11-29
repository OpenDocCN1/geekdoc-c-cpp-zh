
6  * Not allocating an even number of doubles. Suspicious?
7  */
8  return (double _Complex *)malloc(sizeof(double) * 3);
9  }
```

506 the first element is equal to the real part, and the second element to the imaginary part, of the complex component representation

## Commentary

This specification lists additional implementation details that correspond to the Fortran specification. This requirement means that complex types are implemented using Cartesian coordinates rather than polar coordinates. A consequence of the choice of Cartesian coordinates (rather than polar coordinates) is that there are four ways of representing 0 and eight ways of representing infinity (where $n$ represents some value):

| +0 + i*0 | -0 + i*0 | -0 - i*0 | +0 - i*0 |
|---|---|---|---|
| +∞ + i*n | +∞ + i*∞ | n + i*∞ | -∞ + i*∞ |
| -∞ + i*n | -∞ + i*∞ | n - i*∞ | +∞ - i*∞ |

The library functions creal and cimag provide direct access to these components.

## C++

Clause 26.2.3 lists the first parameter of the complex constructor as the real part and the second parameter as the imaginary part. But, this does not imply anything about the internal representation used by an implementation.

## Other Languages

Fortran specifies the Cartesian coordinate representation.

## Coding Guidelines

The standard specifies the representation of a complex type as a two-element array of the corresponding real types. There is nothing implementation-defined about this representation and the guideline recommendation against the use of representation information is not applicable.

One developer rationale for wanting to make use of representation information, in this case, is efficiency. Modifying a single part of an object with complex type invariably involves referencing the other part; for instance, the assignment:

```
1  val = 4.0 + I * cimag(val);
```

may be considered as too complicated for what is actually involved. A developer may be tempted to write:

```
1  *(double *)&val = 4.0;
```

as it appears to be more efficient. In some cases it may be more efficient. However, use of the address-of operator is likely to cause translators to be overly cautious, only performing a limited set of optimizations on expressions involving val. The result could be less efficient code. Also, the second form creates a dependency on the declared type of val. Until more experience is gained with the use of complex types in C, it is not possible to evaluate whether any guideline recommendation is worthwhile.

## Example

It is not possible to use a typedef name to parameterize the kind of floating-point type used in the following function.

```
1 double f(double _Complex val, _Bool first)
2 {
3 double *p_c = (double *)&val;
4
5 if (first)
6 return *p_c; /* Real part. */
7 else
8 return *(p_c + 1); /* Imaginary part. */
9 }
```

The type **char**, the signed and unsigned integer types, and the floating types are collectively called the *basic types*.<sup>33</sup>

## Commentary

This defines the term *basic types* (only used in this paragraph and footnote 34) which was also defined in C90. The term *base types* is sometimes used by developers.

## C++

The C++ Standard uses the term *basic types* three times, but never defines it:

> [Note: even if the implementation defines two or more basic types to have the same value representation, they are nevertheless different types. ]

> *The identities among certain predefined operators applied to basic types (for example, a++==a+1) need not hold for operator functions. Some predefined operators, such as +*, require an operand to be an lvalue when applied to basic types; this is not required by operator functions.*

> 174] An implicit exception to this rule are types described as synonyms for basic integral types, such as **size_t** (18.1) and **streamoff** (27.4.1).

## Coding Guidelines

This terminology is not commonly used outside of the C Standard’s Committee.

Even if the implementation defines two or more basic types to have the same representation, they are nevertheless different types.<sup>34</sup>

## Commentary

The type checking rules are independent of representation (which can change between implementations). A type is a property in its own right that holds across all implementations. For example, even though the type **char** is defined to have the same range and representation as either of the types **signed char** or **unsigned char**, it is still a different type from them.

## Other Languages

Some languages go even further and specify that all user defined types, even of scalars, are different types. These are commonly called strongly typed languages.

## Common Implementations

Once any type compatibility requirements specified in the standard have been checked, implementations are free to handle types having the same representation in the same way. Deleting casts between types having the same representation is so obvious it hardly merits being called an optimization. Some optimizers use type information when performing alias analysis—for instance, in the following definition:

```
1   void f(int *p1, long *p2, int *p3)
2   { /* ... */ }
```

It might be assumed that the objects pointed to by p1 and p2 do not overlap because they are pointers to different types, while the objects pointed to by p1 and p3 could overlap because they are pointers to the same type.

## Coding Guidelines

C does not provide any mechanism for developers to specify that two typedef names, defined using the same integer type, are different types. The benefits of such additional type-checking machinery are usually lost on the C community.

## Example

```
1   typedef int APPLES;
2   typedef int ORANGES;
3
4   APPLES  coxes;
5   ORANGES jafa;
6
7   APPLES totals(void)
8   {
9       return coxes + jafa; /* Adding apples to oranges is suspicious. */
10  }
```

509 31) The same representation and alignment requirements are meant to imply interchangeability as arguments to functions, return values from functions, and members of unions.

## Commentary

This interchangeability does not extend to being considered the same for common initial sequence purposes. The sense that references this footnote does not discuss any alignment issues. This footnote is identical to footnote 39.

Prior to C90 there were no function prototypes. Developers expected to be able to interchange arguments that had signed and unsigned versions of the same integer type. Having to cast an argument, if the parameter type in the function definition had a different signedness, was seen as counter to C's easy-going type-checking system and a little intrusive. The introduction of prototypes did not completely do away with the issue of interchangeability of arguments. The ellipsis notation specifies that nothing is known about the expected type of arguments.

Similarly, for function return values, prior to C99 it was explicitly specified that if no function declaration was visible the translator provided one. These implicit declarations defaulted to a return type of int. If the actual function happened to return the type unsigned int, such a default declaration might have returned an unexpected result. A lot of developers had a casual attitude toward function declarations. The rest of us have to live with the consequences of the Committee not wanting to break all the source code they wrote. The interchangeability of function return values is now a moot point, because C99 requires that a function declaration be visible at the point of call (a default declaration is no longer provided).

Having slid further down the slippery slope, we arrive at union types. From the efficiency point of view, having to assign a member of a union to another member, having the corresponding (unsigned) signed integer type, knowing that the value is representable, seems overly cautious. If the value is representable in both types, it is a big simplification not to have to be concerned about which member was last assigned to.

This footnote does not explicitly discuss casting pointers to the same signed/unsigned integer type. If objects of these types have the same representation and alignment requirements, which they do, and the value
