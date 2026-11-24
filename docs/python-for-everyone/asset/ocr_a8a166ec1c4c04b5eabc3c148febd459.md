```
def swap(a, i, j) :
    temp = a[i]
    a[i] = a[j]
    a[j] = temp

# Start the program.
main()
```

+   29. Walk through the algorithm that we developed in this section, using two paper clips to indicate the positions for i and j. Explain why there are no bounds errors in the pseudocode.

+   30. Take out some coins and simulate the following pseudocode, using two paper clips to indicate the positions for i and j.
+   
+   i = 0
+   j = length - 1
+   While i < j
+       Swap elements at positions i and j.
+       Increment i.
+       Increment j.
+   
+   What does the algorithm do?

+   31. Consider the task of rearranging all elements in a list so that the even numbers come first. Otherwise, the order doesn't matter. For example, the list
+   1 4 14 2 3 5 6 23
+   could be rearranged to
+   4 2 14 6 1 3 5 23 1
+   Using coins and paperclips, discover an algorithm that solves this task by swapping elements, then describe it in pseudocode.

+   32. Discover an algorithm for the task of Self Check 31 that uses removal and insertion of elements instead of swapping.

+   33. Consider the algorithm in Section 4.5.3 that finds the largest element in a sequence of inputs—not the largest element in a list. Why is this algorithm better visualized by picking playing cards from a deck rather than arranging toy soldiers in a sequence?

![](bbox=[0.75, 0.64, 0.92, 0.72])

+   34. In Python, one can use the slice operator (Special Topic 6.2) to swap two halves of a list:
+   
+   n = len(values)
+   values = values[n // 2 : ] + values[n // 2 : ]
+   
+   Compare the number of elements moved using this approach versus the one used in Section 6.6.

+   35. How might you discover the solution to Self Check 34 by manipulating physical objects?