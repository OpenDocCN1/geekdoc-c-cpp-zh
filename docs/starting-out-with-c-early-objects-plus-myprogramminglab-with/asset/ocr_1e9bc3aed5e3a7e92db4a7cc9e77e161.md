place examined or is not in the array). In fact, the algorithm may perform m comparisons where m is any value from 1 to n. In cases where an algorithm may perform different amounts of work for different inputs of the same size, it is common to measure the efficiency of the algorithm by the work done on an input of size n that requires the most work. This is called measuring the algorithm by its worst-case complexity function.

# Worst-Case Complexity of Algorithms

The worst-case complexity function f(n) of an algorithm is the number of steps it performs on an input of size n that requires the most work. It gives an indication of the longest time the algorithm will ever take to solve an instance of size n and is a good measure of efficiency to use when we are looking for a performance guarantee.

Let's determine the worst-case complexity of binary search, which was introduced earlier in this chapter. This algorithm is used to locate an item X in an array sorted in ascending order. The worst case occurs when X is not found in the array. In this case, as we will see, the algorithm performs L + 1 steps, where L is the number of loop iterations.

Here is the binary search algorithm to search an array of n elements.

```
Algorithm 3:
1: first = 0
2: last = n - 1 // n - 1 is the subscript of the last element.
3: found = false
4: position = -1
5: while found is not true and first <= last
6: middle = (first + last) / 2
7: if a[middle] = X
8: found = true
9: position = middle
10: Else if a[middle] > X
11: last = middle - 1
12: Else
13: first = middle + 1
14: End If
15: End While
16: // When the loop terminates, position holds the subscript
17: // where the value matching X was found, or holds -1 if
18: // the value was not found.
```

The algorithm consists of some initialization of variables followed by a loop. The initialization requires constant time and can therefore be considered to be one basic operation. Likewise, each iteration of the loop is a basic step because increasing the number of entries in the array does not increase the amount of time required by a single iteration of the loop. This shows that the number of steps required by binary search is L + 1. Now L is approximately equal to the integer part of log2n, the logarithm of n to the base 2. To see this, notice that the size of the array to be searched is initially n, and each iteration reduces the size of the remaining portion of the array by approximately one half. Because each loop iteration at most two comparisons, binary search performs a total of 2 log2n comparisons. We can summarize our findings as follows:

In the worst case, binary search requires time proportional to log2n.