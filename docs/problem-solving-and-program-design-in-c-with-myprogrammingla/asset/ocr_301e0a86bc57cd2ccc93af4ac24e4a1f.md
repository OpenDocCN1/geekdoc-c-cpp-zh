# # ITERATIVE ALGORITHM FOR BINARY SEARCH

+   1. Let bottom be the subscript of the initial array element.
+   2. Let top be the subscript of the last array element.
+   3. Let found be false.
+   4. Repeat as long as bottom isn't greater than top and the target has not been found.
+   5. Let middle be the subscript of the element halfway between bottom and top.
+   6. If the element at middle is the target
+      7. Set found to true and index to middle.
+      else if the element at middle is larger than the target
+      8. Let top be middle – 1.
+      else
+      9. Let bottom be middle + 1.

Develop a recursive binary search algorithm, and write and test a function `binary_search` that implements the algorithm for an array of integers.

+   7. Write a recursive function that displays all the binary (base 2) numbers represented by a string of xs, 0s, and 1s. The xs represent digits that can be either 0 or 1. For example, the string `1x0x` represents the numbers 1000, 1001, 1101, 1101. The string `xx1` represents 001, 011, 101, 111. Hint: Write a helper function `replace_first_x` that builds two strings based on its input argument. In one, the first x is replaced by a 0, and in the other by a 1. The set function `element` may be useful too.
+   8. The version of the selection sort that we studied in Chapter 7 places the smallest value in the initial array element, the second smallest in the next element, and so on. Implement this version recursively.
+   9. In Chapter 5 we studied the bisection method of approximating a root of a function on an interval that contains an odd number of roots. Write a recursive function `find_root` that could be called by function `bisect` of Fig. 5.19 to handle any nonerror case, that is, any case involving an interval that definitely contains an odd number of roots. This problem lends itself to a recursive solution because there are two clearly defined simple cases: (a) when the function’s value at the midpoint of the interval is actually zero, and (b) when the length of the interval is less than epsilon. Moreover, in all other cases the problem is naturally redefined as a simpler version of itself—a search within a shorter interval. Test your function by running a revised version of the program in Fig. 5.19. Simply replace the `while` loop of `bisect` by a call to `find_root`, and return its result as the value of `bisect`.
+   10. Write and test a merge function that uses a recursive algorithm to merge two sorted arrays of integers. Neither list contains duplicates, and the resulting list should not contain duplicates either. Hint: You may want to call a helper function from `merge`.