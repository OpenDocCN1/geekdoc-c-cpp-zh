```
case '-': x = a - b; break;
case '*': x = a * b; break;
case '/': x = a / b; break;
default: printf("invalid operator");
}
```

![](bbox=[0.17, 0.18, 0.8, 0.33])

# Figure 2.3. Syntax graph for switch in C/C++.

Including the break statements in the code is not an efficiency issue, as many people believe. What would happen if any one of the four break statements is omitted? Examine the following program without the break statements.

```
/* This C program demonstrates the switch statement without using breaks.
The program is tested on MS Visual C++ platform */
#include <stdio.h>
void main() {
    char ch = '+}';
    int f, a=10, b=20;
    printf("ch = %c\n", ch);
    switch (ch) {
        case '+': f = a + b; printf("f = %d\n", f);
        case '-': f = a - b; printf("f = %d\n", f);
        case '*': f = a * b; printf("f = %d\n", f);
        case '/': f = a / b; printf("f = %d\n", f);
        default: printf("invalid operator\n");
    }
    ch = '-'};
    printf("ch = %c\n", ch);
    switch (ch) {
        case '+': f = a + b; printf("f = %d\n", f);
        case '-': f = a - b; printf("f = %d\n", f);
        case '*': f = a * b; printf("f = %d\n", f);
        case '/': f = a / b; printf("f = %d\n", f);
        default: printf("invalid operator\n");
    }
    ch = '*}';
    printf("ch = %c\n", ch);
}
```