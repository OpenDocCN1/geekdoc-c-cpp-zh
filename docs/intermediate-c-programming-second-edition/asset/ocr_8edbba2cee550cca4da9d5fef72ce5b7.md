```
if (val1 == val2) { return 0; }
return 1;
}
```

Here is the main function:

```
// CH08:qsort/main.c
#include <time.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#define RANGE 10000
int compareint(const void * arg1, const void * arg2);
void printArray(int * arr, int size)
{
    int ind;
    for(ind = 0; ind < size; ind++) { printf("%d ", arr[ind]); }
    printf("\n");
}
int main(int argc, char * * argv)
{
    if (argc != 2) { return EXIT_FAILURE; }
    int size = strtol(argv[1], NULL, 10);
    if (size <= 0) { return EXIT_FAILURE; }
    int * arr;
    arr = malloc(sizeof(int) * size);
    if (arr == NULL) { return EXIT_FAILURE; }
    int ind;
    srand(time(NULL)); // set the seed
    for (ind = 0; ind < size; ind++) // create a test case
    {
        arr[ind] = rand() % RANGE;
    }
    printArray(arr, size);
    qsort(& arr[0], size, sizeof(int), compareint);
    printArray(arr, size);
    free(arr);
    return EXIT_SUCCESS;
}
```

This main function needs a number (argv[1]) for the length of the array. Lines 24-25 generate random numbers between 0 and 9999 for the array's elements. The program uses the rand function to generate random numbers. Line 23 sets the seed for random number generator. The same seed will produce the same sequence of random numbers. By using the current time as the seed, as shown in Line 23, the sequences will vary. The program prints the array before (Line 26) and after (Line 28) the array is sorted. Line 27 shows an example calling the qsort function.

# 8.2.3 Execution Examples

The following shows an example of running the program for an array with eight integers: