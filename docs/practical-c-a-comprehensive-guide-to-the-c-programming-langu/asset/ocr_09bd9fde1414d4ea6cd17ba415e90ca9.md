# 2.5 UNDERSTANDING SIZE_T

In this chapter, we will explore the `size_t` type in the C programming language. `size_t` is an unsigned integer type that is used to represent the size of an object. It is typically used as the return type of the `sizeof` operator, and for array indexing and loop counting.

# What is size_t?

`size_t` is defined in several standard library headers, including `<stddef.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, and `<time.h>`. It is guaranteed to be big enough to contain the size of the biggest object your system can handle. This is typically the biggest possible array, which is also the biggest possible memory allocation.

The actual type of `size_t` is platform-dependent; a common mistake is to assume `size_t` is the same as `unsigned int`, which may not be true on platforms with a 64-bit `size_t` and a 32-bit `unsigned int`.

# Using size_t

Here are some examples of how `size_t` is used in C:

+   1. With the sizeof operator:

C:

```
size_t size = sizeof(int);
printf("Size of int: %zu bytes\n", size);
```