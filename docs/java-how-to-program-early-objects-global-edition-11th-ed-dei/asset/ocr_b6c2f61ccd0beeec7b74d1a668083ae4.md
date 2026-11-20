from 1 to 4 minutes. Also, each customer is serviced at random integer intervals of from 1 to 4 minutes. Obviously, the rates need to be balanced. If the average arrival rate is larger than the average service rate, the queue will grow infinitely. Even with “balanced” rates, randomness can still cause long lines. Run the supermarket simulation for a 12-hour day (720 minutes), using the algorithm in Fig. 21.21. Then answer each of the following:

+   a) What is the maximum number of customers in the queue at any time?
+   b) What is the longest wait any one customer experiences?
+   c) What happens if the arrival interval is changed from 1 to 4 minutes to 1 to 3 minutes?

```
1 Choose a random integer between 1 and 4 to determine the minute at which the first customer arrives.
2
3 At the first customer’s arrival time, do the following:
4 Determine customer’s service time (random integer from 1 to 4).
5 Begin servicing the customer.
6 Schedule arrival time of next customer (random integer 1 to 4 added to the current time).
7
8 For each simulated minute of the day, consider the following:
9 If the next customer arrives, proceed as follows:
10 Say so.
11 Enqueue the customer.
12 Schedule the arrival time of the next customer.
13
14 If service was completed for the last customer, do the following:
15 Say so.
16 Dequeue next customer to be serviced.
17 Determine customer’s service completion time (random integer from 1 to 4 added to the current time).
18
```

![](bbox=[0.13, 0.59, 0.55, 0.61])

+   21.16 (Allowing Duplicates in a Binary Tree) Modify Figs. 21.15 and 21.16 to allow the binary tree to contain duplicates.
+   21.17 (Processing a Binary Search Tree of Strings) Write a program based on the program of Figs. 21.15 and 21.16 that inputs a line of text, tokenizes it into separate words, inserts the words in a binary search tree and prints the inorder, preorder and postorder traversals of the tree.
+   21.18 (Duplicate Elimination) In this chapter, we saw that duplicate elimination is straightforward when creating a binary search tree. Describe how you’d perform duplicate elimination when using only a one-dimensional array. Compare the performance of array-based duplicate elimination with the performance of binary-search-tree-based duplicate elimination.
+   21.19 (Depth of a Binary Tree) Modify Figs. 21.15 and 21.16 so the Tree class provides a method getDepth that determines how many levels are in the tree. Test the method in an application that inserts 20 random integers into a Tree.
+   21.20 (Recursively Print a List Backward) Modify the List<E> class of Fig. 21.3 to include method printListBackward that recursively outputs the items in a linked-list object in reverse order. Write a test program that creates a list of integers and prints the list in reverse order.
+   21.21 (Recursively Search a List) Modify the List<E> class of Fig. 21.3 to include method search that recursively searches a linked-list object for a specified value. The method should return a ref-