The type int variable found is used to represent the logical concept of whether the target has been found yet and is tested in the loop repetition condition. The variable is initially set to 0 for false (the target is certainly not found before we begin searching for it) and is reset to 1 for true only if the target is found. After found becomes true or the entire array has been searched, the loop is exited, and the decision statement following the loop defines the value returned.

If array ids is declared in the calling function, the assignment statement

```
index = search(ids, 4902, ID_SIZE);
```

calls function search to search the first ID_SIZE elements of array ids for the target ID 4902. The subscript of the first occurrence of 4902 is saved in index. If 4902 is not found, then index is set to -1.

# Sorting an Array

Many programs execute more efficiently if the data they process are sorted before processing begins. For example, a check-processing program executes more quickly if all checks are in order by checking account number. Other programs produce more understandable output if the information is sorted before it is displayed. For example, your university might want your instructor's sorted grade report sorted by student ID number. In this section, we describe one simple sorting algorithm from among the many that have been studied by computer scientists.

The selection sort is a fairly intuitive (but not very efficient) sorting algorithm. To perform a selection sort of an array with n elements (subscripts 0 through n-1), we locate the smallest element in the array and then switch the smallest element with the element at subscript 0, thereby placing the smallest element in the first position. Then we locate the smallest element remaining in the subarray subscripts 1 through n-1 and switch it with the element at subscript 1, thereby placing the second smallest element in the second position. Then we locate the smallest element remaining in the subarray with subscripts 3 through n-1 and switch it with the element at subscript 3, and so on.

# ALGORITHM FOR SELECTION SORT

+   1. for each value of fill from 0 to n-2
+   2. Find index_of_min, the index of the smallest element in the unsorted subarray list[fill] through list[n-1].
+   3. if fill is not the position of the smallest element (index_of_min)
+   4. Exchange the smallest element with the one at position fill.

Figure 7.15 traces the operation of the selection sort algorithm on an array of length 4. The first array shown is the original array. Then we show each step