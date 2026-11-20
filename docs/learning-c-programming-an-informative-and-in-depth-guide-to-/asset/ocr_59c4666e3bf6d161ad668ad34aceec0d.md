+   1. A variable name cannot include characters other than letters (including capital and lowercase), numerals, or underscore.

+   2. A variable's initial letter should be either an underscore or a letter.

+   3. No limitation on the length of a variable name (identifier). However, if the variable name exceeds 31 characters, you may have issues with certain compilers.

+   4. You should always attempt to give variables meaningful names. For instance, firstName is a more appropriate variable name than fn.

C is a statically typed programming language. This implies that it cannot be modified once a variable is defined.

# Example 3:

```
#include <stdio.h>
int main()
{
    int num = 5;     // integer variable
    num = 5.5;       // error
    double num;      // error
}
```

The type of the num variable is int in this case. This variable cannot be assigned the floating-point (decimal) value of 5.5. Additionally, you cannot change the variable's data type to double. By the way, in order to hold decimal values in C, one must designate their type as double or float.

# Variable Types in C:

In c, there are several sorts of variables:

+   1. Local Variable