```
after pass 9: 11 12 27 28 33 36 59 62* 92 93
Sorted array:
11 12 27 28 33 36 59 62 92 93
```

Fig. 18.5 | Class that creates an array filled with random integers. Provides a method to sort the array with insertion sort. (Part 4 of 4.)

# Efficiency of Insertion Sort

The insertion sort algorithm also runs in O(n²) time. Like selection sort, the implementation of insertion sort (lines 29–51 of Fig. 18.5) contains nested loops. The for loop (lines 32–50) iterates data.Length – 1 times, inserting an element in the appropriate position in the elements sorted so far. For the purposes of this app, data.Length – 1 is equivalent to n – 1 (as data.Length is the size of the array). The while loop (lines 41–46) iterates over the elements that precede the one that will be inserted. In the worst case, this while loop will require n – 1 comparisons. Each individual loop runs in O(n) time. In Big O notation, nested loops mean that you must multiply the number of iterations of each loop. For each iteration of an outer loop, there will be a certain number of iterations of the inner loop. In this algorithm, for each O(n) iterations of the outer loop, there will be O(n) iterations of the inner loop. Multiplying these values results in a Big O of O(n²).

# 18.3.3 Merge Sort

Merge sort is an efficient sorting algorithm but is conceptually more complex than selection sort and insertion sort. The merge sort algorithm sorts an array by splitting it into two equal-sized subarrays, sorting each subarray and merging them in one larger array. With an odd number of elements, the algorithm creates the two subarrays such that one has one more element than the other.

The implementation of merge sort in this example is recursive. The base case is an array with one element. A one-element array is, of course, sorted, so merge sort immediately returns when it's called with a one-element array. The recursion step splits an array in two approximately equal-length pieces, recursively sorts them and merge the two sorted arrays in one larger, sorted array.

Suppose the algorithm has already merged smaller arrays to create sorted arrays A:

```
4 10 34 56 77
A:
and B
5 30 51 52 93
```

Merge sort combines these two arrays in one larger, sorted array. The smallest element in A is 4 (located in element 0 of A). The smallest element in B is 5 (located in element 0 of B). To determine the smallest element in the merged array, the algorithm compares 4 and 5. The value from A is smaller, so 4 becomes the merged array's first element. The algorithm continues by comparing 10 (located in element 1 in A) to 5 (located in element 0 in B). The value from B is smaller, so 5 becomes the second element in the larger array.