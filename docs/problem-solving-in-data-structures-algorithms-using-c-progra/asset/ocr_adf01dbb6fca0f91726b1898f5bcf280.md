equal to end or start is greater than end.

13. Given an array of 0s, 1s and 2s. We need to sort it so that all the 0s are before all the 1s and all the 1s are before 2s.
Hint: Same as above first think 0s and 1s as one group and move all the 2s on the right side. Then do a second pass over the array to sort 0s and 1s.

14. Find the duplicate elements in an array of size n where each element is in the range 0 to n-1.

Hint:
Approach 1: Compare each element with all the elements of the array (using two loops) O(n^2) solution
Approach 2: Maintain a Hash-Table. Set the hash value to 1 if we encounter the element for the first time. When we same value again we can see that the hash value is already 1 so we can print that value. O(n) solution, but additional space is required.
Approach 3: We will exploit the constraint "every element is in the range 0 to n-1". We can take an array arr[] of size n and set all the elements to 0. Whenever we get a value say vall. We will increment the value at arr[var1] index by 1. In the end, we can traverse the array arr and print the repeated values. Additional Space Complexity will be O(n) which will be less than Hash-Table approach.

15. Find the maximum element in a sorted and rotated array.
Complexity: O(logn)
Hint: Use binary search algorithm.

16. Given an array with 'n' elements & a value 'x', find two elements in the array that sums to 'x'.
Hint:
Approach 1: Sort the array.
Approach 2: Using a Hash-Table.