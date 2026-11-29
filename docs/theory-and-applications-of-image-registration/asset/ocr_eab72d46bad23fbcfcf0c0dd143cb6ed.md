where $e_{i}$ is the error associated with $F_{i}$. This is the estimated positional error in a component of the $ith$ feature point in the test image. Not knowing which homologous points are correct and which ones are not, an estimator finds the surface/model parameters in such a way to minimize a desired error measure between the given data and the estimated surface/model.

If all homologous points are correct but some are inaccurate, and the errors have a zero mean and normal distribution, the ordinary least squares (OLS) is known to be the best estimator [65]. When errors have a long-tailed distribution, often caused by outliers, OLS performs poorly. In such a situation, a robust estimator that reduces or eliminates the influence of outliers on estimated parameters is required. In the following sections, after reviewing the OLS estimator, popular robust estimators are described.

# 5.7.1 Ordinary Least-Squares Estimator

Letting $x_{ji}$ represent the $jth$ element of $\mathbf{x}$ when evaluated at the $ith$ point, Eq. (5.102) can be written as

$F_{i}=\sum_{j=1}^{m} x_{ji} a_{i}+e_{i},\quad i=1, \ldots, n.$

![](bbox=[0.85, 0.48, 0.91, 0.53])

Assuming the error at a point is independent of errors at other points and the errors have a normal distribution, the OLS estimator finds the parameters of the model by minimizing the SSID between the points and the model:

$R=\sum_{i=1}^{n} r_{i}^{2}$,

![](bbox=[0.85, 0.64, 0.91, 0.68])

where

$r_{i}=F_{i}-\sum_{j=1}^{m} x_{ji} a_{j}.$

![](bbox=[0.85, 0.75, 0.91, 0.79])

Residual $r_{i}$ can be considered an estimate of the actual error $e_{i}$ at the $ith$ point. If the components of a transformation depend on each other, the squared residual at the $ith$ point will be

$r_{i}^{2}=\left(X_{i}-\sum_{j=1}^{m_{x}} x_{ji} a_{j}\right)^{2}+\left(Y_{i}-\sum_{j=1}^{m_{y}} x_{ji} b_{j}\right)^{2}$,

![](bbox=[0.85, 0.88, 0.91, 0.93])

where $\left\{a_{j} ; j=1, \ldots, m_{x}\right\}$ are the parameters describing the $x$-component transformation, and $\left\{b_{j} ; j=1, \ldots, m_{y}\right\}$ are the parameters describing the $y$-component transformation. When the two components of a transformation model are interdependent, some parameters appear in both components. For