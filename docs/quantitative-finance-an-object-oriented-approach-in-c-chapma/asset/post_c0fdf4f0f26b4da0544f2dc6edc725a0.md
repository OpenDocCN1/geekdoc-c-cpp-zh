
## RegressionExerciseBoundary<sup>31</sup>

One should note that RegressionExerciseBoundary assumes that the history observations of the underlying financial variables relevant for the evaluation of payoffs and the basis functions approximating the continuation value is limited to time points of potential early exercise. This assumption may be too restrictive when dealing with Bermudan options (with infrequent early exercise opportunities) on path-dependent payoffs.

Moving beyond the toy example, one can proceed to implement the actual Monte Carlo simulation of American options. All that changes is that the “paths” of the toy example are replaced by a (typically much larger) set of randomly generated paths of the underlying price process and the numeraire. To assist with this, we implement the template class MCTrainingPaths<sup>32</sup>, which creates a paths × timepoints × (number of state variables) Array of state variable realisations and the corresponding paths × timepoints Array of numeraire values, as required by the constructors of LongstaffSchwartzExerciseBoundary and RegressionExerciseBoundary.

Listing 7.20 illustrates the construction of a LongstaffSchwartzExerciseBoundary for an American put option. The template parameters of MCTrainingPaths are a class representing the underlying stochastic process (in this case GeometricBrownianMotion) and a class for generating the random numbers to drive the stochastic process (in this case the pseudo-random

```cpp
RandomArray<ranlib::NormalUnit<double>, double>
```

— an alternative would be the quasi-random SobolArrayNormal). The class representing the stochastic process must implement

- a member function `dimension()`, which returns the number of state variables (i.e. the dimension) of the process,
- a member function `set_timeline(const Array<double,1>& timeline)`, which sets the time points for which state variable (and numeraire) realisations will be generated,
- an

  ```cpp
  operator()(Array<double,2>& underlying_values,
             const random_variable& x,
             const TermStructure& ts)
  ```

  and an

  ```cpp
  operator()(Array<double,2>& underlying_values,
             const random_variable& x,
             const TermStructure& ts,
             int numeraires_index)
  ```

  which generate the realisations of the stochastic process at the dates in the required timeline using a draw x of the random variable (the type of which must be consistent with the chosen class for generating the random numbers — typically, x will be an Array<double,2>).

The first version of the operator() generates the realisations under the martingale measure associated with taking the savings account as the numeraire (corresponding to deterministic discounting in the present example), while the second version uses the martingale measure associated with a chosen numeraire — in the case of GeometricBrownianMotion, the variable numeraire_index allows us to choose one of the assets as the numeraire.

The constructor of MCTrainingPaths then takes as arguments

- an instance of the class representing the underlying stochastic process
- the set of time points for which realisations of the stochastic process are to be generated
- the number of paths to be generated
- an instance of the random variable generator
- the initial TermStructure
- the numeraire_index

The thus constructed instance of MCTrainingPaths is then used to instantiate a LongstaffSchwartzExerciseBoundary via

```cpp
LongstaffSchwartzExerciseBoundary
boundary(T, training_paths.state_variables(),
         training_paths.numeraires(), payoff, basisfunctions);
```

**Listing 7.20:** Construction of a LongstaffSchwartzExerciseBoundary for an American put option

```cpp
BlackScholesAsset stock(vol, S);
std::vector<const BlackScholesAsset*> underlying;
underlying.push_back(&stock);
FlatTermStructure ts(r, 0.0, mat + 10.0);
exotics::StandardOption Mput(stock, T(0), mat, K, ts, -1);
GeometricBrownianMotion gbm(underlying);
gbm.set_timeline(T);
ranlib::NormalUnit<double> normalRNG;
RandomArray<ranlib::NormalUnit<double>, double>
random_container(normalRNG, gbm.factors(), gbm.number_of_steps());
MCTrainingPaths<GeometricBrownianMotion,
    RandomArray<ranlib::NormalUnit<double>, double> >
training_paths(gbm, T, random_container, ts, numeraires, index);
Payoff put(K, -1);
boost::function<double (double)> f;
f = boost::bind(std::mem_fun(&Payoff::operator()), &put, _1);
boost::function<double (double, const Array<double,1>&)> payoff =
    boost::bind(LSArrayAdapter<_1, _2, f, 0>);
std::vector<boost::function<double (double, const Array<double,1>&)> >
basisfunctions;
Array<int, 1> p(1);
for (i = 0; i < degree; i++) {
    p(0) = i;
    add_polynomial_basis_function(basisfunctions, p);
}
boost::function<double (double, double)> put_option;
put_option =
    boost::bind(&exotics::StandardOption::price, &Mput, _1, _2);
boost::function<double (double, const Array<double,1>&)>
put_option_basis_function =
    boost::bind(LSArrayAdapter<_1, _1, 2, put_option, 0>);
if (include_put)
    basisfunctions.push_back(put_option_basis_function);
LongstaffSchwartzExerciseBoundary
boundary(T, training_paths.state_variables(),
         training_paths.numeraires(), payoff, basisfunctions);
```

**Listing 7.21:** Pricing an American put option using LongstaffSchwartzExerciseBoundary and the generic Monte Carlo algorithm implementation

```cpp
LSExerciseStrategy<LongstaffSchwartzExerciseBoundary>
exercise_strategy(boundary);
MCMapping<GeometricBrownianMotion, Array<double,2> >
mc_mapping(exercise_strategy, gbm, ts, numeraires_index);
boost::function<double (Array<double,2>)> func =
    boost::bind(&MCMapping<GeometricBrownianMotion, Array<double,2> >::mapping,
                &mc_mapping, _1);
MCGeneric<Array<double,2>, double,
    RandomArray<ranlib::NormalUnit<double>, double> >
mc(func, random_container);
MCGatherer<double> mcgatherer;
size_t n = minpaths;
boost::math::normal normal;
double d = boost::math::quantile(normal, 0.95);
cout << "Paths,MC value,95% CI lower bound,95% CI upper bound"
     << endl;
while (mcgatherer.number_of_simulations() < maxpaths) {
    mc.simulate(mcgatherer, n);
    cout << mcgatherer.number_of_simulations() << ','
         << mcgatherer.mean() << ','
         << mcgatherer.mean() - d * mcgatherer.stdev() << ','
         << mcgatherer.mean() + d * mcgatherer.stdev() << endl;
    n = mcgatherer.number_of_simulations();
}
```

**Table 7.5** Monte Carlo estimates for the price of an American put using LongstaffSchwartzExerciseBoundary, polynomial basis functions up to degree 3, with and without the European put with the same maturity included as one of the basis functions. Further inputs: initial stock price 100, strike 100, continuously compounded interest rate 5%, time to maturity 1.5 years, volatility 30%, no dividends. Time line refinement: 10. Number of “training paths” to estimate exercise boundary: 100,000.

| Paths | Polynomial only: MC price | Polynomial only: 95% conf. bounds | Incl. European put: MC price | Incl. European put: 95% conf. bounds |
|---:|---:|---:|---:|---:|
| 10240 | 12.357 | 12.1589–12.5551 | 12.4288 | 12.2224–12.6352 |
| 20480 | 12.3821 | 12.2416–12.5225 | 12.4645 | 12.3181–12.6109 |
| 40960 | 12.472 | 12.3725–12.5715 | 12.538 | 12.4343–12.6417 |
| 81920 | 12.4689 | 12.3986–12.5392 | 12.5196 | 12.4464–12.5929 |
| 163840 | 12.4582 | 12.4086–12.5079 | 12.5054 | 12.4537–12.5571 |
| 327680 | 12.4808 | 12.4457–12.516 | 12.5312 | 12.4945–12.5678 |
| 655360 | 12.5039 | 12.4791–12.5288 | 12.5525 | 12.5266–12.5784 |
| 1310720 | 12.4976 | 12.4801–12.5152 | 12.5442 | 12.5259–12.5625 |

In order to apply the generic Monte Carlo algorithm implementation, we need to create a class derived from MCPayoff, which calculates the payoff on each path using the member function apply() of the exercise boundary. This is implemented as the

```cpp
template<class exerciseBoundary>
class LSExerciseStrategy : public MCPayoff
```

Instantiating

```cpp
LSExerciseStrategy<LongstaffSchwartzExerciseBoundary>
exercise_strategy(boundary);
```

supplies the MCPayoff that allows us to instantiate first an MCMapping and then an MCGeneric object to execute the Monte Carlo simulation as before — see Listing 7.21.<sup>33</sup> Note that if the flag include_put evaluates to true in Listing 7.20, the price (at each time of potential early exercise) of the European put expiring at the same time as the American put is included as one of the basis functions. One would expect that this would improve the regression fit of the exercise boundary, since if one ignores the value of subsequent intermediate exercise, the price of the European put can serve as a proxy for

<sup>33</sup> The full working code containing Listings 7.20 and 7.21 is given in LSMC.cpp on the website. For further illustration, LSMCpath.cpp on the website replaces LongstaffSchwartzExerciseBoundary with the more general RegressionExerciseBoundary.
