elements contained in the formal parameter array. The C compiler actually ignores this part of the declaration anyway; all the compiler is concerned with is the fact that an array is expected as an argument to the function and not how many elements are in it.

Program 7.10 is a revised version of Program 7.9 in which the minimum() function finds the minimum value in an integer array of arbitrary length.

# Program 7.10 Revising the Function to Find the Minimum Value in an Array

![](bbox=[0.11, 0.24, 0.4, 0.26])

```
// Function to find the minimum value in an array

#include <stdio.h>

int minimum (int values[], int numberOfElements)
{
    int minValue, i;

    minValue = values[0];

    for ( i = 1; i < numberOfElements; ++i )
        if ( values[i] < minValue )
            minValue = values[i];

    return minValue;
}

int main (void)
{
    int array1[5] = { 157, -28, -37, 26, 10 };
    int array2[7] = { 12, 45, 1, 10, 5, 3, 22 };
    int minimum (int values[], int numberOfElements);

    printf ("array1 minimum: %i\n", minimum (array1, 5));
    printf ("array2 minimum: %i\n", minimum (array2, 7));

    return 0;
}
```

# Program 7.10 Output

```
array1 minimum: -37
array2 minimum: 1
```

This time, the function minimum() is defined to take two arguments: first, the