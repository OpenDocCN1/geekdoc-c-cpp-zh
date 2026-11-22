# 2.7 THE SIZEOF OPERATOR

The `sizeof` operator in C is a compile-time unary operator that can be used to compute the size of its operand, which can be an expression or a data type qualifier. The `sizeof` operator returns the size of the operand in bytes. It's a handy tool when you need to know the amount of memory a particular variable or data type uses, which can be critical in systems with limited memory or when working with low-level programming. Here's the basic syntax of the `sizeof` operator:

```
sizeof(operand)
```

Let's dive deeper with some examples.

+   1. Using `sizeof` with Primitive Data Types:

```
#include <stdio.h>

int main() {
    printf("Size of int: %zu bytes\n", sizeof(int));
    printf("Size of float: %zu bytes\n", sizeof(float));
    printf("Size of char: %zu bytes\n", sizeof(char));
    printf("Size of double: %zu bytes\n", sizeof(double));

    return 0;
}
```