# ## 4.2.2 Compliant Solution

In this compliant solution, ip is declared volatile:

```
#include <stdio.h>

void func(void) {
    static volatile int **ipp;
    static volatile int *ip;
    static volatile int i = 0;

    printf("i = %d.\n", i);

    ipp = &ip;
    *ipp = &i;
    if (*ip == 0) {
        /* ... */
    }
}
```

# ## 4.2.3 Risk Assessment

Accessing an object with a volatile-qualified type through a reference with a non-volatile-qualified type is undefined behavior.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| EXP32-C | Low | Likely | Medium | P6 | L2 |

# ## 4.2.4 Related Guidelines

| ISO/IEC TR 24772:2013 | Pointer Casting and Pointer Type Changes [HFC] Type System [IHN] |
|---|---|
| MISRA C:2012 | Rule 11.8 (required) |
| SEI CERT C++ Coding Standard | EXP55-CPP. Do not access a cv-qualified object through a cv-unqualified type |

# ## 4.2.5 Bibliography

| [ISO/IEC 9899:2011] | 6.7.3, “Type Qualifiers” |
|---|---|