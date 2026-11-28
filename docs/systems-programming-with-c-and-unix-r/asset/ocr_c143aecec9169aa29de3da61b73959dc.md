```
printf("Input? ");
scanf("%d",&c);
if (c == 0) break;
d=0;
for (b=1; b<=c; b++)
if (c%b == 0) d++;
if (d == 2 || c == 1) a=a+c;
}
}
```

What does this program do? Rewrite the code, organizing it using sound principles. Include comments and redo variable names and indentation. Use multiple functions, blocks, and/or preprocessing if you deem it necessary.

+   6. Write out the memory map for the following code, providing all values at the end of execution. How many total bytes does this code declare for variables?

```
#include <stdio.h>

typedef struct amount {
    int dollars;
    char cents;
} money;

main()
{
    money a,*b;

    a.dollars=1;
    a.cents=99;
    b=&a;
    b->cents=75;
}
```

+   7. Name four methods to organize code.

+   8. Write out the memory map for the following code, providing all values at the end of execution. What is the exact output produced by this program?

```
#include <stdio.h>

#define MAX 5
#define MAGIC 9
```