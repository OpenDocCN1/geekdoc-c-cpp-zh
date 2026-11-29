# AddressArithmetic1

```
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define COUNT 4

int main() {
    int *p;
    int a[COUNT];

    for (int i = 0; i < COUNT; i++) a[i] = i;

    p = a;
    p = p + 1;
    p = p + 2;
    p = p + 1;

    return 0;
}
```
```

In this program, I create an array of 4 integers. Since I have declared the array's size at the time of its declaration (shown below), memory will automatically be allocated for it on the stack so I don't need to call the `malloc()` function:

```
```c
int a[COUNT];
```
```

In the for loop I initialize the array with four integers from 0 to 3:

```
```c
for (int i = 0; i < COUNT; i++) a[i] = i;
```
```

I set the `p` pointer to point to it – that is, by assigning the array `a` to the pointer `p`, I set the *value* of `p` to the *address* of `a`:

```
```c
p = a;
```
```

This is now the situation. Pointer `p` points to the address of the array, `a`. The address of `a` is also the address where the first integer, `0`, is located. The diagram that follows shows this...