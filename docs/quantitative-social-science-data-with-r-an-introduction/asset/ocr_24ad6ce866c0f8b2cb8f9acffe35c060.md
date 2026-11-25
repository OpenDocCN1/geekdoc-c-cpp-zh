```
t.test(pct_depress~urban, alternative="less", data=simd)
```

```
Welch Two Sample t-test

data:  pct_depress by urban

t = -16.192, df = 5141.6, p-value < 2.2e-16
alternative hypothesis: true difference in means is less than 0
95 percent confidence interval:
  -Inf -1.70692
sample estimates:
mean in group 0 mean in group 1
   16.22207    18.12203
```

Notice that the alternative hypothesis has changed to: true difference in means is less than 0. We see from the p-value that the mean psychiatric prescription percentage is statistically significantly larger for urban datazones than for rural datazones. Since the test is more specifically aimed at whether the mean for rural is smaller than the mean for urban, we could instead phrase the result as the mean psychiatric prescription percentage is statistically significantly smaller for rural datazones than for urban datazones.

For completeness, let's test whether the mean for rural is statistically significant larger than the mean for urban – which we already know it is not. To do so, we now include alternative="greater" in the t.test argument.

```
t.test(pct_depress~urban, alternative="greater", data=simd)
```

```
Welch Two Sample t-test

data:  pct_depress by urban

t = -16.192, df = 5141.6, p-value = 1
alternative hypothesis: true difference in means is greater than 0
95 percent confidence interval:
 -2.093001        Inf
sample estimates:
mean in group 0 mean in group 1
   16.22207    18.12203
```

As we expected, this test is not statistically significant, as indicated by p-value=1.

One final option to consider is that the t.test() function, by default, assumes that the population variances of the two groups are the same – a rather strong assumption. Instead, we can tell the t.test() function to carry out the test assuming the population variances are not equal by including the option var.equal=FALSE in the argument. Let's just do one example of this by performing the non-directional t-test.

```
t.test(pct_depress~urban, var.equal=FALSE, data=simd)
```

```
Welch Two Sample t-test
```