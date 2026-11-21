| | Females | | | | Males | | | |
|---|---|---|---|---|---|---|---|---|
| 4 | 5 | 5 | 6 | 7 | 7 | 8 | 8 | 11 | 13 |
| 7 | 8 | 9 | 11 | 12 | 13 | 14 | 16 | 16 | 17 |
| 12 | 13 | 13 | 14 | 14 | 17 | 18 | 18 | 21 | 21 |

Suppose there really is no gender influence on the number of hot wings consumed by bar patrons. Then, the 30 numbers come from a single population, and the way they were divided into two groups (by labeling some as male and others as female) was essentially random, and any other division is equally likely. For instance, the distribution of hot wings consumed might have been as below:

| | Females | | | | Males | | | |
|---|---|---|---|---|---|---|---|---|
| 5 | 6 | 7 | 8 | | 4 | 5 | 7 | 8 | 9 |
| 8 | 11 | 12 | 13 | 14 | 11 | 12 | 13 | 13 | 13 |
| 14 | 14 | 16 | 16 | 21 | 17 | 17 | 18 | 18 | 21 |

In this case, the difference in means is 12.4 - 11.47 = 0.93.

We could proceed, as in the mice example, calculating the difference in means for every possible way to split the data into two samples of size 15 each. This would result in \(\binom{30}{15} = 155117520\) differences! In practice, such exhaustive calculations are impractical unless the sample sizes are small, so we resort to sampling instead.

We create a permutation resample, or resample for short, by drawing m = 15 observations without replacement from the pooled data to be one sample (the males), leaving the remaining n = 15 observations to be the second sample (the females). We calculate the statistic of interest, for example, difference in means of the two samples. We repeat this many times (1000 or more). The P-value is then the fraction of times the random statistic exceeds¹ the original statistic.

We follow this algorithm:

+   **TWO-SAMPLE PERMUTATION TEST**
+   
+   Pool the m + n values.
+   repeat
+     Draw a resample of size m without replacement.
+     Use the remaining n observations for the other sample.
+     Calculate the difference in means or another statistic that compares samples.
+   until we have enough samples
+   Calculate the P-value as the fraction of times the random statistics exceed the original statistic. Multiply by 2 for a two-sided test.
+   Optionally, plot a histogram of the random statistic values.