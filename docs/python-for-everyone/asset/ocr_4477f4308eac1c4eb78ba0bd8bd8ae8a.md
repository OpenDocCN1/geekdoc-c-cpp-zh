In fact, then there is no reason to keep track of the smallest value any longer. It is simply values[smallestPosition]. With this insight, we can adapt the algorithm as follows:

```
smallestPosition = 0
for i in range(1, len(values)) :
   if values[i] < values[smallestPosition] :
      smallestPosition = i
```

![](bbox=[0.08, 0.2, 0.22, 0.28])

+   24. Suppose our task was instead to replace the minimum value with zero. (If the minimum occurs multiple times, only replace one of them.) Which operations from Section 6.2 can achieve this task? How can you achieve the task more efficiently?
+   
+   25. Suppose you are simply asked to compute the sum of all values without the smallest one. Describe how you can solve this task without actually removing the minimum.
+   
+   26. How can you print the number of positive and negative values in a given list, using one or more of the algorithms in Section 6.3?
+   
+   27. Modify the algorithm of Section 6.3.3 to print all positive values in a list, separated by commas.
+   
+   28. How can the algorithm of Section 6.3.6 help you with Self Check 27?

Practice It Now you can try these exercises at the end of the chapter: R6.24, R6.25.

# HOW TO 6.1 Working with Lists

![](bbox=[0.07, 0.54, 0.18, 0.65])

In many data processing situations, you need to process a sequence of values. This How To walks you through the steps for storing input values in a list and carrying out computations with the list elements.

# Problem Statement

A final quiz score is computed by adding all the scores, except for the lowest two. For example, if the scores are

+   8 4 7 8.5 9.5 7 5 10

then the final score is 50. Write a program to compute a final score in this way.

![](bbox=[0.56, 0.55, 0.89, 0.75])

# Step 1 Decompose your task into steps.

You will usually want to break down your task into multiple steps, such as

+   • Reading the data into a list.
+   • Processing the data in one or more steps.
+   • Displaying the results.

When deciding how to process the data, you should be familiar with the list operations and algorithms in Sections 6.2 and 6.3. Most processing tasks can be solved by using one or more of these algorithms.