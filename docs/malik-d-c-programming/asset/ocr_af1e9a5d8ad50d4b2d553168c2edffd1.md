+   Greg Goldy 1 75
+   Peter Lamba 4 23
+   Sheila Bower 3 55
+   Mickey Miller 4 67
+   Peter Lamba 1 23
+   Danny Dillion 3 89
+   Mickey Miller 3 89
+   Peter Lamba 2 89
+   Danny Dillion 1 37
+   Sheila Bower 4 89
+   Mickey Miller 2 78
+   Lisa Fisher 1 87
+   Peter Lamba 1 90
+   Danny Dillion 4 56

# QUICK REVIEW

+   1. The sequential search algorithm searches the list for a given item, starting with the first element in the list. It continues to compare the search item with the elements in the list until either the item is found or no more elements are left in the list with which it can be compared.
+   2. On average, the sequential search algorithm searches half of the list.
+   3. For a list of length n, in a successful search, on average, the sequential search makes (n+1)/2 = O(n) comparisons.
+   4. A sequential search is not efficient for large lists.
+   5. A binary search is much faster than a sequential search.
+   6. A binary search requires the list elements to be in order, that is, sorted.
+   7. To search for an item in a list of length 1024, a binary search requires no more than 11 iterations of the loop, and so no more than 22 comparisons.
+   8. For a list of length n, in a successful search, on average, the binary search makes 2logn - 3 key comparisons.
+   9. Let f be a function of n. By the term asymptotic, we mean the study of the function f as n becomes larger and larger without bound.
+   10. Let f and g be real-valued functions. Assume that f and g are nonnegative, that is, for all real numbers n, f(n) >= 0 and g(n) >= 0. We say that f(n) is Big-O of g(n), written f(n) = O(g(n)), if there exist positive constants c and n0 such that f(n) <= cg(n) for all n >= n0.
+   11. Let f(n) be a nonnegative, real-valued function such that f(n) = a_m n^m + a_{m-1} n^{m-1} + ... + a_1 n + a_0, wherein a_i's are real numbers, a_m != 0, n >= 0, and m is a nonnegative integer. Then, f(n) = O(n^m).