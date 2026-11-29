# Other Languages

Very few languages define a function that is the equivalent of memcmp, so this is rarely an issue. However, some implementations of these languages provide an equivalent function, although such implementations do not usually go into the implications of its use.

# Coding Guidelines

Calling memcmp is making use of representation information, even though developers do not see it in that light. The guideline recommendation dealing with the use of representation information is applicable. Given that C does not contain support for objects having structure or union types as operands of the equality operators, use of memcmp has some attractions. Used in conjunction with the sizeof operator, it does not need modification when new members are added to the types. However, padding bytes do need to be taken into account.

# Commentary

604 Furthermore, x = y does not necessarily imply that x and y have the same value;

The values -0.0 and +0.0 are different values (dividing by these values results in -∞ and +∞, respectively), but they compare equal. If x and y have different integer types, there are several different cases where they can compare equal and have different values; for instance (assuming the type int is 16 bits and the type long is 32 bits), the values -1 and 0xFFFF compare equal.

For pointer types, equality is defined in terms of them pointing to the same object.

# Other Languages

The values that create this behavior in C are caused by the underlying representations used by the host processor. As such, the cases are applicable to all languages supporting the same C representations that are translated for execution on that processor.

Some languages provide more than one mechanism for comparing for equality. This issue is discussed elsewhere.

# Coding Guidelines

Modern processors have a single representation for integer zero. If the guideline recommendation dealing with comparing objects having floating-point types for equality is followed, there will not be any issues for those types.

# Example

```
1 #include <stdio.h>

2
3 extern double x, y;
4
5 void f(void)
6 {
7     if (x == y)
8         if ((1.0 / x) != (1.0 / y))
9             printf("x and y are differently signed zeros\n");
10 }

11
12 void g(void)
13 {
14     unsigned int x = 0xffff;
15     signed int y = -1;
16     unsigned long z = 0xffff;
17
18     if (x == y)
19         if ((x == z) != (y == z))
20             printf("int and long probably have the same representation\n");
21     else
```