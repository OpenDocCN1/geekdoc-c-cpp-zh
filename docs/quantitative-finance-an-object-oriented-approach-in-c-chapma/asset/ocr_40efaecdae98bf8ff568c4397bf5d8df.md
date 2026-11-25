functors representing the basis functions \(\psi_\ell\) in (7.70), where in this case

\(\psi_{\ell j} := \psi_\ell(T_{K(j)}, \{X_i(T_{K(j)})\}_{i=1,...,n}), \ell = 1, ..., n\)

is a function of time and the underlying financial variables observed at times of potential early exercise \(T_{K(j)}\) only.

+   - an optional Boolean flag as in LongstaffSchwartzExerciseBoundary1D

Note that the basic structure of the regression algorithm in the constructor and the application of the early exercise strategy to Monte Carlo paths through the member function apply() remains the same, where apply() now takes as arguments

+   - a (number of time points)×(number of underlying financial variables) Array<double,2> representing a Monte Carlo path

+   - a (number of time points) Array<double,1> of numeraire values on that path

Listing 7.19 reproduces the toy example from Longstaff and Schwartz (2001) using LongstaffSchwartzExerciseBoundary.

The class RegressionExerciseBoundary implements the regression (7.70) in its full generality. Compared to LongstaffSchwartzExerciseBoundary, the only arguments of the constructor that change are

+   - the functor to calculate the (undiscounted) payoff at time of exercise t: This is now a

```
boost::function<double (const Array<double,1>& t_history, const Array<double,2>& finvars)>,
```

where finvars is a (number of financial variables)×(number of observation time points up to t) Array of values of the underlying financial variables on a given path, observed at the time points in the (number of observation time points up to t) Array t_history

+   - the std::vector of functors representing the basis functions \(\psi_\ell(\cdot, \cdot)\) in (7.70), which are now of the type

```
boost::function<double (const Array<double,1>& t_history, const Array<double,2>& finvars)>,
```

analogously to the payoff functor.

Similarly, the arguments of the member function apply() do not change. In LS_Test.cpp on the website, the toy example is also reproduced using

29 See LongstaffSchwartz.cpp on the website.

30 This is an excerpt from LS_Test.cpp, available in full on the website. The utility function addPolynomialBasisFunctions() to create the appropriate functor representing a polynomial and LSArrayRegressionFunctor() to convert a boost::function<double (double)> into the corresponding boost::function<double (double,const Array<double,1>&)> are implemented in LongstaffSchwartz.cpp.