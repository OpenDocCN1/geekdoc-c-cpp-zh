```
Value of *x : 1
```

# Note:

+   1. In the output there is a difference of 4 bytes between two consecutive elements of array X. It is because the size of int is 4 bytes (on our compiler).

+   2. Notice that, the address of &x[0] and x is the same. It's because the variable name x points to the first element of the array.

+   3. It is clear from the example that &x[0] is equivalent to x. And, x[0] is equivalent to *x.

+   4. Similarly,

+   * &x[1] is equivalent to x+1 and x[1] is equivalent to *(x+1).

+   * &x[2] is equivalent to x+2 and x[2] is equivalent to *(x+2).

+   * &x[3] is equivalent to x+3 and x[3] is equivalent to *(x+3).

Basically, &x[i] is equivalent to x+i and x[i] is equivalent to *(x+i).

# Example 10:

This example gives us a detailing about, how pointers can be used to read and sum the elements of an array.

```
#include <stdio.h>
int main()
{
    int i, x[4], sum = 0;
    printf("Enter 4 numbers: \n");
    for(i = 0; i < 4; i++) {
        scanf("%d", &x[i]); // Equivalent to scanf("%d", &x[i]);
        sum = sum + (*(x+i)); // Equivalent to sum += x[i]
    }
    printf("Sum of the array elements entered = %d \n", sum);
    return 0;
}
```

# OUTPUT

```
Enter 4 numbers:
23
34
45
67
```