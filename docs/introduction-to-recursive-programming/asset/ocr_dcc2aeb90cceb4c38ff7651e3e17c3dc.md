cases. In addition, the arguments that specify the previous heights of the skylines will be h1 and p2 (see lines 27, 31, and 34). The rest of the code at lines 36-46 is analogous to the code at lines 23-34, and handles the case when x2 < x1.

# 6.8 EXERCISES

# Exercise 6.1 — Implement a divide and conquer algorithm that determines whether a list a contains an element x.

# Exercise 6.2 — Let a be a list of n nonnegative integers. Write a function based on the divide and conquer technique that returns the set of digits shared amongst all of the elements in a, and specify its asymptotic computational cost. For example, for a = {2348, 1349, 7523, 3215}, the solution is {3}. The function should call another one that provides the set of digits in a nonnegative integer. Code this function as well.

# Exercise 6.3 — The maximum sublist problem consists of finding the sublist of contiguous elements within a list of numbers that has the largest sum of its components. For example, given the list [-1, -4, 5, 2, -3, 4, 2, -5], the optimal sublist is [5, 2, -3, 4, 2], whose elements sum up to 10. Given a nonempty input list of numbers a, implement a divide and conquer function that returns the sum of the elements of its maximum sublist.

# Exercise 6.4 — Design a fast recursive polynomial multiplication algorithm based on a divide and conquer decomposition analogous to the one used in Karatsuba's algorithm (see Section 6.4). Code polynomials through lists, as described in Exercise 5.2. The method will need to call functions that add and subtract polynomials. Code these functions as well.

# Exercise 6.5 — Implement a recursive function that receives an n x m matrix (A) and returns its m x n transpose (A'). Use the NumPy package, and the following divide and conquer decomposition that breaks up the input matrix A into four block matrices by dividing each dimension by two:

![](bbox=[0.38, 0.84, 0.62, 0.89])