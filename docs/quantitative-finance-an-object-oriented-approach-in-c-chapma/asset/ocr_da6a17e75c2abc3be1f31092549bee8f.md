# 2.2.3 Probability distributions

A number of probability distributions play an important role in quantitative finance applications, most notably the normal (Gaussian) distribution, the binomial distribution and the noncentral chi-squared distribution. These and other univariate distributions are implemented in the Boost.Math library. Operations on distributions are implemented as global, rather than member, functions. The first argument of these functions is an object representing the distribution, followed by any additional arguments needed to evaluate the operation.

For example, to evaluate the cumulative distribution function (CDF) of the standard normal distribution, first create an instance of the class representing the normal distribution.

```
boost::math::normal norm;
```

which by default constructs a normal distribution with mean zero and unit standard deviation. For a double x,

```
boost::math::cdf(norm,x)
```

will return the value of the standard normal CDF at x. Similarly, for a double p in [0,1],

```
boost::math::quantile(norm,p)
```

will return the inverse of the CDF at p.

```
boost::math::pdf(norm,x)
```

returns the value of the probability density function (PDF) at x. Furthermore, the library implements accessors for various distributional properties, such as mean, standard_deviation, skewness and kurtosis, which are applied to the object representing a distribution, e.g.

```
boost::math::mean(norm)
```

For a full list of available functions, see the Boost.Math documentation.

# 2.3 Numerical arrays

A class hierarchy of matrices served as an illustrative example with which to introduce the object-orientated features of C++ in the previous chapter. Among other things, this example made extensive use of polymorphism. While this approach does result in a reasonably user-friendly library of matrix classes, the computer code it generates is relatively inefficient, which is a disadvantage in numerically intensive applications. The main sources of this inefficiency are the computational overhead involved in virtual function calls and frequent calls of the new and delete operators when matrix objects are created and destroyed.