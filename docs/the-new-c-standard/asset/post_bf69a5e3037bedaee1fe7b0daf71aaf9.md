
### Coding Guidelines

The guideline recommendation dealing with the use of representation information is applicable here.

There may be unnamed padding within a structure object, but not at its beginning.

### Commentary

Unnamed padding is needed when the next available free storage, for a member of a structure type, does not have the alignment required by the member type. Another reason for using unnamed padding is to mirror the layout algorithm used by another language, or even that used by another execution environment.

The standard does not guarantee that two structure types having exactly the same member types have exactly the same storage layout, unless they are part of a common initial sequence.

### C90

> There may therefore be unnamed padding within a structure object, but not at its beginning, as necessary to achieve the appropriate alignment.

### C++

This commentary applies to POD-struct types (9.2p17) in C++. Such types correspond to the structure types available in C.

### Other Languages

No language requires implementations to pad members so that there is no padding between them. Few language specifications call out the fact that there may be padding within structure objects.

### Common Implementations

Implementations usually only insert the minimum amount of unnamed padding needed to obtain the correct storage alignment for a member.

### Coding Guidelines

The presence of unnamed padding increases the size of a structure object. Developers sometimes order members to minimize the amount of padding that is likely to be inserted by a translator. Ordering the members by size (either smallest to largest, or largest to smallest) is a common minimization technique. This is making use of layout information and a program may depend on the size of structure objects being less than a certain value (perhaps there may be insufficient available storage to be able to run a program if this limit is exceeded). However, it is not possible to tell the difference between members that have been intentionally ordered to minimize padding, rather than happening to have an ordering that minimizes (or gets close to minimizing) padding. Consequently these coding guidelines are silent on this issue.

Unnamed padding occupies storage bytes within an object. The pattern of bits set, or unset, within these bytes can be accessed explicitly by a conforming program (using memcpy or memset library functions). They may also be accessed implicitly during assignment of structure objects. It is the values of these bytes that is a potential cause of unexpected behavior when the memcmp (amongst others) library function is used to compare two objects having structure type.

### Example

```
#include <stddef.h>
/*
 * In an implementation that requires objects to have an address that is a
 * multiple of their size, padding is likely to occur as commented.
 */
struct S_1 {
char mem_1; /* Likely to be internal padding following this member. */
long mem_2; /* Unlikely to be external padding following this member. */
};
struct S_2 {
long mem_1; /* Unlikely to be internal padding following this member. */
char mem_2; /* Likely to be external padding following this member. */
};
void f(void)
{
struct S_1 *p_s1 = malloc(4*sizeof(struct S_1));
struct S_2 *p_s2 = malloc(4*sizeof(struct S_2));
}
```

## 1425 The size of a union is sufficient to contain the largest of its members.

### Commentary

A union may also contain unnamed padding.

## 1426 The value of at most one of the members can be stored in a union object at any time.

### Commentary

This statement is a consequence of the members all occupying overlapping storage and having their first byte start at the same address. The value of any bytes of the object representation that are not part of the value representation of the member last assigned to, are unspecified.

### Other Languages

Pascal supports a construct, called a variant tag, that can be used by implementations to check that the member being read from was the last member assigned to. However, use of this construct does require that developers explicitly declare such a tag within the type definition. A few implementations perform the check suggested by the language standard. Ada supports a similar construct and implementations are required to perform execution time checks, when a member is accessed, on what it calls the discriminant (which holds information on the last member assigned to).

### Common Implementations

The RCV tool[579] performs runtime type checking and is capable of detecting some accesses (it does not distinguish between different pointer types and different integer types having the same size) where the member read is different from the last member stored in.

## 1427 A pointer to a union object, suitably converted, points to each of its members (or if a member is a bit-field, then to the unit in which it resides), and vice versa.

### Commentary

Although not worded as such, this is effectively a requirement on the implementation. A consequence of this requirement is that all members of a union type have the same offset from the start of the union, zero. A previous requirement dealt with pointer equality between different members of the same union object. This C sentence deals with pointer equality between a pointer to an object having the union type and a pointer to one of the members of such an object.

### C++

> Each data member is allocated as if it were the sole member of a struct.

### Other Languages

Strongly typed languages do not usually (Algol 68 does) provide a mechanism that returns the addresses of members of union (or structure) objects. The result of this C requirement (that all members have the same address) are not always specified, or implemented, in other languages. It may be more efficient on some processors, for instance, for members to be aligned differently (given that in many languages unions may only be contained within structure declarations and so could follow other members of a structure).

### Common Implementations

The fact that pointers to different types can refer to the same storage location, without the need for any form of explicit type conversion, is something that optimizers performing points-to analysis need to take into account.

### Coding Guidelines

The issues involved in having pointers to different types pointing to the same storage locations is discussed elsewhere.

There may be unnamed padding at the end of a structure or union.

### Commentary

The reasons why an implementation may need to add this padding are the same as those for adding padding between members. When an array of structure or union types is declared, the first member of the second and subsequent elements needs to have the same alignment as that of the first element. In:

```
union T {
    long m_1;
    char m_2[11];
};
```

it is the alignment requirements of the member types, rather than their size, that determines whether there is any unnamed padding at the end of the union type. When one member has a type that often requires alignment on an even address and another member contains an odd number of bytes, it is likely that some unnamed padding will be used.

### C++

> When applied to a class, the result is the number of bytes in an object of that class including any padding required for placing objects of that type in an array.

### Other Languages

The algorithms used to assign offsets to structure members are common to implementations of many languages, including the rationale for unnamed padding at the end. Few language definitions explicitly call out the fact that structure or union types may have unnamed padding at their end.

### Common Implementations

Most implementations use the same algorithm for assigning member offsets and creating unnamed padding for all structure and union types in a program, even when these types are anonymous (performing the analysis to deduce whether the padding is actually required is not straight-forward). Such an implementation strategy is likely to waste a few bytes in some cases. But it has the advantage that, for a given implementation and set of translator options, the same structure declarations always have the same size (there may not be any standard’s requirement for this statement to be true, but there is sometimes a developer expectation that it is true).
