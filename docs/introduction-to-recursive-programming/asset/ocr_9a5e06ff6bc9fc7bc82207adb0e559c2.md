The runtime cost analysis of the algorithm is similar to that of the quickselect algorithm. The main difference is that, instead of solving one subproblem, quicksort invokes itself twice. The best case occurs when the pivot is always located at the middle position of the list. In that case, the running time can be characterized by:

```
T(n) = \begin{cases} 1 & \text{if } n \le 1, \\ 2T(n/2) + cn & \text{if } n > 1, \end{cases}
```

where \( T(n) \in \Theta(n \log n) \). Instead, the worst case occurs when the pivot is always located at an extreme of the list. In that case the runtime cost is determined by:

```
T(n) = \begin{cases} 1 & \text{if } n \le 1, \\ T(n-1) + cn & \text{if } n > 1, \end{cases}
```

which is a quadratic function (\( T(n) \in \Theta(n^2) \)).

# 6.3 MAJORITY ELEMENT IN A LIST

A list is said to have a “majority element” if more than half of its entries are identical. In this classical problem the goal consists of determining whether a list a of length n has a majority element, and, if so, to find that element. In addition, the problem assumes that the elements can only be compared in \(\Theta(1)\) (constant) time by using the equality (==) operator. In other words, we are not allowed to compare them through relations such as <, >, \(\le\), or \(\ge\) (the examples will use integers, but not those operators).

There are several divide and conquer variants that solve the problem. We will consider a method that returns a tuple (it could also be a list) containing three values that indicate:

+   a) Whether the list contains a majority element (Boolean).
+   b) The majority element if it exists. Otherwise this value is irrelevant (the function could simply return None).
+   c) The number of occurrences of the majority element (0 if it does not exist).

The size of the problem is n. A first base case can correspond to an empty list, where the result would be the tuple (False, x, 0). The value