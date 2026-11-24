# Declarations of Variables

A variable should be declared before the code that uses the variable. The first version of the standard on C language, C89 required that all variables with block scope declared at the start of the block. C99 stipulates that a variable can be declared anywhere in a block prior to its use in the program. C99 and the latest C11 standard permit declaration of variables anywhere before their first use, even if those declarations appear after other executable code in a block. The following example confirms this point.

```
```c
//Example E3x3
#include<stdio.h>
int main()
{
    int m = 10;
    printf("The value of m is %d\n ", m);
    int n = 20;
    printf("The value of n is %d", n);
}
```
```

Note that we have used C++ type comments. Note also that the declaration and definition of n is not in the top of the block as was required in C89.

![](bbox=[0.12, 0.48, 0.88, 0.56])

# Constants or Literals

A literal or a constant is a sequence of characters (digits, letters and other characters) that represents constant values.

+   - integer constant
+   - character constant
+   - real constant
+   - enumeration constant

We will discuss the enumeration constant later. The first three types are, however, detailed below:

# Integer Constants

We have already discussed the following types of integers:

+   - short
+   - unsigned short