```
{
int i;
for(i=0;i<=4;i++)
{
printf("%d ",i);
}
return 0;
}
```

OUTPUT

```
0 1 2 3 4
```

Example 32:

```
#include <stdio.h>
int main()
{
int i,j,k;
for(i=0,j=0,k=0;i<4,j<8,k<10;i++)
{
printf("%d %d %d\n",i,j,k);
j+=2;
k+=3;
}
return 0;
}
```

OUTPUT

```
0 0 0
1 2 3
2 4 6
3 6 9
4 8 12
```

# Expression 3:

+   1. Expression 3 is used to update the loop variable.
+   2. We can update more than one variable at the same time.
+   3. Expression 3 is optional.