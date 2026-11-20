```
for (i = 15; i >= 0; i--)
{
    j = i;
    k = n & _BV(j);
    k == 0 ? printf("0") : printf("1");
}
}
```

```
int checkbits (unsigned int x, int p, int n)
{
    int i;
    for (i = 0; i < n; i++)
    {
        if (x & _BV(p) != _BV(p))
            return 0;
        p--;
    }
    return 1;
}
```

(d) Write a program to scan a 8-bit number into a variable and check whether its 3 rd , 6 th and 7 th bit is on.

Program:

```
/* Program to check if 3rd, 6th and 7th bit of a number is on */
```

```
#include <stdio.h>
#define _BV(x) (1 << x)
void showbits (unsigned char);
int main()
```