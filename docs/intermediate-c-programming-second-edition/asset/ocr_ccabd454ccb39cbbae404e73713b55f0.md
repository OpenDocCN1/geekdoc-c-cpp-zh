```
t = -96;
printf ("before swap2: u = %d , t = %d \\n", u , t);
swap2 (&u , &t);
// RL
printf ("after swap2: u = %d , t = %d \\n", u , t);
return EXIT_SUCCESS;
}
```

# 4.11.3 Swap Function 3

How about this program?

```
// CH04:swap3.c
#include <stdio.h>
#include <stdlib.h>
void swap3 (int *a, int *b)
{
    int k = *a;
    a = b;
    *b = k;
}
int main (int argc, char * argv)
{
    int u;
    int t;
    u = 17;
    t = -96;
    printf ("before swap3: u = %d , t = %d \\n", u , t);
    swap3 (&u , &t);
    // RL
    printf ("after swap3: u = %d , t = %d \\n", u , t);
    return EXIT_SUCCESS;
}
```

# 4.11.4 Swap Function 4

How about this program?

```
// CH04:swap4.c
#include <stdio.h>
#include <stdlib.h>
void swap4 (int *a, int *b)
{
    int k = *a;
    *a = *b;
    *b = k;
}
```