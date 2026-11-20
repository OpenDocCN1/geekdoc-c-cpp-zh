```
{
if (b & 1)
result = add (result, a);
a <<= 1;
b >>= 1;
}
printf ("Result:%d", result);
}
```

```
int add (int x, int y)
{
while (y != 0)
{
int carry = x & y;
x = x ^ y;
y = carry << 1;
}
return x;
}
```

(2) Write a program to count number of words in a given text file.

```
#include <stdio.h>
#include <stdlib.h>
int main()
{
char ch; FILE *fp;
char fname[67];
```