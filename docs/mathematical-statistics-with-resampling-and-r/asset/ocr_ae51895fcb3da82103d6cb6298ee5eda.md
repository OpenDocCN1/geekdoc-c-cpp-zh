**Example 3.8** Barnsley et al. (1992) investigated the relationship between month of birth and achievement in sport. Birth dates were collected for players in teams competing in the 1990 World Cup soccer games.

| | Aug-Oct | Nov-Jan | Feb-April | May-July |
|---|---|---|---|---|
| Observed | 150 | 138 | 140 | 100 |

We wish to test whether these data are consistent with the hypothesis that birthdays of soccer players are uniformly distributed across the four quarters of the year. Let \( p_i \) denote the probability of a birth occurring in the \( i \)th quarter; the hypotheses are as follows:

\( H_0: p_1 = 1/4, \quad p_2 = 1/4, \quad p_3 = 1/4, \quad p_4 = 1/4, \quad H_A: p_i \neq 1/4 \text{ for at least one } i. \)

There were a total of \( n = 528 \) Players considered for this study, so the expected count for each quarter is \( 528/4 = 132 \). Thus, the test statistic is

\( c = \frac{(150-132)^2}{132} + \frac{(138-132)^2}{132} + \frac{(140-132)^2}{132} + \frac{(100-132)^2}{132} = 10.97. \)

We cannot use permutation resampling to obtain a null distribution (there is nothing to permute, we are not testing the independence of two variables), so we will use a chi-square approximation, with \( 4-1=3 \) degrees of freedom (we will discuss this below). The resulting \( P \)-value \( P(C \ge 10.97) = 0.012 \) supports the hypothesis that birthdays are not uniformly distributed across the four quarters. One explanation is that players born shortly after the yearly cutoff for school enrollment are relatively old for their grade and competing against younger classmates. They enjoy more success early, and ultimately do better in the sport.

> The degree of freedom for a goodness-of-fit test with \( k \) cells and no parameters estimated from the data is \( k-1 \).

Here is an explanation of the degrees of freedom. If no parameters are estimated from the data, the degrees of freedom would be \( k-1 \): pick any \( k-1 \) cells and numbers may be placed in these cells freely, but the number in the final cell must make the sum equal to the sample size, so there is no freedom in what number goes in that cell.

**Example 3.9** Suppose you draw 100 numbers at random from an unknown distribution. Thirty values fall in the interval \( (0, 0.25] \), 30 fall in \( (0.25, 0.75] \), 22 fall in