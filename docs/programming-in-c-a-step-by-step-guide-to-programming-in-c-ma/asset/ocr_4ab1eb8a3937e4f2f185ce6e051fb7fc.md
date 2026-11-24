The concept of external storage class can be extended to functions also. A source file can access a function defined in any other source file provided the source file is included within the source file where you access that function.

# Program 6.5: Program to illustrate the concept of external functions. Type and save the following program in a file externfunction.h

```
void output(void)
{
printf(" Hi, Manipal!\n");
return;
}
```

Type and save the following program in a separate source file called demoexternfun.c

```
#include<stdio.h>
#include " externfunction.h"
extern void output(void);
main()
{
output();
}
```

Compile and execute the above program and observe the result. However, the keyword extern is optional in some C compilers.

# Self Assessment Questions

+   12.The main purpose of using external variables is to access the same variable in different __________ files.