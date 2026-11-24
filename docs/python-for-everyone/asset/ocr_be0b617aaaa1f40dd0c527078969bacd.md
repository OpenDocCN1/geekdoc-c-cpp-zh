# 12.7.4 Logarithmic Time

An algorithm that cuts the size of work in half in each step runs in O(log(n)) time.

Logarithmic time estimates arise from algorithms that cut work in half in each step. You have seen this in the algorithms for binary search and merge sort.

In particular, when you use sorting or binary search in a phase of an algorithm, you will encounter logarithms in the big-Oh estimates.

Consider this idea for improving our algorithm for finding the most frequent element. Suppose we first sort the list:

![](bbox=[0.421, 0.233, 0.782, 0.253])

That cost us O(n log(n)) time. If we can complete the algorithm in O(n) time or even in O(n log n) time, we will have found a better algorithm than the O(n^2) algorithm of the preceding sections.

To see why this is possible, imagine traversing the sorted list. As long as you find a value that was equal to its predecessor, you increment a counter. When you find a different value, save the counter and start counting anew:

| values: | 4 | 5 | 5 | 7 | 7 | 7 | 8 |
| counts: | 1 | 1 | 2 | 1 | 2 | 3 | 1 |

Or in code,

```
count = 0
for i in range(len(values)) :
    count = count + 1
    if i == len(values) - 1 or values[i] != values[i + 1] :
        counts[i] = count
        count = 0
```

That's a constant amount of work per iteration, even though it visits two elements:

![](bbox=[0.471, 0.583, 0.722, 0.803])

2n is still O(n). Thus, we can compute the counts in O(n) time from a sorted list. The entire algorithm is now O(n log n)).

Note that we don't actually need to keep all counts, only the highest one that we encountered so far (see Exercise P12.7). That is a worthwhile improvement, but it does not change the big-Oh estimate of the running time.