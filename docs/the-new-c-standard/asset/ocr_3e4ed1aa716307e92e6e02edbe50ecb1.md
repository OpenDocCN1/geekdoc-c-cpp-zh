# C++

Initialization is not the same as simple assignment in C++ (5.17p5, 8.5p14). However, if only the constructs available in C are used the behavior is the same.

# Coding Guidelines

The applicable guideline recommendation are those that apply to simple assignment.

The rest of this subclause deals with initializers for objects that have aggregate or union type.

# Commentary

The standard defines additional syntax and semantics for initializers of objects having aggregate or union type.

The initializer for a structure or union object that has automatic storage duration shall be either an initializer list as commented below, or a single expression that has compatible structure or union type.

# Commentary

Just like simple assignment, it is possible to initialize a structure or union object with the value of another object having the same type. In the case of a union object the value assigned need not be that of the first named member.

# C++

The C++ Standard permits an arbitrary expression to be used in all contexts (8.5p2).

This difference permits a program, written using only constructs, to be acceptable to a conforming C++ implementation but not be acceptable to a C implementation. C++ translators that have an operate in C mode switch do not always diagnose initializers that would not be acceptable to all conforming C translators.

In the latter case, the initial value of the object, including unnamed members, is that of the expression.

# Commentary

The former case is the subject of discussion of most of the rest of the C subclause. There is one case where unnamed members participate in initialization.

```
#include <stdio.h>

struct T_1 {
    int mem_1;
    unsigned : 4;
    double mem_2;
};

struct T_2 {
    int mem_1;
    unsigned int mem_name: 4;
    double mem_2;
};

union T_3 {
    struct T_1 su;
    struct T_2 sn; /* Both structure types have a common initial sequence. */
    gu;
} struct T_1 s;

int main(void)
{
    union T_3 lu_1 = {(0, 0.0)};
    /*

    The value of lu_1.sn.mem_name is unspecified here.
    */
}
```