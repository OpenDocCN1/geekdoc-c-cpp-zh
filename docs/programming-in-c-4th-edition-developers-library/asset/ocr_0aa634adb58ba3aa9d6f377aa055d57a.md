```
#include <stdio.h>
...
int *intPtr;
...
intptr = (int *) calloc (sizeof (int), 1000);
if ( intPtr == NULL )
{
    fprintf (stderr, "calloc failed\n");
    exit (EXIT_FAILURE);
}
```

If the allocation succeeds, the integer pointer variable `intPtr` can be used as if it were pointing to an array of 1,000 integers. So, to set all 1,000 elements to –1, you could write

Click here to view code image

```
for ( p = intPtr; p < intPtr + 1000; ++p )
    *p = -1;
```

assuming p is declared to be an integer pointer.

To reserve storage for n elements of type `struct dataEntry`, you first need to define a pointer of the appropriate type

```
struct dataEntry *dataPtr;
```

and could then proceed to call the `calloc()` function to reserve the appropriate number of elements

Click here to view code image

```
dataPtr = (struct dataEntry *) calloc (n, sizeof (struct
dataEntry));
```

Execution of the preceding statement proceeds as follows:

+   1. The `calloc()` function is called with two arguments, the first specifying that storage for n elements is to be dynamically allocated and the second specifying the size of each element.
+   2. The `calloc()` function returns a pointer in memory to the allocated storage area. If the storage cannot be allocated, the null pointer is returned.
+   3. The pointer is type cast into a pointer of type “pointer to struct dataEntry” and is then assigned to the pointer variable `dataPtr`.

Once again, the value of `dataPtr` should be subsequently tested to ensure that the allocation succeeded. If it did, its value is nonnull. This pointer can then be used in the normal fashion, as if it were pointing to an array of n `dataEntry` elements. For example, if `dataEntry` contains an integer member called