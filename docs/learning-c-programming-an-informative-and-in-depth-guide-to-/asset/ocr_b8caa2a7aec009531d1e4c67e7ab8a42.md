# Static vs Dynamic Binding

![](bbox=[0.28, 0.13, 0.72, 0.39])

+   Static Initialization

The variable is given a value beforehand in this case. As a result, this variable serves as a constant.

+   Dynamic Initialization:

The variable is given a value at runtime in this case. Every time the program is executed, the value of such a variable may be changed.

The following are various C methods for initializing a variable:

Method 1 (Declaring and then initializing the variable):

Example 1:

```
#include <stdio.h>
int main()
{
    int a;
    a = 5;
}
```