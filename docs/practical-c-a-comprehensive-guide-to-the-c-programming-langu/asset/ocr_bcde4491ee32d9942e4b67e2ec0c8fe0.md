These functions convert strings to numbers. `atoi()` converts to an integer, `atol()` converts to a long integer, and `atof()` converts to a double floating-point number.

+   - Input: A string representing a number.

+   - Output: The converted number.

C:

```
#include <stdio.h>
#include <stdlib.h>

int main() {
    char *str = "12345";
    printf("Integer: %d\n", atoi(str));
    printf("Long: %ld\n", atol(str));
    printf("Double: %f\n", atof(str));
    return 0;
}
```

# Quick Sort: `qsort()`

This function sorts an array using the quicksort algorithm.

+   - Input: A pointer to the array, the number of elements in the array, the size of each element, and a comparison function.

+   - Output: None. The array is sorted in-place.

C:

```
#include <stdio.h>
#include <stdlib.h>
```