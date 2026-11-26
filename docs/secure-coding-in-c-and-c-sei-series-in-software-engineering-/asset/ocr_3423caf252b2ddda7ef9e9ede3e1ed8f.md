Functions with parameters of type size_t often have local variables that count up to or down from that size and index into arrays, and size_t is often a good type for those variables. Similarly, variables that represent the count of elements in an array should be declared as size_t, particularly for character arrays in which the element count can be as large as the largest object that can be allocated in the system.

# ptrdiff_t

ptrdiff_t is the signed integer type of the result of subtracting two pointers and is defined in the standard header <stddef.h>.

When two pointers are subtracted, the result is the difference of the subscripts of the two array elements. The size of the result is implementation defined, and its type (a signed integer type) is ptrdiff_t. For example, given the following declarations:

```
T *p, *q;
```

for any nonvoid type T, you can write expressions such as

```
d = p - q;
```

If you declare d as

```
ptrdiff_t d;
```

the preceding assignment should behave properly when compiled with any standard C compiler. If you declare d as some other integer type, such as

```
int d;
```

the assignment might provoke a warning from the compiler, or worse, silently truncate the assigned value at runtime, for example, if ptrdiff_t were an alias for long long int for that implementation.

The lower and upper limits of ptrdiff_t are defined by PTRDIFF_MIN and PTRDIFF_MAX respectively. The minimum acceptable limits defined by the C Standard are

```
PTRDIFF_MIN -65535
PTRDIFF_MAX +65535
```

These limits require that any 16-bit implementation must have at least a 17-bit ptrdiff_t to represent all possible differences of 16-bit pointers.

Although the standard does not explicitly guarantee that sizeof (ptrdiff_t) equals sizeof (size_t), it typically is the case on 32-bit or 64-bit implementations. This may seem somewhat surprising because a signed integer type may not be able to represent the difference between two pointers on such a system.

For example, on a system that supports objects up to 2^32 - 1 bytes, the sizeof operator can yield values only from 0 to 2^32 - 1, so 32 bits are sufficient. However, pointer subtraction for pointers to elements of an array of 2^32 - 1 bytes could yield values from -(2^32 - 1) to +(2^32 - 1). Consequently, ptrdiff_t would have to be at least 33 bits to represent all possible differences. However, C allows an implementation in which ptrdiff_t is 32 bits by making it undefined behavior if the result of subtracting two pointers is not representable in an object of type ptrdiff_t. In most cases, a ptrdiff_t overflow on a two's complement machine with quiet wraparound on overflow does not affect the result of the operation. To program securely, you should carefully consider the consequences of your operation when the subtraction of two pointers may result in such large values.

# intmax_t and uintmax_t

intmax_t and uintmax_t are integer types with the greatest width and can represent any value representable by any other integer types of the same signedness. Among other applications, intmax_t and uintmax_t can be used for formatted I/O on programmer-defined integer types. For example, given an implementation that supports 128-bit unsigned integers and provides a uint_fast128_t type, a programmer may define the following type:

```
typedef uint_fast128_t mytypedef_t;
```

This creates a problem with using these types with formatted output functions, such as printf(), and formatted input functions, such as scanf(). For example, the following code prints the value of x as an unsigned long long, even though the value is of a programmer-defined integer type:

Click here to view code image

```
mytypedef_t x;
printf("%llu", (unsigned long long) x);
```