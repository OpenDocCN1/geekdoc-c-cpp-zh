```
// Recursive case
int a;
int b;
a = f(m - 1);
b = f(m - 2);
return (a + b);
}
int main(int argc, char * argv[])
{
    int c;
    int n;
    if (argc < 2)
    {
        printf("need 1 integer.\n");
        return EXIT_FAILURE;
    }
    n = (int) strtol(argv[1], NULL, 10);
    c = f(n);
    printf("%d) = %d.\n\n", n, c);
    return EXIT_SUCCESS;
}
```

Lines 16–17 create two local variables a and b. Their values are f(m – 1) and f(m – 2) respectively. The sum are returned (line 20). Lines 16–20 can be written in a single line:

```
return (f(m - 1) + f(m - 2));
```

The compiler will automatically create temporary local variables (like a and b) to hold the values from f(m – 1) and f(m – 2).

# 14.2 One-Way Streets

```
// CH14:streets.c
// implement the recursive relation for calculating the number of
// routes in a city where cars can only move northbound or eastbound
#include <stdio.h>
#include <stdlib.h>
int(int dx, int dy)
// No need to worry about dx < 0 or dy < 0, already handled in main.
{
    if ((dx == 0) || (dy == 0)) { return 1; } // Base case
    // Recursive case
    int a, b;
    a = f(dx - 1, dy);
    b = f(dx, dy - 1);
    return (a + b);
```