```
// CH17:vectormalloc.c
#include <stdio.h>
#include <stdlib.h>
#include "vector.h"

Vector * Vector_construct(int a, int b, int c) // notice *
{
    Vector * v;
    v = malloc(sizeof(Vector)); // pay attention to sizeof
    if (v == NULL) // allocation fail
    {
        printf("malloc fail\n");
        return NULL;
    }
}
    v -> x = a;
    v -> y = b;
    v -> z = c;
    return v;
}

void Vector_destruct(Vector * v)
{
    free (v);
}

void Vector_print(Vector * v)
{
    printf("The vector is (%d, %d, %d).\n", v -> x, v -> y, v -> z);
}

int main(int argc, char * argv[])
{
    Vector * v1;
    v1 = Vector_construct(3, 6, -2);
// RL
    if (v1 == NULL) { return EXIT_FAILURE; }
    Vector_print(v1);
    Vector_destruct(v1); // remember to free
    return EXIT_SUCCESS;
}
```

The program creates a Vector pointer at line 29. It will be given an address in heap memory returned by Vector_construct. Calling malloc allocates a piece of memory that is in the heap. The size is sufficient to accommodate three integers. Suppose malloc returns A60000. Table 17.2 shows the stack and heap memory.

The pointer takes on the address returned by calling malloc. Since it is a pointer, the program uses -> to access the attributes. The statements,

```
v -> x = a;
v -> y = b;
v -> z = c;
```