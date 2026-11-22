# Answers to Quick-Check Exercises

+   1. A data structure is a grouping of related values in main memory.
+   2. type int
+   3. no
+   4. no
+   5. sequential, random
+   6. indexed, sequential
+   7. In fun_one, b can be used as an output parameter or as an input/output parameter. In fun_two, b is strictly an input parameter array.
+   8. The size of b is not needed because the function does not allocate storage for copying parameter arrays. Only the starting address of the actual argument array will be stored in the formal parameter.
+   9. As long as scanf continues to return a value of 1, unless the subscript i is >5, the loop body will update the product variable, and store the value of the product in the next element of nums, and will increment the loop counter. The loop exits on EOF (scanf returns a negative value e), on invalid data, or on i no longer being less than 5.
+   10. p has six elements: p[0][0], p[0][1], p[1][0], p[1][1], p[2][0], p[2][1].
+   11. By looking at the function call sort_items, you can tell that the items of the array will be sorted as the offset of the array and the size of the array have been passed as arguments in the function call.
+   12. a. Loops
+       b. 0
+       c. Loops
+       4 3 2 1 0

# Review Questions

+   1. Identify an error in the following C statements:
+      int p[12], i;
+      for (i = 12; i > 0; --i)
+          p[i] = i * i;
+   2. Will the error be detected? If so, when?
+   3. Declare an array of type integer values called months that can be referenced by using any month of the year as a subscript, where 0 represents January, 1 represents February, and so on.