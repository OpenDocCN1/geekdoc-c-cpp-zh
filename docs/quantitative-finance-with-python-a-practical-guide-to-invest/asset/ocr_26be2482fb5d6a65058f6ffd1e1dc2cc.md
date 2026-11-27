# 9.2 OPTION PRICING VIA QUADRATURE

# 9.2.1 Overview

In the absence of a closed form solution to European options pricing problems, a natural next method is to rely on quadrature to approximate the pricing integral. Said differently, in order to calculate the pricing integral, we approximate the integral numerically as the sum over a set of discretized points. For this method to work, knowledge of the risk-neutral probability density function for the stochastic process will be required. This is a somewhat limiting factor for the model, as for many more complex models this risk-neutral PDF will not be known. Assuming that this is known, however, then this is a valid and reasonably efficient method.

In the next section, we discuss some of the most common quadrature rules. These rules define how we will approximate our integral over a set of discretized nodes. For example, we might assume that the function is rectangular of that area, and is a function of the mid, left or right points. As we decrease the width of these intervals, we would naturally then expect that the approximation to get increasingly accurate, eventually converging to a solution. In the following section, we describe how to apply these quadrature rules in the setting of an options pricing problem.

# 9.2.2 Quadrature Approximations

In order to approximate an integral numerically, we can use one of many quadrature rules [4]. These rules define how we approximate the area of each sub-interval. Mathematically, we apply quadrature techniques when we need to approximate integrals of the form:

```
I(f) = \int_a^b f(x)dx
```

where $f(x)$ is the function that we are trying to integrate and the upper and lower bounds of the integrals are $a$ and $b$, respectively. Clearly, we are assuming the anti-derivative of $f(x)$ is not known and cannot be computed analytically and therefore we must instead resort to a numerical approximation. Otherwise, we would perform this calculation analytically rather than resorting to numerical techniques.

To approximate the integral numerically, we can break the interval into $N$ equally spaced sub-intervals$^1$ and then approximate the integral over each sub-interval:

```
I(f) = \sum_{i=1}^M \int_{x_{k-1}}^{x_k} f(x)dx
```

where $x_k = a + k \frac{b-a}{M}$ is a uniform grid of nodes and $\int_{x_{k-1}}^{x_k}$ is the integral over each sub-interval. To make the problem more tractable, we would then specify simplifying assumptions about the integral over each sub-interval. The idea is to then shrink

$^1$Although equal spacing is not required by any means.