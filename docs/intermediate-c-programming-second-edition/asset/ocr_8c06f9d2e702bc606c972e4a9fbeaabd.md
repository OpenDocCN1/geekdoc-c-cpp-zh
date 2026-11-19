What does line 8 actually do? It creates an object on the call stack. The type Vector requires three integers and the call stack stores those three integers. Each attribute is an int and occupies 4 bytes. The attributes are not initialized and the values are garbage. Line 9 changes the value at address 100 to 3.

TABLE 17.1: Line 8 creates a Vector object called v1 in the stack memory; the attributes are uninitialized. Line 9 assigns 3 to v1.x.

| Symbol | Address | Value | Value |
|---|---|---|---|
| v1.z | 108 | garbage | garbage |
| v1.y | 104 | garbage | garbage |
| v1.x | 100 | garbage | garbage → 3 |

The address of the object is expressed as & v1. This is also the address of the first attribute, i.e., & v1.x. They refer to the same memory address but they have different types: & v1's type is Vector * and & v1.x's type is int *. The address of the second attribute, v1.y, is the address of the first attribute, & v1.x plus the size of the first attribute sizeof(v1.x). In general, these two equations are true: (1) The address of the object is the same as the address of the first attribute of the object. (2) The address of the i^th attribute is the address of the object plus the sizes of the first, second, ..., (i - 1)^th attributes.

A Vector object can be copied to another Vector object, as the following example illustrates.

```
// CH17:vector2.c
#include <stdio.h>
#include <stdlib.h>
#include "string.h"
#include "vector.h"
int main(int argc, char * argv[])
{
Vector v1;
v1.x = 3;
v1.y = 6;
v1.z = -2;
printf("The vector is (%d, %d, %d).\n", v1.x, v1.y, v1.z);
Vector v2 = {0};
printf("The vector is (%d, %d, %d).\n", v2.x, v2.y, v2.z);
v2 = v1; // copy v1's attributes to v2's attributes
printf("The vector is (%d, %d, %d).\n", v2.x, v2.y, v2.z);
v1.x = -4;
v2.y = 5;
printf("The vector is (%d, %d, %d).\n", v1.x, v1.y, v1.z);
printf("The vector is (%d, %d, %d).\n", v2.x, v2.y, v2.z);
return EXIT_SUCCESS;
}
```

The program's output is:

> The vector is (3, 6, -2).
> The vector is (0, 0, 0).
> The vector is (3, 6, -2).
> The vector is (-4, 6, -2).
> The vector is (3, 5, -2).