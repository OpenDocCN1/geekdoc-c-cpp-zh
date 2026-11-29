> The committee has deliberated and decided that more than one interpretation is reasonable.

There is no requirement on implementations to provide a definition of the type size_t that is capable of representing the number of bytes in any object that the implementation is capable of allocating storage for. It is the implementation's responsibility to ensure that the type uses for size_t internally is the same as the typedef definition of size_t in the supplied header, <stddef.h>. If these types differ, the implementation is not conforming.

A developer can define a typedef whose name is size_t (subject to the constraints covering declarations of identifiers). Such a declaration does not affect the type used by a translator as its result type for the sizeof operator.

# C++

> ... : the result of sizeof applied to any other fundamental type (3.9.1) is implementation-defined.

The C++ Standard does not explicitly specify any behavior when the operand of sizeof has a derived type. A C++ implementation need not document how the result of the sizeof operator applied to a derived type is calculated.

# Coding Guidelines

Use of the sizeof operator can sometimes produce results that surprise developers. The root cause of the surprising behavior is usually that the developer forgot that the result of the sizeof has an unsigned type (which causes the type of the other operand, of a binary operator, to be converted to an unsigned type). Developers forgetting about the unsigness of the result of a sizeof is not something that can be addressed by a guideline recommendation.

1128 EXAMPLE 1 A principal use of the sizeof operator is in communication with routines such as storage allocators and I/O systems. A storage-allocation function might accept a size (in bytes) of an object to allocate and return a pointer to void. For example:

```
extern void *alloc(size_t);
double *dp = alloc(sizeof *dp);
```

The implementation of the alloc function should ensure that its return value is aligned suitably for conversion to a pointer to double.

# Commentary

Measurements of existing source (see Table 1080.1) shows that this usage represents at most 14% of all uses of the sizeof operator.

1129 EXAMPLE 2 Another use of the sizeof operator is to compute the number of elements in an array:

```
sizeof array / sizeof array[0]
```

# Commentary

The declaration of an object having an array type may not contain an explicit value for the size, but obtain it from the number of elements in an associated initializer.

# Other Languages

Some languages provide built-in support for obtaining the bounds or the number of elements in an array. For instance, Fortran has the intrinsic functions LBOUND and UBOUND. Ada specifies the attributes first and last to return the lower and upper bounds of array, respectively.