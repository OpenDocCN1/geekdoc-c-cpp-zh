# FIGURE 10-10 Empirical comparison of merge sort and Quicksort

| N | Merge sort | Quicksort |
|---|---|---|
| 10 | 0.0000128 sec | 0.0000014 sec |
| 50 | 0.0000887 sec | 0.0000120 sec |
| 100 | 0.000196 sec | 0.0000288 sec |
| 500 | 0.00110 sec | 0.000200 sec |
| 1000 | 0.00236 sec | 0.000456 sec |
| 5000 | 0.0129 sec | 0.00284 sec |
| 10,000 | 0.027 sec | 0.00608 sec |
| 50,000 | 0.156 sec | 0.0365 sec |
| 100,000 | 0.324 sec | 0.0774 sec |

case—which paradoxically consists of a vector that is already sorted—the performance degenerates to O(N^2). Despite this inferior behavior in the worst case, Quicksort is so much faster in practice than most other algorithms that it has become the standard choice for general sorting procedures.

There are several strategies you can use to increase the likelihood that the pivot is in fact close to the median value in the vector. One simple approach is to have the Quicksort implementation choose the pivot element at random. Although it is still possible that the random process will choose a poor pivot value, it is unlikely that it would make the same mistake repeatedly at each level of the recursive decomposition. Moreover, there is no distribution of the original vector that is always bad. Given any input, choosing the pivot randomly ensures that the average-case performance for that vector would be O(N log N). Another possibility, which is explored in more detail in exercise 6, is to select a few values, typically three or five, from the vector and choose the median of those values as the pivot.

You do have to be somewhat careful as you try to improve the algorithm in this way. Picking a good pivot improves performance, but also costs some time. If the algorithm spends more time choosing the pivot than it gets back from making a good choice, you will end up slowing down the implementation rather than speeding it up.

# 10.6 Mathematical induction

Earlier in the chapter, I asked you to rely on the fact that the sum

```
N + N–1 + N–2 + . . . + 3 + 2 + 1
```