| n * | O(log n) | O(n) | O(n log n) | O(n²) |
|---|---|---|---|---|
| 1 | 0 | 1 | 0 | 1 |
| 2 | 1 | 2 | 2 | 4 |
| 3 | 1 | 3 | 3 | 9 |
| 4 | 1 | 4 | 4 | 16 |
| 5 | 1 | 5 | 5 | 25 |
| 10 | 1 | 10 | 10 | 100 |
| 100 | 2 | 100 | 200 | 10000 |
| 1,000 | 3 | 1000 | 3000 | 10⁶ |
| 1,000,000 | 6 | 1000000 | 6000000 | 10¹² |
| 1,000,000,000 | 9 | 1000000000 | 90000000000 | 10¹⁸ |

Fig. 18.8 | Number of comparisons for common Big O notations.

# 18.5 Wrap-Up

In this chapter, you learned how to search for items in arrays and how to sort arrays so that their elements are arranged in order. We discussed linear search and binary search, and selection sort, insertion sort and merge sort. You learned that linear search can operate on any set of data, but binary search requires the data to be sorted first. You also learned that the simplest searching and sorting algorithms can exhibit poor performance. We introduced Big O notation—a measure of the efficiency of algorithms—and used it to compare the efficiency of the algorithms we discussed. In the next chapter, you’ll learn about dynamic data structures that can grow or shrink at execution time.

# Summary

# Section 18.1 Introduction

+   • Searching involves determining if a search key is present in the data and, if so, finding its location.
+   • Sorting involves arranging data in order.

# Section 18.2.1 Linear Search

+   • The linear search algorithm searches an array’s elements sequentially until it finds one that matches the search key. If the search key is not in the array, the algorithm tests every element and returns an indication (such as a sentinel value) that the search key was not found.
+   • One way to describe the efficiency of an algorithm is with Big O notation (O), which indicates how hard an algorithm may have to work to solve a problem.
+   • In searching and sorting algorithms, Big O is dependent on how many elements are in the data.
+   • An O(n) algorithm is referred to as having a linear runtime.
+   • Big O is designed to highlight dominant factors and ignore terms that become unimportant with high n values. Big O notation is concerned with the growth rate of algorithm runtimes, so constants are ignored.
+   • The linear search algorithm runs in O(n) time.