# 3.8.2 Compliant Solution

In this compliant solution, the statements before the first case label occur before the switch statement:

```
#include <stdio.h>

extern void f(int i);

int func(int expr) {
/*
 * Move the code outside the switch block; now the statements
 * will get executed.
 */
int i = 4;
f(i);

switch (expr) {
case 0:
    i = 17;
    /* Falls through into default code */
default:
    printf(" \n%d \t , i);
}

return 0;
}
```

# 3.8.3 Risk Assessment

Using test conditions or initializing variables before the first case statement in a switch block can result in unexpected behavior and undefined behavior.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| DCL41-C | Medium | Unlikely | Medium | P4 | L3 |

# 3.8.4 Related Guidelines

| MISRA C:2012 | Rule 16.1 (required) |

# 3.8.5 Bibliography

| [ISO/IEC 9899:2011] | 6.8.4.2, "The switch Statement" |