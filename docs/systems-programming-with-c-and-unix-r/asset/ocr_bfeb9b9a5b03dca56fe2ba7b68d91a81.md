0
1
3
6
10
15
21
28
36

The reader is encouraged to identify which lines of output came from which loop.

# 1.5.4 Conditionals and Blocks

The basic conditional in C is the if-else statement. It supports tests for equality (==), inequality (!=), and relative size (>, <, >=, and <=). Multiple conditions can be tested within a single statement using the logical AND (&&) and logical OR (||) operators to group the individual conditions. Statements (individual lines of code) are grouped using brackets ({}). In the absence of brackets, a conditional or loop statement applies only to the single following statement. The following code demonstrates conditionals and blocks:

```
#include <stdio.h>

int main()
{
int i,x;

x=0;
for (i=0; i<5; i++)
{
if (i%2 == 0 || i == 1)
x+=i;
else
x-=i;
printf("%d\n",x);
}
}
```

The following is the output of executing this code: