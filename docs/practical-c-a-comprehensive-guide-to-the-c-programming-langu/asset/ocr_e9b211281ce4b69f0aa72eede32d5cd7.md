```
int main() {
    int arr[] = {1, 2, 3, 4, 5};
    int key = 3;

    int *item = (int*) bsearch(&key, arr, 5, sizeof(int), compare);
    if (item != NULL) {
        printf("Found item: %d\n", *item);
    } else {
        printf("Item not found\n");
    }

    return 0;
}
```

# Dynamic Memory Allocation: `malloc()`, `calloc()`

The `malloc()` function allocates a block of uninitialized memory. The `calloc()` function allocates a block of memory and initializes it to zero.

+   - Input: The size of the memory to allocate.
+   - Output: A pointer to the allocated memory.

C:

```
#include <stdio.h>
#include <stdlib.h>

int main() {
    int *p = (int*) malloc(4 * sizeof(int)); // allocates space for 4 integers
    if (p == NULL) {
        printf("Failed to allocate memory\n");
        return 1;
    }
```