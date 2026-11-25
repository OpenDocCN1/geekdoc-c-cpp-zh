# DIFFERENCE-IN-MEANS TEST - GENDER

Before we move on to multiple linear regression, let's perform some difference-in-means tests (in this section) and nonparametric tests (in the next section) to examine whether there is a significant difference between men and women's feelings towards Trump. The histograms suggested that gender, and possibly isis, might not do a good job of explaining differences between respondents. This is our initial formal test in this chapter to determine if there are any significant differences between respondents. First, let's do a non-directional t-test.

```
t.test(trump ~ gender, data=nes)

   Welch Two Sample t-test

data:  trump by gender
t = 6.406, df = 4120.8, p-value = 1.662e-10
alternative hypothesis: true difference in means is not equal to 0
95 percent confidence interval:
 4.788519 9.012185
sample estimates:
 mean in group 0. Male mean in group 1. Female
   40.74289      33.84253
```

Since p <= 0.05, we conclude that there is a statistically significant difference between men and women's feelings towards Trump. Further, we see that men's mean rating of Trump is 40.7, while women's mean rating is 33.8. Let's see whether men's feelings towards Trump are significantly greater than women's feelings towards Trump by adding the option alternative="greater".

```
t.test(trump ~ gender, alternative="greater", data=nes)

   Welch Two Sample t-test

data:  trump by gender
t = 6.406, df = 4120.8, p-value = 8.308e-11
alternative hypothesis: true difference in means is greater than 0
95 percent confidence interval:
 5.128168      Inf
sample estimates:
 mean in group 0. Male mean in group 1. Female
   40.74289      33.84253
```

Based on the p-value, we do find that men's ratings of Trump are significantly greater than women's ratings. Next, let's see whether these differences hold in a non parametric environment.

# WILCOXON RANK-SUM TEST

We will use the Wilcoxon rank-sum test to see whether our t-test results hold up. First, let's do the non-directional version of the test.