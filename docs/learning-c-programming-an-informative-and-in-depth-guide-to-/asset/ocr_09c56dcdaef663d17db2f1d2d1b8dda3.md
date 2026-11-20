```
printf("ASCII value is %d.", chr1);
return 0;
}
```

Output:

![](bbox=[0.27, 0.19, 0.73, 0.23])

# I/O Multiple Values:

Here's how you accept numerous user inputs and display them.

Example:

```
#include <stdio.h>
int main()
{
int x;
float y;
printf("Please first enter an integer and then a float: ");
// Taking multiple inputs
scanf_s("%d%f", &x, &y);
printf("You have entered %d and %f", x, y);
return 0;
}
```

Output:

![](bbox=[0.27, 0.66, 0.73, 0.69])

# 2.2: Variables

A variable is a containment (storage space) for data in programming. Each variable must be given a distinct name to denote the storage region (identifier). Variable names are nothing more than a symbol for a memory location.