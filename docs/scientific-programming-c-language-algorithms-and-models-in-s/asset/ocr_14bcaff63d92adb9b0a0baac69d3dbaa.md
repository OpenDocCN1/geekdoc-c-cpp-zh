corresponding to the expression is determined. Only if it results to be true, the statement is executed. This sequence is repeated indefinitely as long as the expression results to be true. Again, the statement can be compound and it is recommended to use the curly brackets even when it is not strictly necessary as in the following example:

```
int i = 0, S = 0;
while (i < 10) {
    S += i++;
}
```

where the variable S will contain the sum of the numbers from 0 to 9 at the end of the cycle.

If the value of the expression remains permanently true, the cycle continues indefinitely. In this case the program execution can only be stopped by sending it a so-called kill signal (on many systems this is achieved pressing the key combination Ctrl+C). This behavior could be desirable, as in

```
while (1) {
    ...
}
```

Using the constant 1 as an expression (or whatever other constant apart from zero) guarantees the condition is always true. Sometimes it happens that this behavior is due to an erroneous formulation of the expression. In the latter case, the program seems to be stuck. To understand what is going on, we can insert some appropriate print statements6. The program of Listing 4.3 contains an obvious cycle management error. Indeed, the initial value of i must be different from zero in order to stop the cycle.

```
#include <stdio.h>

main() {
    int i = 0;
    printf("i: %d\n", i);
    while (i < 1000) {
        i *= 2;
    }
    printf("%d\n", i);
}
```

# Listing 4.3 A program with an infinite cycle.