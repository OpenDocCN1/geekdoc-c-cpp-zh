![](bbox=[0.14, 0.1, 0.79, 0.31])

FIGURE 10.3 An example illustrating how the best alignment score of DNA sequences “GAGAATCTTGTA” and “GTACGT” can be calculated in a row-by-row fashion, starting from the top left corner, with w = 1 and y = 0. The arrows show the dependencies between matrix cells, as mentioned by Eq. (10.5).

$H$ and initialize its first row and column to zero (corresponding to the base cases of Eq. (10.6)). Then, the computation can be done row-by-row or column-by-column, so that the previous values required at every step have been calculated. The best score will be deposited at the $H[M][N]$ location. An illustration of the calculation is shown in Fig. 10.3.

The example in Fig. 10.3 seems to indicate that the calculation has to be performed sequentially. However, as the max operator used in Eq. (10.5) is associative and commutative, we can perform the calculation of each row $j$ in two parallelizable steps:

+   1. Use a transformation algorithm to calculate temporary values for the current row using the previous row according to:

```
$$H_{temp}(j, i) = max \begin{cases} H(j-1, i) - y \\ H(j-1, i-1) + w & \text{if } S[i] = T[j] \end{cases}.$$ (10.7)
```

+   2. Use a scan algorithm to calculate the final values according to

```
$$H(j, i) = max \begin{cases} H_{temp}(j, i) \\ H_{temp}(j, i-1) - y \end{cases}.$$ (10.8)
```

An example of the successful application of this idea is shown in Fig. 10.4, where the calculation of a row of the $H$ matrix used in Fig. 10.3 is performed.

The row-by-row (or column-by-column) calculation means that if we are only interested in the best score, we need to allocate only two rows (columns). This is the approach followed in Listing 10.16, where it is also assumed that $w = 1$ and $y = 0$, i.e., no penalty is accumulated for inserting gaps.