# FIGURE 9.18 Trace of Selection Sort

![](bbox=[0.28, 0.13, 0.88, 0.31])

# ANALYSIS

To perform a selection sort of an array with n elements (subscripts 0 . . n - 1), we locate the largest element in the array and then switch the largest element with the element at subscript n - 1, thereby placing the largest element in the final array position. We then locate the largest element remaining in the subarray with subscripts 0 . . n - 2, and switch it with the element at subscript n - 2, thereby placing the second largest element in the next to last position n - 2. We continue this process until the whole array is sorted.

Figure 9.18 traces the operation of this version of the selection sort algorithm. The diagram on the left shows the original array. Each subsequent diagram shows the array after the next largest element is moved to its final position in the array. The subarray in the darker color represents the portion of the array that is sorted after each exchange occurs. Note that it will require, at most, n - 1 exchanges to sort an array with n elements.

# DESIGN

Because the selection sort can be viewed as a sort accomplished by first placing one element and then sorting a subarray, it is a good candidate for a recursive solution.

# Recursive Algorithm for Selection Sort

+   1. if n is 1
+      2. The array is sorted.
+      else
+      3. Place the largest array value in last array element.
+      4. Sort the subarray which excludes the last array element
+         (array[0] . . array[n-2]).