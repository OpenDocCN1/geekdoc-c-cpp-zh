
```cpp
template <class target_price_process,
          class controlvariate_price_process,
          class random_variable>
double MCControlVariateMapping<target_price_process,
                               controlvariate_price_process,
                               random_variable>::
    mapping(random_variable x)
{
    return target.mapping(x) - controlvariate.mapping(x)
           + controlvariate_values_sum;
}

template <class target_price_process,
          class controlvariate_price_process,
          class random_variable>
double MCControlVariateMapping<target_price_process,
                               controlvariate_price_process,
                               random_variable>::
    mappingArray(random_variable x)
{
    return target.mappingArray(x) - controlvariate.mappingArray(x)
           + controlvariate_values;
}
```

Listing 7.15: Code implementing mapping() (for a scalar payoff) and mappingArray() for the template class MCControlVariateMapping

and g(U) are of similar variance and setting a = 0, b = 1, we can replace the Monte Carlo estimator (7.2) by

\[
\hat{I}_N = \left( \frac{1}{N} \sum_{i=1}^N (f(u_i) - g(u_i)) \right) + E[g(U)]
\] (7.50)

and the variance of the difference of the two closely correlated random variables f(U) and g(U) is much lower than the variance of f(U) alone:

\[
\text{Var}[f(U) - g(U)] = \text{Var}[f(U)] + \text{Var}[g(U)] - 2\rho\sqrt{\text{Var}[g(U)]\text{Var}[f(U)]}
\] (7.51)

where \(\rho\) is the correlation between f(U) and g(U).

This approach to control variate variance reduction is implemented in the class template MCControlVariateMapping, which can replace MCMapping in the implementation of “plain” Monte Carlo as it provides the public member functions mapping() and mappingArray() used to “map” a random variate draw to a discounted payoff. As noted previously, the “plain” mapping (and thus f(·)) encapsulates the model, the discounting and the payoff. A second “plain” mapping represents g(·) and encapsulates the control variate model, discounting and payoff. MCControlVariateMapping brings the two plain mappings together, encapsulating f(·), g(·) and the control variate calculation

(7.50). Thus the control variate \( g() \) may differ from the target \( f() \) in terms of its "model" (i.e. how the input random variables are mapped to realisations of the underlying financial variables), its discounting or its payoff; the only requirement being that \( E[g(U)] \) is known exactly and \( f(U) \) and \( g(U) \) are closely correlated.

Therefore the constructor of MCControlVariateMapping is

```
MCControlVariateMapping(
    MCMapping<target_price_process,
    random_variable>& xtarget,
    MCMapping<controlvariate_price_process,random_variable>&
    xcontrolvariate,
    const Array<double,1>& xcontrolvariate_values)
```

where target_price_process and controlvariate_price_process may differ, but must be driven by the same random_variable. The constructor argument xcontrolvariate_values contains the exact value of E[g(U)], which may in general be a vector.

The code implementing mapping() (for a scalar payoff) and mappingArray() (for a vector-valued payoff) is given in Listing 7.15, and the full implementation of MCControlVariateMapping can be found in the file MCEngine.hpp on the website.

The textbook example for using control variates in Monte Carlo simulation in finance is the case of the arithmetic average (or Asian) option. This option does not have a closed-form pricing formula in the Black/Scholes model, as the arithmetic average of lognormal random variables is not lognormal. However, the geometric average is lognormal and closely correlated to the arithmetic average, so an option on the geometric average can be priced in closed form and provides an effective control variate for the arithmetic average option.

The code using MCControlVariateMapping to price a call on the arithmetic average of the underlying stock price, i.e. with payoff

\[
\max \left( 0, \frac{1}{n} \sum_{j=1}^n S(t_j) - K \right)
\]

for an underlying stock price \( S(\cdot) \) observed at a discrete set of dates \( t_j \), is given in the file CVTest.cpp on the website. The closed-form solution for the geometric average is calculated using the "Quintessential Option Pricing Formula" from Section 4.3. The template-based approach makes it easy to implement the Monte Carlo simulation in its "plain" version (Case 1), with antithetic sampling (Case 2), with control variates (Case 3), and with both antithetic sampling and control variates (Case 4). Table 7.3 compares all four cases. For a given number of simulations, antithetic sampling and control variate variance reduction each increase the computational effort by about a factor of two, so in order to make the results comparable, in each row of the table Cases 2 and 3 involve half as many simulations as Case 1, and Case 4 involves one quarter as many simulations. Use of the control variate

| Paths | MC value | CI width | MC value | CI width |
|---|---|---|---|---|
| 200 | 20.4445 | 9.8290 | 14.4162 | 5.0281 |
| 800 | 15.9943 | 3.6264 | 16.1170 | 2.7406 |
| 3200 | 16.4933 | 1.8148 | 16.0282 | 1.4640 |
| 12800 | 16.2209 | 0.8862 | 16.1802 | 0.7528 |
| 51200 | 16.1333 | 0.4409 | 16.0277 | 0.3741 |
| 204800 | 15.9870 | 0.2189 | 16.0116 | 0.1866 |
| 819200 | 16.0712 | 0.1103 | 16.0925 | 0.0939 |
| 3276800 | 16.0996 | 0.0553 | 16.0591 | 0.0467 |

| Paths | MC value | CI width | MC value | CI width |
|---|---|---|---|---|
| 200 | 16.6326 | 1.7580 | 15.9488 | 0.9979 |
| 800 | 16.2901 | 1.0580 | 16.0943 | 0.8569 |
| 3200 | 15.9721 | 0.4697 | 16.1298 | 0.4842 |
| 12800 | 16.0441 | 0.2420 | 16.1502 | 0.2278 |
| 51200 | 16.1128 | 0.1248 | 16.1698 | 0.1161 |
| 204800 | 16.0941 | 0.0605 | 16.1092 | 0.0558 |
| 819200 | 16.1015 | 0.0304 | 16.0819 | 0.0270 |
| 3276800 | 16.1004 | 0.0152 | 16.0899 | 0.0136 |

| Paths | Case 1/2 | Case 1/3 | Case 1/4 | Case 3/4 |
|---|---|---|---|---|
| 200 | 1.9548 | 5.5911 | 9.8500 | 1.7617 |
| 800 | 1.3232 | 3.4277 | 4.2320 | 1.2346 |
| 3200 | 1.2396 | 3.8637 | 3.7478 | 0.9700 |
| 12800 | 1.1773 | 3.6625 | 3.8903 | 1.0622 |
| 51200 | 1.1788 | 3.5320 | 3.7992 | 1.0757 |
| 204800 | 1.1730 | 3.6164 | 3.9217 | 1.0844 |
| 819200 | 1.1744 | 3.6240 | 4.0896 | 1.1285 |
| 3276800 | 1.1825 | 3.6289 | 4.0691 | 1.1213 |

Table 7.3 Pricing a call option with strike 102 maturing in 2.25 years on the arithmetic average of a stock price observed at 11 equally spaced time points. The model is Black/Scholes with initial stock price 100, 63.64% volatility and an interest rate of 5%. Pricing is done by "plain" Monte Carlo (Case 1), with antithetic sampling (Case 2), with control variates (Case 3), and with both antithetic sampling and control variates (Case 4). "CI width" refers to the width of a 95% confidence interval around the Monte Carlo estimate.

improves accuracy by a factor of about 3.6 without antithetic sampling and 4 with antithetic sampling, which for a given accuracy translates to a reduction in computing time by a factor of about 13 and 16, respectively.

## 7.6.3 Optimal control variate weights

One notes that (7.50) can be generalised to

\[
\hat{I}_N = \left( \frac{1}{N} \sum_{i=1}^N (f(u_i) - \beta g(u_i)) \right) + \beta E[g(U)]
\] (7.52)

An optimal choice of \(\beta\) minimises \(\text{Var}[f(U) - \beta g(U)]\), in other words, \(\beta\) is the slope of a linear regression of f(u) on g(u), and thus given by

\[
\beta = \frac{\text{Cov}[f(U), g(U)]}{\text{Var}[g(U)]}
\] (7.53)

Using \(\beta\) chosen optimally in this way to evaluate (7.52), the variance of the original Monte Carlo estimator (7.2) is reduced by a factor of

\[
1 - (\text{Corr}[f(U), g(U)])^2
\] (7.54)

where \(\text{Corr}[f(U), g(U)]\) is the correlation between f(U) and g(U). In other words, in order to achieve the same accuracy as (7.52) using the "plain" estimator (7.2), \(1/(1 - (\text{Corr}[f(U), g(U)])^2)\) as many simulations are required.

Typically, the covariance between f(U) and g(U), \(\text{Cov}[f(U), g(U)]\), will not be known analytically, so we have to calculate \(\beta\) using sample estimates for variance and covariance, setting

\[
\bar{f} = \frac{1}{N} \sum_{i=1}^N f(u_i)
\]

\[
\bar{g} = \frac{1}{N} \sum_{i=1}^N g(u_i)
\]

\[
\hat{\beta}_N = \frac{\sum_{i=1}^N (f(u_i) - \bar{f})(g(u_i) - \bar{g})}{\sum_{i=1}^N (g(u_i) - \bar{g})^2}
\] (7.55)

Using \(\hat{\beta}_N\) in (7.52) introduces some bias if \(\hat{I}_N\) and \(\hat{\beta}_N\) are calculated on the same set of simulations. This bias is avoided if \(\hat{\beta}_N\) is calculated on an independent (possibly smaller) set of simulations, separately from \(\hat{I}_N\).

(7.52) can be generalised further to allow for multiple control variates, i.e.

\[
\hat{I}_N = \left( \frac{1}{N} \sum_{i=1}^N \left( f(u_i) - \sum_{j=1}^J \beta_j g_j(u_i) \right) \right) + \sum_{j=1}^J \beta_j E[g_j(U)]
\] (7.56)
