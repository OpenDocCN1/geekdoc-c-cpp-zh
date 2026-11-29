# **Commentary**

This C paragraph defines the term *composite type*, which are rarely talked about outside of C Standards-related discussions. Composite types arise because C allows multiple declarations, in some circumstances, of the same object or function. Two declarations of the same identifier only need be compatible; neither are they required to be token-for-token identical. In practice composite types are applied to types occurring in the same translation unit. There is no construction of composite types across translation units.

# **C++**

644 array composite type

One of the two types involved in creating composite types in C is not supported in C++ (function types that don't include prototypes) and the C++ specification for the other type (arrays) is completely different from C.

Because C++ supports operator overloading type qualification of pointed-to types is a more pervasive issue than in C (where it only has to be handled for the conditional operator). The C++ Standard defines the concept of a *composite pointer type* (5.9p2). This specifies how a result type is constructed from pointers to qualified types, and the null pointer constant and other pointer types.

132c conditional operator pointer to qualified types

# **Other Languages**

In most languages two types can only be compatible if they are token-for-token identical, so the need for a composite type does not usually occur.

# **Coding Guidelines**

If the guideline recommendation specifying a single point of declarations is followed, a composite type will only need to be created in one case—in the translation unit that defines an object, or function, having external linkage.

422.1 identifier declared in one file

# **Example**

Assume the type **int** is the type that all enumerated types are compatible with:

```
```c
1    enum ET {r, w, b};
2    extern enum ET obj;
3    extern int obj;
```
```

Possible composite type are the enumeration, ET, or the basic type **int**.

643 it is a type that is compatible with both of the two types and satisfies the following conditions:

# **Commentary**

A composite type is formed by taking all the available information from both type declarations to create a type that maximizes what is known. The specification in the standard lists the properties of the composite type in relation to the two types from which it is created. It is not a set of rules to follow in constructing such a type. The possible composite types meeting the specification is not always unique.

644 array composite type

+   644 — If one type is an array of known constant size, the composite type is an array of that size;

541 known constant size

# **Commentary**

For them to be compatible, the other array would have to be an incomplete array type. In this case encountering a declaration of known constant size also completes the type.

# **C90**

> > If one type is an array of known size, the composite type is an array of that size;

Support for arrays declared using a nonconstant size is new in C99.