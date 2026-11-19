# Listing 6.2 Merge sort method.

```
def merge_sort(a):
    n = len(a)
    if n <= 1:
        return a
    else:
        a1 = merge_sort(a[0:n // 2])
        a2 = merge_sort(a[n // 2:n])
        return merge(a1, a2)
```

dividing the input list in two halves, giving rise to two different subproblems of (roughly) half the size of the original’s. The following diagram shows a concrete example of the recursive thought process associated with the algorithm:

| Inputs | Results |
|---|---|
| [7, 3, 4, 8, 4, 6, 4, 6] | [3, 4, 4, 4, 6, 6, 7, 8] |
| [7, 3, 4, 8] | [3, 4, 7, 8] |
| [4, 6, 4, 6] | [4, 4, 6, 6] |

The recursive case is more complicated than in previous examples, since the final sorted list cannot be obtained through a simple operation (e.g., addition, computing the maximum of two numbers, concatenating two lists, etc.). In this case, it is necessary to solve a new problem in order to combine the solutions to the subproblems. In particular, the recursive case needs to “merge” two sorted lists (the outputs of the subproblems) in order to produce the final sorted list. Assuming we have a function `merge` that solves this problem (see below), the succinct code in Listing 6.2 implements the merge sort method. Note the readability of the code and the simplicity of the algorithm, which conforms perfectly to the divide and conquer strategy.

The runtime cost for this algorithm is:

```
T(n) = \begin{cases} 1 & \text{if } n <= 1, \\ 2T(n/2) + f(n) & \text{if } n > 1, \end{cases}
```