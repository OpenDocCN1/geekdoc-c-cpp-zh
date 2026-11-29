
## Example

```
extern int a[];

void f(void *p)
{
    if (a+1 > p) /* Constraint violation. */
    ;
    if (a+1 > a+2) /* Does not affect the conformance status of the program. */
    ;
}
```

## Semantics

If both of the operands have arithmetic type, the usual arithmetic conversions are performed.

## Commentary

This may also cause the integer promotions to be performed.

## Common Implementations

The comparison (the term relational is not usually used by developers) instructions on some processors can operate on operands of various widths, provided both widths are the same (e.g., those on the Intel x86 processor family can operate on 8-, 16-, or 32-bit operands). If both operands have the same type before the usual arithmetic conversions, an implementation may choose to make use of such instructions.

## Coding Guidelines

The relational operators produce some of the most unexpected results from developers' point of view. The root cause of the unexpected behavior is invariably a difference in the sign of the types after the integer promotions of the operands. Following the guideline recommendation specifying the use of a single integer type reduces the possibility of this unexpected behavior occurring. However, the use of typedef names from the standard header, or third-party libraries (or even the use of some operators), can cause of a mixture of signed types to appear as operands.

The types of the two operands in a relational-expression, after the integer promotions are performed on each of them, shall both be either signed or both unsigned.

## Example

```
#include <stdio.h>

extern int glob;

void f(void)
{
    if (glob > sizeof(glob))
    if (glob < (int)sizeof(glob))
        printf("glob has a negative value\n");
    else
        printf("glob has a positive value\n");
    else if (glob != 0)
        printf("glob has at most 66.66...% chance of being negative\n");
}
```

## 1203 For the purposes of these operators, a pointer to an object that is not an element of an array behaves the same as a pointer to the first element of an array of length one with the type of the object as its element type.

### Commentary

The same sentence appears elsewhere in the standard and the issues are discussed here.

### C++

This wording appears in 5.7p4, Additive operators, but does not appear in 5.9, Relational operators. This would seem to be an oversight on the part of the C++ committee, as existing implementations act as if the requirement was present in the C++ Standard.

## 1204 When two pointers are compared, the result depends on the relative locations in the address space of the objects pointed to.

### Commentary

Here the term address space refers to the object within which the two pointers point. It is not being used in the common usage sense of the address space of the program, which refers to all the storage locations available to an executing program. The standard does not define the absolute location of any object or subobject. However, in some cases it does define their locations relative to other subobjects (and the relational operators are about relative positions).

### C++

The C++ Standard does not make this observation.

### Common Implementations

In most implementations all objects have a location relative to all other objects in the storage used by a program. Processors rarely perform any object location-based checks on pointer values and relational operations on pointers to different storage locations (whether they currently hold an object or not) invariably return a result based on these relative locations in program storage.

### Coding Guidelines

Having provided a mechanism to index subcomponents of an object, relational operations on the values of indexing expressions is the same whether the types involved are integers or pointers.

## 1205 If two pointers to object or incomplete types both point to the same object, or both point one past the last element of the same array object, they compare equal.

### Commentary

Relational comparison of pointer values has a meaningful interpretation in C because of the language's support for arithmetic on pointer values. A more detailed specification of pointer equality is given elsewhere in the standard.

Some expressions, having pointer type, can be paired as operands of a relational operator but not as operands of the subtraction operator; for instance, given the declarations:

```
struct S {
    int mem_1;
    double mem_2[5];
    int mem_3;
    double mem_4[5];
} x,
y[10];
```

then the following pairs of expressions may appear together as operands of the relational operators, but not as operands of the subtraction operator:

```
1      x.mem_1   op   x.mem_3
2      y[1].mem_1 op   y[3].mem_3
3      y[1].mem_1 op   y[3].mem_3
4      x.mem_2[1] op   x.mem_4[1]
```

### C++

This requirement can be deduced from:

> — If two pointers p and q of the same type point to the same object or function, or both point one past the end of the same array, or are both null, then p<q and p>q both yield true and p<=q and p>=q both yield false

If the objects pointed to are members of the same aggregate object, pointers to structure members declared later compare greater than pointers to members declared earlier in the structure, and pointers to array elements with larger subscript values compare greater than pointers to elements of the same array with lower subscript values.

### Commentary

The standard does not specify a representation for pointer types, but rather some of the properties they must have. The relative addresses of members of the same structure type are specified elsewhere. This wording specifies that increasing the value of an address causes it to compare greater than the original address, provided both addresses refer to the same structure object. This requirement is not sufficient to calculate the address of subsequent members of a structure type; for instance, the expression &x.m1-sizeof(x.m1) does not take into account any padding that may occur after the member m1. There is existing source code that uses pointer arithmetic to access the members of an aggregate object; another more widespread usage is interpreting the same object using different types. This C requirement and the creation of the offsetof macro codifies existing practice.

There are two possible ordering of array elements in storage. Established practice, prior to the design of C, was for increasing index values to refer to elements ever further away from the first. This C sentence specifies this implementation behavior.

Nothing is said about the result of comparing pointers to any padding bytes. Neither is anything said about the behavior of relational operators when their operands point to different objects.

### C++

This requirement also applies in C++ (5.9p2). If the declaration of two pointed-to members are separated by an access-specifier label (a construct not available in C), the result of the comparison is unspecified.

### Other Languages

The implementation details of array types in Java is sufficiently opaque that storage for each element could be allocated on a different processor, or in contiguous storage locations on one processor.

### Coding Guidelines

Common existing practice, for C developers, is to use the less than rather than the not equal operator as a loop termination condition (see Table 1763.1). Pointer arithmetic is based on accessing the elements of an array, not its bytes. Looping through an array object using pointer arithmetic and relational operators has a fully defined behavior.

### Example

```
struct T {
    int first;
    /* Some member declarations. */
    int middle;
/* More member declarations. */
} glob;

void f(void)
{
    int *p_loc = &glob.first;

/*
   * Set all members before middle to zero.
   */
    while (p_loc < &glob.middle)
    {
        *p_loc=0;
        p_loc++;
    }
}
```

## 1207 All pointers to members of the same union object compare equal.

### Commentary

This behavior can also be deduced from pointers to the members of the same union type also pointing at the same union object and pointers to the same object comparing equal.

pointer to union members compare equal

## 1208 If the expression P points to an element of an array object and the expression Q points to the last element of the same array object, the pointer expression Q+1 compares greater than P.

### Commentary

This special case deals with pointers that do not point at the same object (but have an association with the same object).

union members start pointers compare equal

### C90

The C90 Standard contains the additional words, after those above:

*even though Q+1 does not point to an element of the array object.*

### Common Implementations

On segmented architectures incrementing a pointer past the end of a segment causes the address to wrap around to the beginning of that segment (usually address zero). If an array is allocated within such a segment, either the implementation must ensure that there is room after the array for there to be a one past the end address, or it uses some other implementation technique to handle this case (e.g., if the segment used is part of a pointer’s representation, a special *one past the end* segment value might be assigned).

on pointer segmented architecture

## 1209 In all other cases, the behavior is undefined.

### Commentary

The C relational operator model enables pointers to objects to be treated in the same way as indexes into array objects. Relational comparisons between indexes into two different array objects (that are not into subobjects of a larger object) rarely have any meaning and the standard does not define such support for pointers. Some applications do need to make use of information on the relative locations of different objects in storage. However, this usage was not considered to be of sufficient general utility for the Committee to specify a model defining the behavior.

relational pointer comparison undefined if not same object

### C90

If the objects pointed to are not members of the same aggregate or union object, the result is undefined with the following exception.
