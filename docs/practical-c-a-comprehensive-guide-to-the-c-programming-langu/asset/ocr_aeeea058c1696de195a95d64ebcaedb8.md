```
int compare(const void *a, const void *b) {
    return (*(int*)a - *(int*)b);
}

int main() {
    int arr[] = {4, 2, 5, 1, 3};
    int n = sizeof(arr) / sizeof(arr[0]);

    qsort(arr, n, sizeof(int), compare);

    for (int i = 0; i < n; i++) {
        printf("%d ", arr[i]);
    }

    return 0;
}
```

# Binary Search: `bsearch()`

This function performs a binary search on a sorted array.

+   - Input: A key to search for, a pointer to the array, the number of elements in the array, the size of each element, and a comparison function.
+   - Output: A pointer to the element if found, or NULL if not found.

C:

```
#include <stdio.h>
#include <stdlib.h>

int compare(const void *a, const void *b) {
    return (*(int*)a - *(int*)b);
}
```