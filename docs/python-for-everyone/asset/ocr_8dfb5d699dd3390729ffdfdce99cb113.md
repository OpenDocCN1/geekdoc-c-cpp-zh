**R6.15** Consider the following loop for collecting all elements that match a condition; in this case, that the element is larger than 100.

```
matches = []
for element in values :
    if element > 100 :
        matches.append(element)
```

Trace the flow of the loop, where values contains the elements 110 90 100 120 80. Show two columns, for element and matches.

**R6.16** Trace the algorithm for removing an element described in Section 6.3.7. Use a list values with elements 110 90 100 120 80, and remove the element at index 2.

**R6.17** Give pseudocode for an algorithm that rotates the elements of a list by one position, moving the initial element to the end of the list, like this:

| 2 | 3 | 5 | 7 | 11 | 13 |
|---|---|---|---|---|---|
| 3 | 5 | 7 | 11 | 13 | 2 |

**R6.18** Give pseudocode for an algorithm that removes all negative values from a list, preserving the order of the remaining elements.

**R6.19** Suppose values is a sorted list of integers. Give pseudocode that describes how a new value can be inserted in its proper position so that the resulting list stays sorted.

**R6.20** A run is a sequence of adjacent repeated values. Give pseudocode for computing the length of the longest run in a list. For example, the longest run in the list with elements

1 2 5 5 3 1 2 4 3 2 2 2 3 6 5 6 5 3 1

has length 4.

**R6.21** What is wrong with the following function that aims to fill a list with random numbers?

```
def fillWithRandomNumbers(values) :
    numbers = []
    for i in range(len(values)) :
        values[i] = random.random()
    values = numbers
```

**R6.22** You are given two lists denoting x- and y-coordinates of a set of points in the plane. For plotting the point set, we need to know the x- and y-coordinates of the smallest rectangle containing the points.

How can you obtain these values from the fundamental algorithms in Section 6.3?

![](bbox=[0.8, 0.7, 0.92, 0.8])

**R6.23** Solve the problem described in How To 6.1 by sorting the list first. How do you need to modify the algorithm for computing the total?

**R6.24** Solve the task described in Section 6.6 using an algorithm that removes and inserts elements instead of switching them. Write the pseudocode for the algorithm, assum-