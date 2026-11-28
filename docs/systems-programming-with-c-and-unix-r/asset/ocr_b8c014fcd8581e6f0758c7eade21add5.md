```
main()
{
int   i,j;

for (i=0; i<5; i++)
{
j=summer(i);
printf("%d\n",j);
}
}
```

The variable sum has function static scope. If this code is stored in a file named function-static.c, then compiling it and executing it produces the following output:

```
ahoover@Video> gcc -o function-static function-static.c
ahoover@Video> function-static
0
1
3
6
10
ahoover@Video>
```

Each time the function summer() is called, the value of the variable sum is retained. This can be useful when a function needs to maintain knowledge of a local variable through repeated calls. For example, a function may keep the contents of a local array, adding to it or taking from it some of its contents through successive calls.

The static storage class provides a second scope that is similarly persistent but has a larger scope. For example:

```
#include <stdio.h>

static int   sq=0;

int summer(int x)
{
static int   sum=0;
```