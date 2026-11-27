together. To sort the data in an array, the programmer must use an appropriate sorting algorithm. A sorting algorithm is a technique for scanning through an array and rearranging its contents in some specific order. This section will introduce two simple sorting algorithms: the bubble sort and the selection sort.

# The Bubble Sort

The bubble sort is an easy way to arrange data in ascending or descending order. If an array is sorted in ascending order, it means the values in the array are stored from lowest to highest. If the values are sorted in descending order, they are stored from highest to lowest. Let’s see how the bubble sort is used in arranging the following array’s elements in ascending order:

| 7 | 2 | 3 | 8 | 9 | 1 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

The bubble sort starts by comparing the first two elements in the array. If element 0 is greater than element 1, they are exchanged. After the exchange, the array shown above would appear as:

| 2 | 7 | 3 | 8 | 9 | 1 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

This method is repeated with elements 1 and 2. If element 1 is greater than element 2, they are exchanged. The array above would then appear as:

| 2 | 3 | 7 | 8 | 9 | 1 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

Next, elements 2 and 3 are compared. In this array, these two elements are already in the proper order (element 2 is less than element 3), so no exchange takes place.

As the cycle continues, elements 3 and 4 are compared. Once again, no exchange is necessary because they are already in the proper order.

When elements 4 and 5 are compared, however, an exchange must take place because element 4 is greater than element 5. The array now appears as:

| 2 | 3 | 7 | 8 | 1 | 9 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |

At this point, the entire array has been scanned, but its contents aren’t quite in the right order yet. So, the sort starts over again with elements 0 and 1. Because those two are in the proper order, no exchange takes place. Elements 1 and 2 are compared next, but once again, no exchange takes place. This continues until elements 3 and 4 are compared. Because element 3 is greater than element 4, they are exchanged. The array now appears as

| 2 | 3 | 7 | 1 | 8 | 9 |
|---|---|---|---|---|---|
| Element 0 | Element 1 | Element 2 | Element 3 | Element 4 | Element 5 |