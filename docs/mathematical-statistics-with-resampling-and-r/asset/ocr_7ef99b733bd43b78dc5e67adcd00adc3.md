| $x_1^i$ | $x_2^i$ | $x_3^i$ | $\bar{x}^i$ |
| :--- | :--- | :--- | :--- |
| 3969 | 3969 | 3969 | 3969 |
| 3969 | 3969 | 3204 | 3714 |
| 3969 | 3969 | 2892 | 3610 |
| 3969 | 3204 | 3969 | 3714 |
| 3969 | 3204 | 3204 | 3459 |
| 3969 | 3204 | 2892 | 3355 |
| 3969 | 2892 | 3969 | 3610 |
| 3969 | 2892 | 3204 | 3355 |
| 3969 | 2892 | 2892 | 3251 |
| 3204 | 3969 | 3969 | 3714 |
| 3204 | 3969 | 3204 | 3459 |
| 3204 | 3969 | 2892 | 3355 |
| 3204 | 3204 | 3969 | 3459 |
| 3204 | 3204 | 3204 | 3204 |
| 3204 | 3204 | 2892 | 3100 |
| 3204 | 2892 | 3969 | 3355 |
| 3204 | 2892 | 3204 | 3100 |
| 3204 | 2892 | 2892 | 3000 |
| 2892 | 3969 | 3969 | 3610 |
| 2892 | 3969 | 3204 | 3355 |
| 2892 | 3969 | 2892 | 3251 |
| 2892 | 3204 | 3969 | 3355 |
| 2892 | 3204 | 3204 | 3100 |
| 2892 | 3204 | 2892 | 3000 |
| 2892 | 2892 | 3969 | 3251 |
| 2892 | 2892 | 3204 | 3000 |
| 2892 | 2892 | 2892 | 2892 |

# BOOTSTRAP FOR A SINGLE POPULATION

Given a sample of size $n$ from a population,

+   1. Draw a resample of size $n$ with replacement from the sample. Compute a statistic that describes the sample, such as the sample mean.
+   2. Repeat this resampling process many times, say 10,000.
+   3. Construct the bootstrap distribution of the statistic. Inspect its spread, bias, and shape.

**Remark** One technical point—there are $n^n$ samples where order matters, but only \(\binom{n+r-1}{r-1}\) unordered samples (see Exercise 5), a much smaller number. For exhaustive calculations we could use unordered samples and be careful to keep track of the