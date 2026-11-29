# Choosing statistics

In the **Tables** page, you can choose sets of statistics. For this example, select **Basic confidence intervals**, **Basic measures**, **Tests for location**, **Moments**, and **Quantiles**. When you are satisfied with your selections, click **Run**.

![](bbox=[0.36, 0.13, 0.85, 0.42])

# Results

The resulting report starts with basic information about the distribution of the variable: the number of observations (*N*), mean, and standard deviation. *Skewness* indicates how symmetrical the distribution is (whether it is more spread out on one side than the other), while *kurtosis* indicates how flat or peaked the distribution is. Other sections of the report contain the mean, the median, and the mode (in this case, there is no mode because no two volcanoes had the same value of *Height*); *confidence limits* assuming normality; *tests of the hypothesis* that the mean is zero; and *quantiles*.

Distribution analysis of: Height | The UNIVARIATE Procedure | Variable: Height
Moments
N 32 | Sum Weights 32
Mean 3113.5625 | Sum Observations 99634
Std Deviation 1806.35239 | Variance 3262908.96
Skewness 0.1093663 | Kurtosis -0.96188657
Uncorrected SS 41133626 | Corrected SS 101160178
Coeff Variation .58 0156137 | Std Error Mean 319.321006

Basic Statistical Measures
Location | Variability
Mean 3113.563 | Std Deviation 1806
Median 2957.500 | Variance 3262909
Mode | Range 6207
| Interquartile Range 3026

Basic Confidence Limits Assuming Normality
Parameter | Estimate | 95% Confidence Limits
Mean | 3114 | 2462 | 3765
Std Deviation | 1806 | 1448 | 2402
Variance | 3262909 | 2097164 | 5767244

Tests for Location: Mu=0
Test | Statistic | p Value
Student's t | t | 7.9750572 | Pr > |t| < .0001
Sign | M | 16 | Pr == |M| < .0001
Signed Rank | S | 264 | Pr == |S| < .0001

Quantiles (Definition 5)
Quantile | Estimate
100% Max | 6458.0
99% | 6458.0
95% | 5976.0
90% | 5633.0
75% Q3 | 4502.5
50% Median | 2957.5
25% Q1 | 1475.0
10% | 813.0
5% | 354.0
1% | 251.0
0% Min | 251.0