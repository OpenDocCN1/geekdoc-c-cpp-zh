# TABLE 9.1 Number of flops for Gauss elimination.

| n | Elimination | Back Substitution | Total Flops | 2n^3/3 | Percent Due to Elimination |
|---|---|---|---|---|---|
| 10 | 705 | 100 | 805 | 667 | 87.58% |
| 100 | 671550 | 10000 | 681550 | 666667 | 98.53% |
| 1000 | 6.67 x 10^8 | 1 x 10^6 | 6.68 x 10^8 | 6.67 x 10^9 | 99.85% |

prior to the loop, the number of multiplication/division flops is n(n + 1)/2. These can be added to arrive at a total of

$n^2 + O(n)$

Thus, the total effort in naive Gauss elimination can be represented as

\(\frac{2n^3}{3} + O(n^2) + n^2 + O(n) \xrightarrow{\text{as } n \text{ increases}} \frac{2n^3}{3} + O(n^2)\)
Forward elimination       Back substitution
(9.23)

Two useful general conclusions can be drawn from this analysis:

+   1. As the system gets larger, the computation time increases greatly. As in Table 9.1, the amount of flops increases nearly three orders of magnitude for every order of magnitude increase in the dimension.

+   2. Most of the effort is incurred in the elimination step. Thus, efforts to make the method more efficient should probably focus on this step.

# 9.3 PITFALLS OF ELIMINATION METHODS

Whereas there are many systems of equations that can be solved with naive Gauss elimination, there are some pitfalls that must be explored before writing a general computer program to implement the method. Although the following material relates directly to naive Gauss elimination, the information is relevant for other elimination techniques as well.

# 9.3.1 Division by Zero

The primary reason that the foregoing technique is called “naive” is that during both the elimination and the back-substitution phases, it is possible that a division by zero can occur. For example, if we use naive Gauss elimination to solve

```
2x2 + 3x3 = 8
4x1 + 6x2 + 7x3 = -3
2x1 + x2 + 6x3 = 5
```

the normalization of the first row would involve division by a11 = 0. Problems also can arise when a coefficient is very close to zero. The technique of pivoting has been developed to partially avoid these problems. It will be described in Sec. 9.4.2.