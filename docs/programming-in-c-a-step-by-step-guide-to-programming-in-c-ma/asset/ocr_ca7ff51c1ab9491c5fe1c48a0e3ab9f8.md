```
printf("integer: %d\n", sizeof(i);
}
```

The above program might generate the following output:

integer: 2

Thus we see that this version of C allocates 2 bytes to each integer quantity.

# Program 2.5: Program to illustrate arithmetic operators

```
#include<stdio.h>
main()
{
int a, b, c, d;
a=10;
b=15;
c=++a-b;
printf("a=%d b=%d c=%d\n", a, b, c);
d=b++ + a;
printf("a=%d b=%d d=%d\n", a, b, d);
printf("a/b=%d\n", a/b);
printf("a%b=%d\n", a%b);
printf("a*=b=%d\n", a*=b);
printf("%d\n", (c>d)?1:0);
printf("%d\n", (c<d)?1:0);
}
```

Execute the above program and observe the result.