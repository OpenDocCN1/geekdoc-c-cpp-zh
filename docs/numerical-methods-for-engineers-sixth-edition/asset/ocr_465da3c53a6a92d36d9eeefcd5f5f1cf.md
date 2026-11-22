(1) the location of the center of the distribution of the data and (2) the degree of spread of the data set.

The most common location statistic is the arithmetic mean. The arithmetic mean (\(\bar{y}\)) of a sample is defined as the sum of the individual data points (\(y_i\)) divided by the number of points (\(n\)), or

![](bbox=[0.34, 0.17, 0.45, 0.21])

where the summation (and all the succeeding summations in this introduction) is from \(i = 1\) through \(n\).

The most common measure of spread for a sample is the standard deviation (\(s_y\)) about the mean,

![](bbox=[0.34, 0.32, 0.46, 0.36])

where \(S_y\) is the total sum of the squares of the residuals between the data points and the mean, or

\(S_y = \Sigma(y_i - \bar{y})^2\)

Thus, if the individual measurements are spread out widely around the mean, \(S_y\) (and, consequently, \(s_y\)) will be large. If they are grouped tightly, the standard deviation will be small. The spread can also be represented by the square of the standard deviation, which is called the variance:

![](bbox=[0.34, 0.56, 0.48, 0.6])

Note that the denominator in both Eqs. (PTS.2) and (PTS.4) is \(n - 1\). The quantity \(n - 1\) is referred to as the degrees of freedom. Hence \(S_y\) and \(s_y\) are said to be based on \(n - 1\) degrees of freedom. This nomenclature derives from the fact that the sum of the quantities upon which \(S_y\) is based (that is, \(\bar{y} - y_1, \bar{y} - y_2, \dots, \bar{y} - y_n\)) is zero. Consequently, if \(y_i\) known and \(n - 1\) of the values are specified, the remaining value is fixed. Thus, only \(n - 1\) of the values are said to be freely determined. Another justification for dividing by \(n - 1\) is the fact that there is no such thing as the spread of a single data point. For the case where \(n = 1\), Eqs. (PTS.2) and (PTS.4) yield a meaningless result of infinity.

It should be noted that an alternative, more convenient formula is available to compute the standard deviation,

![](bbox=[0.34, 0.83, 0.52, 0.87])

This version does not require precomputation of \(\bar{y}\) and yields an identical result as Eq. (PTS.4).