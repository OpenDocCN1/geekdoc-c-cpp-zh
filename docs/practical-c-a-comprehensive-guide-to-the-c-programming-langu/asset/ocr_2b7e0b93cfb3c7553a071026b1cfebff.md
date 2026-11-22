```
int main() {
    int x = 10;
    int *p = &x;

    printf("x = %d\n", *p);

    *p = 20;

    printf("x = %d\n", x);

    return 0;
}
```

This program declares a pointer to an integer, assigns the address of an integer variable to the pointer, and uses the pointer to read and modify the value of the variable.

# 6. Structures:

C:

```
#include <stdio.h>
#include <math.h>

struct Point {
    double x;
    double y;
};

double distance(struct Point a, struct Point b) {
    double dx = a.x - b.x;
    double dy = a.y - b.y;
    return sqrt(dx*dx + dy*dy);
}
```