Using the notations developed in this section, we can conclude that the algorithm in Example 18-3 is of order O(1), and the algorithm in Example 18-4 is of O(n). Table 18-8 summarizes the algorithm analysis of the search algorithms discussed earlier.

# TABLE 18-8 Number of Comparisons for a List of Length n

| Algorithm | Successful Search | Unsuccessful Search |
|---|---|---|
| Sequential search | \(\frac{n+1}{2} = \frac{1}{2}n + \frac{1}{2}\), O(n) | n = O(n) |
| Binary search | 2log<sub>2</sub>n - 3 = O(log<sub>2</sub>n) | 2log<sub>2</sub>n = O(log<sub>2</sub>n) |

# Lower Bound on Comparison-Based Search Algorithms

Sequential and binary search algorithms search the list by comparing the target element with the list elements. For this reason, these algorithms are called comparison-based search algorithms. Earlier sections of this chapter showed that a sequential search is of the order n, and a binary search is of the order log<sub>2</sub>n, where n is the size of the list. The obvious question is: Can we devise a search algorithm that has an order less than log<sub>2</sub>n? Before we answer this question, first we obtain the lower bound on the number of comparisons for the comparison-based search algorithms.

**Theorem:** Let L be a list of size n > 1. Suppose that the elements of L are sorted. If SRH(n) denotes the minimum number of comparisons needed, in the worst case, by using a comparison-based algorithm to recognize whether an element x is in L, then SRH(n) ≥ log<sub>2</sub>(n + 1).

**Corollary:** The binary search algorithm is an optimal worst-case algorithm for solving search problems by the comparison method.

From these results, it follows that if we want to design a search algorithm that is of an order less than log<sub>2</sub>n, then it cannot be comparison based.

# Sorting Algorithms

There are several sorting algorithms in the literature. In this chapter, we discuss some of the commonly used sorting algorithms. To compare their performance, we also provide some analysis of these algorithms. These sorting algorithms can be applied to either array-based lists or linked lists. We will specify whether the algorithm being developed is for array-based lists or linked lists.

# Sorting a List: Bubble Sort

Many sorting algorithms are available in the literature. This section describes using the sorting algorithm called the bubble sort to sort a list.