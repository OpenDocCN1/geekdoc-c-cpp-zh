
## TABLE 3.7 Counts of Candy Preferences

| Gender | Flavor 1 | Flavor 2 | Flavor 3 | Row Sum |
|---|---|---|---|---|
| Boys | 42 | 20 | 38 | 100 |
| Girls | 33 | 27 | 50 | 110 |
| Column sum | 75 | 47 | 88 | 210 |

This seems very similar to the death penalty example, except that here the number of boys and girls is fixed in advance; in the death penalty example, the number of people in each education level depended on the original random survey (in other words, a different random sample would have resulted in a different number of people at each education level). This distinction turns out to matter—we will use exactly the same test statistic and procedures for computing \(P\)-values and null distributions.

There is a second difference, that we may express the parameters and hypotheses differently. In the earlier example, we worked with a matrix of parameters \(p_{ij}\) that added to 1 for the whole table. Here we work with parameters for each population.

Let \(\pi_{ij}\) denote the proportion of gender \(i\) that prefer candy \(j\), where \(i = B, G; j = 1, 2, 3\); within each row, these probabilities add to 1. We test

```
\(H_0: \pi_{B1} = \pi_{G1}, \quad \pi_{B2} = \pi_{G2}, \quad \pi_{B3} = \pi_{G3};\)
\(H_A\): at least one of the equalities does not hold.
```

If the null hypothesis is true, there is a single set of preferences \(\pi_1 = \pi_{B1} = \pi_{G1}, \pi_2 = \pi_{B2} = \pi_{G2},\) and \(\pi_3 = \pi_{B3} = \pi_{G3}\). We estimate these probabilities using the sample proportions

```
\(\hat{p}_1 = \frac{75}{210} = 0.3571, \quad \hat{p}_2 = \frac{47}{210} = 0.2238, \quad \hat{p}_3 = \frac{88}{210} = 0.4190.\)
```

The estimated expected counts of the six cells are obtained by multiplying these proportions by 100 (for the boys row) or 110 (for the girls) row.

In spite of the different parameterization, the expected counts are the same as using \(R_i C_j / n\). For example, the expected number of boys who like flavor 1 is \(\hat{p}_1 \times 100 = (75/210) \times 100 = R_1 C_1 / n = 35.71\). We use the same test statistic:

```
\(C = \sum_{\text{all cells}} \frac{(\text{observed} - \text{expected})^2}{\text{expected}}\)
\(= \frac{(42 - 35.71)^2}{35.71} + \frac{(20 - 22.38)^2}{22.38} + \frac{(38 - 41.90)^2}{41.90}\)
\(+ \frac{(33 - 39.281)^2}{39.281} + \frac{(27 - 24.618)^2}{24.618} + \frac{(50 - 46.09)^2}{46.09}\)
\(= 3.2902.\)
```

As before, we may compare this statistic to a permutation distribution, or a \(\chi^2\) distribution with \((2-1)(3-1) = 2\) degrees of freedom. The P-value using the \(\chi^2\) approximation is 0.193; so if the null hypothesis is true, then about 19.3% of samples from the same two populations would result in a test statistic as large or larger than this one. We conclude that the two populations could well be the same in their preferences for the three flavors. If there are differences, they are not large enough to distinguish from the random noise of sampling.

More generally, consider samples of size \(R_i, i = 1, 2, \dots, I\) from \(I\) independent populations. Suppose each individual can be classified as one of \(J\) different types and let \(N_{ij}\) denote the number of individuals from population \(i\) of type \(j\). The data can be summarized as in Table 3.6.

Let \(\pi_{ij}\) be the probability that an observation from population \(i\) falls in column \(j\) (like the conditional probability of column \(j\) given row \(i\)). We test
\(H_0: \pi_{1j} = \pi_{2j} = \dots = \pi_{Ij}, \quad j = 1, 2, \dots, J,\)
\(H_A\): Equality does not hold for some \(i, j\)

using the test statistic
\(c = \sum_{i=1}^I \sum_{j=1}^J \frac{(N_{ij} - R_i C_j / n)^2}{R_i C_j / n}.\) (3.6)

If the null hypothesis is true and sample sizes are large, then the test statistic has an approximate \(\chi^2\) distribution with \((I-1)(J-1)\) degrees of freedom.

### R Note:

The chisq.test command also accepts a contingency table as an argument. Use the rbind command to bind the values in Table 3.7 by row.

```
> candy.mat <- rbind(c(42,20,38), c(33,27,50)) # create matrix
> candy.mat # check output
     [,1] [,2] [,3]
[1,]   42   20   38
[2,]   33   27   50
> chisq.test(candy.mat)
Pearson's chi-squared test without Yates' continuity correction

data:  candy.mat
X-squared = 3.2902, df = 2, p-value = 0.193
```

## 3.7 GOODNESS-OF-FIT: ALL PARAMETERS KNOWN

The chi-square statistic is useful in other situations to compare differences between observed and expected counts, including goodness-of-fit tests, to check whether the data fit a probability model.

### Example 3.8

Barnsley et al. (1992) investigated the relationship between month of birth and achievement in sport. Birth dates were collected for players in teams competing in the 1990 World Cup soccer games.

| | Aug-Oct | Nov-Jan | Feb-April | May-July |
|---|---|---|---|---|
| Observed | 150 | 138 | 140 | 100 |

We wish to test whether these data are consistent with the hypothesis that birthdays of soccer players are uniformly distributed across the four quarters of the year. Let \( p_i \) denote the probability of a birth occurring in the \( i \)th quarter; the hypotheses are as follows:

\( H_0: p_1 = 1/4, \quad p_2 = 1/4, \quad p_3 = 1/4, \quad p_4 = 1/4, \quad H_A: p_i \neq 1/4 \text{ for at least one } i. \)

There were a total of \( n = 528 \) players considered for this study, so the expected count for each quarter is \( 528/4 = 132 \). Thus, the test statistic is

\( c = \frac{(150-132)^2}{132} + \frac{(138-132)^2}{132} + \frac{(140-132)^2}{132} + \frac{(100-132)^2}{132} = 10.97. \)

We cannot use permutation resampling to obtain a null distribution (there is nothing to permute, we are not testing the independence of two variables), so we will use a chi-square approximation, with \( 4-1=3 \) degrees of freedom (we will discuss this below). The resulting \( P \)-value \( P(C \ge 10.97) = 0.012 \) supports the hypothesis that birthdays are not uniformly distributed across the four quarters. One explanation is that players born shortly after the yearly cutoff for school enrollment are relatively old for their grade and competing against younger classmates. They enjoy more success early, and ultimately do better in the sport.

> The degree of freedom for a goodness-of-fit test with \( k \) cells and no parameters estimated from the data is \( k-1 \).

Here is an explanation of the degrees of freedom. If no parameters are estimated from the data, the degrees of freedom would be \( k-1 \): pick any \( k-1 \) cells and numbers may be placed in these cells freely, but the number in the final cell must make the sum equal to the sample size, so there is no freedom in what number goes in that cell.

### Example 3.9

Suppose you draw 100 numbers at random from an unknown distribution. Thirty values fall in the interval \( (0, 0.25] \), 30 fall in \( (0.25, 0.75] \), 22 fall in (0.75, 1.25] and the rest fall in (1.25, ∞). Your friend claims that the distribution is exponential with parameter λ = 1. Do you believe her?

## Solution

The hypotheses we wish to test are as follows:

$H_0$: The data are from an exponential distribution, $\lambda = 1$, $H_A$: The data are not from an exponential distribution, $\lambda = 1$

Let $X \sim \text{Exp}(1)$. The probabilities for each interval are as follows:

$p_1 = P(0 \le X \le 0.25) = \int_0^{0.25} e^{-x} dx = 0.22,$
$p_2 = P(0.25 < X \le 0.75) = \int_{0.25}^{0.75} e^{-x} dx = 0.306,$
$p_3 = P(0.75 < X \le 1.25) = \int_{0.75}^{1.25} e^{-x} dx = 0.186,$
$p_4 = P(1.25 < X < \infty) = \int_{1.25}^{\infty} e^{-x} dx = 0.287.$

Then, for a sample of $n = 100$ numbers, the expected counts are

| Interval | (0, 0.25] | (0.25, 0.75] | (0.75, 1.25] | (1.25, ∞) |
|---|---|---|---|---|
| Observed count | 30 | 30 | 28 | 18 |
| Expected count $n p_i$ | 22 | 30.6 | 18.6 | 28.7 |

Thus, the chi-square test statistic is

$c = \frac{(30 - 22)^2}{22} + \frac{(30 - 30.6)^2}{30.6} + \frac{(22 - 28.6)^2}{28.6} + \frac{(18 - 28.7)^2}{28.7} = 8.43.$

Under the null hypothesis, the test statistic comes from a chi-square distribution with $4 - 1 = 3$ degrees of freedom, so the $P$-value is $P(c \ge 8.43) = 0.038$. Thus, there is evidence that your data do not come from Exp(1).

### Example 3.10

Is it possible that the following 50 numbers are a random sample from a chi-square distribution with 10 degrees of freedom?

1.85 2.68 2.84 3.76 3.86 4.96 5.42 6.50 6.65 6.81
6.95 7.42 7.48 7.99 8.50 8.54 8.65 8.71 8.80 9.47
9.82 9.91 10.09 10.30 10.62 10.63 10.70 10.79 10.94 11.92
12.14 12.22 12.96 13.29 13.43 14.14 14.29 14.36 14.65 14.68
14.87 15.00 15.91 16.15 16.18 17.21 19.06 20.81 22.82 23.55
