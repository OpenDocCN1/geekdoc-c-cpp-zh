# TABLE 3.7 Counts of Candy Preferences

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