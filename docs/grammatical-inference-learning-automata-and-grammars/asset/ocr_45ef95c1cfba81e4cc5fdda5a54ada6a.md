# Table 3.1. A cost matrix.

| | \(\lambda\) | a | b |
|---|---|---|---|
| \(\lambda\) | 0 | 0.5 | 0.7 |
| a | 0.5 | 0 | 1.3 |
| b | 0.7 | 1.3 | 0 |

**Example 3.4.5.** \(d_{edit}(abaa, aab) = 2\). abaa rewrites into aab via (for instance) a deletion of the "b" and a substitution of the last "a" by a "b".

In the most general case the cost of each operation may not be 1. The cost is then given by a *cost matrix*. An example of such a matrix can be found in Table 3.1. Cost matrices are an important part of the edit distance: if one does understand the point of counting the number of errors in a text, clearly, in many applications, some errors are more probable (and thus have less cost) that others. For instance, in biology, certain mutations are easier, and in copying a text one might make more errors through using one key instead of its neighbour on the keyboard.

Certain conditions have to be met for the edit distance with costs still to be a metric: the cost matrix has itself to be symmetric.

With the matrix in Table 3.1 this is the case, but the cost matrix does not respect the triangular inequality as C[b][a] = 1.3 > C[a][a] + C[b][b] = 0.5 + 0.7. We leave the consequences of this remark as an exercise (Exercise 3.8, page 66).

**General algorithm.** The definition of the edit distance does not provide us with a direct algorithm. Indeed using something like 'recursively trying out all possible operations' will end up with an exponential amount of work.

The correct (yet inefficient) formula is:

```
d_{edit}(xa, yb) = min \begin{cases} d_{edit}(xa, y) + C[\lambda][b] \\ d_{edit}(x, y) + C[a][b] \\ d_{edit}(x, yb) + C[a][\lambda] \end{cases}
```

In the above, C[a][b] refers to the cost of substituting symbol a by symbol b, C[a][\(\lambda\)] to the cost of erasing symbol a, and C[\(\lambda\)][b] to the cost of inserting symbol b. One way to compute this efficiently is through dynamic programming. This is what Algorithm 3.1 does.

We show in Table 3.2 an example computation of the edit distance between strings abbaa and abacaabb for the unit matrix (all operations are worth 1). It should be noticed that the same table can easily be interpreted to find the number of optimal alignments or paths from one string to the other, or to explore the different optimal paths.