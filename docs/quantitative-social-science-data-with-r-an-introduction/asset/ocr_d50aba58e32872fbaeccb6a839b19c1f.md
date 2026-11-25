| | 41 | 19 | 27 | 61 | 98 | 130 | 299 |
|---|---|---|---|---|---|---|---|
| 2. ST | 0.482 | 0.442 | 0.540 | 0.433 | 0.460 | 0.522 | 0.436 |
| 3. UT | 0.129 | 0.116 | 0.160 | 0.163 | 0.160 | 0.116 | 0.083 |
| 4. AT | 0.024 | 0.047 | 0.000 | 0.050 | 0.023 | 0.016 | 0.020 |

What do you see? Is it the case that respondents with a stronger Scottish identity have lower levels of trust than those with a weaker Scottish identity? Based on the frequencies and column percentages, it is difficult to see much of a relationship between Scottish identity and trust. Respondents with the strongest Scottish identity sure do not trust the UK government, but it seems that is generally true for all respondents. Without looking at a measure of association that is where we would be left – just giving a basic gist of what is happening. Let’s look at gamma to get an actual measure of association; we look at gamma because our table has an unequal number of column and rows.

We will use the conveniently named function GoodmanKruskalGamma () from the DescTools package. In the GoodmanKruskalGamma () argument the x variable (or predictor variable) is listed first and then the y variable (or outcome variable).

```
library(DescTools)
Warning: package 'DescTools' was built under R version 3.4.4
Attaching package: 'DescTools'
The following object is masked from 'package:car':
Recode
GoodmanKruskalGamma(data$scot, data$trust)
[1] -0.151258
```

We get a measure of association of -0.151 for gamma. We interpret this value as Scottish identity having a negative and weak association with trust in the UK government. This means that as the strength of respondents' Scottish identity increases, they have lower trust in the UK government. Let’s play dumb, perhaps more than usual, and do a Kendall's tau-B test on this relationship. Why is this wrong? Again, because Kendall's tau-B should only be used when a crosstab has the same number of columns and rows. We will use the function KendallTauB () for this test.

```
KendallTauB(data$scot, data$trust)
[1] -0.1012349
```

Notice that R did not explode when we ran this test. Statistical programs will often let us do things that we probably should not do; they assume we know what we are doing. We see a value of -0.101, which is similar to the gamma value. As mentioned, all of these measures of association usually give us roughly the same answers, even though they were designed for different circumstances.