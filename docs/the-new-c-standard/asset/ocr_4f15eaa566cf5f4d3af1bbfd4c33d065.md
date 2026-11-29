Objects having structure or union type that are compared using the memcmp library function shall not appear as the immediate operands of an assignment operator.

# Example

```
#include <stdio.h>
#include <string.h>

struct {
    long m1;
    char m2;
} x, y;

int main(void)
{
    x = y;
    if (memcmp(&x, &y, sizeof(x)) == 0)
        printf("either there are no padding bits, the assignment operator copies all"
               "padding bits, or the padding bits happen to be the same\n");
    memcmp(&x, &y, sizeof(x));
    if (memcmp(&x, &y, sizeof(x)) != 0)
        printf("something wrong here!\n");
    memcmp(&x, &y, sizeof(x));
    x.m1=y.m1;
    if (memcmp(&x, &y, sizeof(x)) != 0)
        printf("member assignment affects padding bits\n");
}
```

— both operands are pointers to qualified or unqualified versions of compatible types, and the type pointed to by the left has all the qualifiers of the type pointed to by the right;

# Commentary

Given the following declarations (where Q_0 and Q_1 represent zero or more qualifiers, and T is an unqualified type; with the lowercase names denoting the same entities):

```
T Q_1 = Q_0 left_operand;
t q_1 = q_0 right_operand;
```

this constraint requires that: the types T and t be compatible, and that all the qualifiers in q_1 also be in Q_1. It is permitted for Q_1 to contain qualifiers that are not in q_1. The case of Q_0 containing the const qualifier is covered by wording given elsewhere.

# C++

The C++ wording (5.17p3) requires that an implicit conversion exist.

The C++ requirements (4.4) on which implicit, qualified conversions are permitted are those described in the Smith paper (discussed elsewhere).

The pointer assignments supported by C++ are a superset of those supported by C. Source developed using a C++ translator may contain constraint violations if processed by a C translator, because it contains assignments between incompatible pointer types. The following example illustrates differences between the usages supported by C and C++ when types using two levels of pointer are declared.