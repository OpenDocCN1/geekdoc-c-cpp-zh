```
int number = strtoul(argv[1], NULL, 10);
int * arr;
arr = malloc(sizeof(int) * number);
if (arr == NULL) { return EXIT_FAILURE; }
int ind;
for (ind = 0; ind < number; ind ++)
{ scanf("%d", &arr[ind]); } // read from keyboard, or a file by <
mysort(arr, number);
for (ind = 0; ind < number; ind ++)
{ printf("%d\n", arr[ind]); }
free(arr);
return EXIT_SUCCESS;
}
```

This program uses selection sort. It selects the smallest value among the array elements and then puts it at the beginning of the array. Then, it selects the second smallest value and puts it as the second element of the array. This process continues until reaching the end of the array.

```
// CH08:sort/mysort.c
#include <stdio.h>
#include <stdlib.h>
void swap(int * a, int * b)
{
// printf("swap called, %d %d\n", *a, *b);
int t = * a;
* a = * b;
* b = t;
}
void mysort(int * arr, int len) // use selection sort algorithm
{
// In each iteration, find the smallest value and put it at the
// beginning of the unsorted array
int ind1;
int ind2;
for (ind1 = 0; ind1 < len; ind1 ++)
{
int minind = ind1;
for (ind2 = ind1 + 1; ind2 < len; ind2 ++)
{
if (arr[minind] > arr[ind2])
{
minind = ind2; // index of the smallest value
}
}
if (minind != ind1)
{
// move the smallest value to the correct location
swap(& arr[ind1], & arr[minind]);
}
}
}
```