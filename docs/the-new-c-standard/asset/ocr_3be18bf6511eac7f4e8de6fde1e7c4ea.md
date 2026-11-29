```
4
5 void f(void)
{
7    const int loc = 2;
9    p_1 = &loc; /* The value of p_1 can be modified. */
10 }
```

# C++

The value being referred to in C is what C++ calls an *rvalue*.

> If *T* is a *non-class type*, the type of the *rvalue* is the cv-qualified version of *T*. Otherwise, the type of the *rvalue* is *T<sup>(39)</sup>*.

> 49) In C++ class rvalues can have cv-qualified types (because they are objects). This differs from ISO C, in which non-lvalues never have cv-qualified types.

Class values are objects having a structure or union type in C.

# Other Languages

Some languages give string literals their equivalent of a const qualifier, thus making it possible for values to be qualified, as well as have a type.

> otherwise, the value has the type of the lvalue.

# Commentary

Accessing an lvalue’s value does not change its type, even if there are more bits in the object representation than in the value representation. Those values that have an integer type whose rank is less than that of int may be promoted to int or some other type as a result of being the operand of some operator. But values start off with the type of the lvalue from which they were obtained.

# Other Languages

This statement is probably generic to all languages.

> If the lvalue has an incomplete type and does not have array type, the behavior is undefined.

# Commentary

In the case of array types the element type is known, which is the only information needed by a translator (to calculate the offset of the indexed element, given any index value).

> As the standard points out elsewhere, an incomplete type may only be used when the size of an object of that type is not needed.

# C++

> An lvalue (3.10) of a non-function, non-array type *T* can be converted to an *rvalue*. If *T* is an incomplete type, a program that necessitates this conversion is ill-formed.

> An lvalue or *rvalue* of type “array of *N* *T*” or “array of unknown bound of *T*” can be converted to an *rvalue* of type “pointer to *T*.”

The C behavior in this case is undefined; in C++ the conversion is ill-formed and a diagnostic is required.