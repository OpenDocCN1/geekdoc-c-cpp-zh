# Output 4.17 (continued)

Geweke Diagnostics

| Parameter | z | Pr > |z| |
|---|---|---|
| Intercept | 0.8086 | 0.4188 |
| fin | 1.4737 | 0.1406 |
| age | -0.0764 | 0.9391 |
| race | -0.4365 | 0.6625 |
| wexp | -0.6223 | 0.5337 |
| mar | 0.7653 | 0.4441 |
| paro | -0.0576 | 0.9541 |
| prio | -1.0156 | 0.3098 |
| Scale | 1.3244 | 0.1854 |

Output 4.18 displays the plots that are produced by default when the BAYES statement is used. Only the plots for the AGE coefficient are shown. We have already considered the autocorrelation plot. The top plot is a trace plot of the sampled values of the AGE coefficient across the sequence of iterations, from 2,000 to 12,000. The first 2,000 values are not shown because they are considered burn-in iterations and are not used in calculating any of the estimates. Ideally, the trace plot should look like white noise (that is, it should have no pattern whatsoever). Certainly, we don’t want to see any upward or downward trends, nor any evidence that the variability is increasing or decreasing. The plot shown here is consistent with the relatively high levels of autocorrelation that persist up to about lag 10.

The last plot is a graph of the empirical density function for the posterior distribution. These graphs typically look similar to normal distributions, especially if the sample size is large. In this example, the bulk of the distribution is clearly well above 0, consistent with the 95% credible intervals in Output 4.17 that do not include zero.