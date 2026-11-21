drawing the original sample, $T$ has variance $\sigma_A^2/n_A = 10^4$ (by Theorem A.5). What is the probability that this statistic $T$ is greater than, say, 5? By standardizing, we find

```
$$P(T \ge 5) = P \left( \frac{T}{100} \ge \frac{5}{100} \right) = P(Z \ge 0.05) = 0.48.$$
```

Thus, with its huge variance of $10^4$, there is nearly a 50% chance of $T$ being greater than 5.

When we pool the two samples, it turns out that the variance of the distribution of $T$ is around $(n_A \sigma_A^2 + n_B \sigma_B^2)/(n_A + n_B) \approx 101$ (plus or minus random variation). Thus, when we perform the permutation test, the resampled $T$'s have variance around $101/n_A \approx 1.01$, or equivalently, a standard deviation about $1.005$ (again, by Theorem A.5). So almost none of the permutation $T$'s will be larger than 5:

```
$$P(T \ge 5) = P \left( \frac{T}{1.005} \ge \frac{5}{1.005} \right) = P(T \ge 4.975) = 0.$$
```

Thus, there is nearly a 50% chance of reporting a $P$-value near 0 and erroneously concluding that the means are not the same.

# ## 3.4 CONTINGENCY TABLES

We now turn to a class of problems that appears at first glance to be very different. Yet the core ideas are the same.

As a start, we address the question of why the two-sample permutation test above is called *permutation testing*. It seems like all we are doing is splitting the data into two samples, with no hint of a permutation. Well, imagine storing the data in a table with two columns and $m + n$ rows; the first column contains labels, for example, $m$ copies of "M" and $n$ copies of "F", while the second contains the numerical data. We may permute the rows of either column, randomly; this is equivalent to splitting the data into two groups randomly.

Table 3.3 illustrates such a permutation of one of the columns in the *beerwings* data.

The idea of permuting the rows of one column generalizes to other situations, including, in this section, the analysis of contingency tables.

In the General Social Survey Case Study in Section 1.6, one question asked to the participant was whether he or she favored or opposed the death penalty for murder. A $5 \times 2$ contingency table summarizing the responses by education is given in Table 3.4.2

We see that a larger percentage of those who had a degree from a junior college favor the death penalty compared to those with a bachelors degree, 81.6% versus 65%. There are other large differences between education groups. Can these differences

2There are only 1307 respondents here compared to the total 2765 originally interviewed because many people chose not to respond to the death penalty question. They have been removed from this analysis.