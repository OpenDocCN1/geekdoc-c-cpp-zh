# THEORETICAL FOUNDATIONS Complexity of Searching and Sorting, continued

Now let's turn to sorting. Function Sort contains nested For loops. The total number of iterations is the product of the iterations performed by the two loops. The outer loop executes N - 1 times. The inner loop also starts out executing N - 1 times, but steadily decreases until it performs just one iteration: The inner loop executes N/2 iterations. The total number of iterations is thus

```
((N - 1) x N) / 2
```

Ignoring the constant factor and lower-order term, this is N^2 iterations, and Sort is an O(N^2) algorithm. Whereas BinarySearch takes only 30 iterations to search a sorted array of 1 billion values, putting the array into order takes Sort approximately 1 billion times 1 billion iterations!

We mentioned that the SortedList::Insert algorithm forms the basis for an insertion sort, in which values are inserted into a sorted list as they are input. On average, SortedList::Insert must shift down half of the values (N/2) in the list; thus it is an O(N) algorithm. If SortedList::Insert is called for each input value, we are executing an O(N) algorithm N times, therefore, an insertion sort is an O(N^2) algorithm.

Is every sorting algorithm O(N^2)? Most of the simpler ones are, but O(N x log N) sorting algorithms exist. Algorithms that are O(N x log N) are much closer in performance to O(N) algorithms than are O(N^2) algorithms. For example, if N is 1 million, then an O(N^2) algorithm takes 1 million times 1 million (1 trillion) iterations, but an O(N x log N) algorithm takes only 20 million iterations—that is, it is 20 times slower than the O(N) algorithm but 50,000 times faster than the O(N^2) algorithm.

+   13.4.1 How does a sorted list ADT differ from a list ADT that includes a sort operation? (pp. 681–682)
+   13.4.2 When inserting into a sorted list, what happens to the components that precede the insertion point and the components that follow it? (pp. 683–685)
+   13.4.3 Where does the binary search algorithm get its name? (p. 686)
+   13.4.4 Which operations in a sorted list are different from the operations in an unsorted list, and how do they differ? (p. 682)
+   13.4.5 What condition ends a binary search? (p. 686)
+   13.4.6 What is binary search analogous to in the real world? (p. 686)