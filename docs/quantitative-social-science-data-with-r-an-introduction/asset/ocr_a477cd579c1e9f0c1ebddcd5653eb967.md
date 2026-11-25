With real data, you are unlikely to ever find a measure of association of –1, 0, or 1. Because the above range is a rule of thumb, we usually qualify the strength of the associations by combining terms: ‘weakly moderate’, ‘moderately weak’, ‘moderately strong’, etc. This helps us differentiate a value such as 0.31 (which would be ‘weakly moderate’) from 0.69 (which would be ‘moderately strong’).

Now that we know the range of values and what they mean, what specific measures are available? Again, there is a plethora of options, but we will focus on two specific measures. The first is called Kendall’s tau-B and is used when both variables are ordinal and the table has the same number of columns and rows (e.g. 2 x 2, 2 x 3, 3 x 3). The second is called Goodman and Kruskal’s gamma, which sounds like a type of fungal cream, and is used when both variables are ordinal, though the numbers of columns and rows do not matter (e.g. 2 x 2, 2 x 3, 3 x 2). We could just use Goodman and Kruskal’s gamma for all tables, but it is worth looking at the commonly used Kendall’s tau-B. As mentioned, all the different measures give you roughly the same values and so it is not the end of the world if you choose the ‘wrong’ one.

Let’s use these two measures to assess the strength of the relationship between two ordinal variables. However, we cannot use them to assess the relationship strength in the trust and vote example. Why? Because vote intention is a nominal variable and thus it makes no sense to talk about positive and negative relationships. Instead, let’s look at the strength of respondents’ Scottish identity and their trust in the UK government. We will use trust again and we will rename Scottish identity as scot. The variable scot runs from 1 to 7, with 1 being the weakest Scottish identity and 7 being the strongest Scottish identity. We will use trust as the outcome variable and scot as the predictor variable. What is your hypothesis regarding the relationship? A reasonable hypothesis is that respondents with a strong Scottish identity will have lower trust in the UK government than respondents with a weak Scottish identity.

```
data$scot <- data$ScotID_NoNa
table(data$scot)
```

1 2 3 4 5 6 7
89 44 51 146 217 250 700

```
Crosstable(data$trust, data$scot, prop.c=TRUE, prop.t=FALSE, prop.r=FALSE, prop.chisq = FALSE, total.c=FALSE, total.r=FALSE)
```

Cell Contents
| Count | N / Col Total |

| | data$scot |
|---|---|
| data$trust . | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| 1. NT | 31 | 17 | 15 | 50 | 76 | 86 | 316 |
| | 0.365 | 0.395 | 0.300 | 0.355 | 0.357 | 0.345 | 0.461 |