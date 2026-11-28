The bubble sort starts by comparing the first two elements in the array. If element 0 is greater than element 1, they are exchanged. After the exchange, the array appears as

| 2 | 7 | 3 | 8 | 9 | 1 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

This process is repeated with elements 1 and 2. If element 1 is greater than element 2, they are exchanged. The array now appears as

| 2 | 3 | 7 | 8 | 9 | 1 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

Next, elements 2 and 3 are compared. However, in this array, these two elements are already in the proper order (element 2 is less than element 3), so no exchange takes place.

As the cycle continues, elements 3 and 4 are compared. Once again, because they are already in the proper order, no exchange is necessary. When elements 4 and 5 are compared, however, an exchange must take place because element 4 is greater than element 5. The array now appears as

| 2 | 3 | 7 | 8 | 1 | 9 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

At this point, the entire array has been scanned. This is called the first pass of the sort. Notice that the largest value is now correctly placed in the last array element. However, the rest of the array is not yet sorted. So the sort starts over again with elements 0 and 1. Because they are in the proper order, no exchange takes place. Elements 1 and 2 are compared next, but once again, no exchange takes place. This continues until elements 3 and 4 are compared. Because element 3 is greater than element 4, they are exchanged. The array now appears as

| 2 | 3 | 7 | 1 | 8 | 9 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

Notice that this second pass over the array elements has placed the second largest number in the next to the last array element. This process will continue, with the sort repeatedly passing through the array and placing at least one number in order on each pass, until the array is fully sorted. Ultimately, the array will appear as

| 1 | 2 | 3 | 7 | 8 | 9 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

Here is the bubble sort in pseudocode. Notice that it uses a pair of nested loops. The outer loop, a do-while loop, iterates once for each pass of the sort. The inner loop, a for loop, holds the code that does all the comparisons and needed swaps during a pass. If two elements are exchanged, the swap flag variable is set to true. The outer loop continues iterating, causing additional passes to be made, until it finds the swap flag false, meaning that no elements were swapped on the previous pass. This indicates that the array is now fully sorted.