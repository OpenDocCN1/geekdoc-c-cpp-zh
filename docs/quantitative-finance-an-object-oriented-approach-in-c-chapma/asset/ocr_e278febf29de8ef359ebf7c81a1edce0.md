```
/* Template for generic Monte Carlo simulation.

The template parameter class random_number_generator_type
must implement a member function random(), which returns a
realisation of the random variable of the type given by
the template parameter class argtype.
*/
template <class argtype,class rettype,
         class random_number_generator_type>
class MCGeneric {
private:
  NormalDistribution
    N;
  /// Functor mapping random variable to Monte Carlo payoff.
  boost::function<rettype (argtype)>
    f;
  random_number_generator_type
    random_number_generator;
public:
  inline MCGeneric(boost::function<rettype (argtype)> func,
                   random_number_generator_type& rng)
    : f(func),random_number_generator(rng) {}
  void simulate(MCGatherer<rettype>& mcgatherer,
                unsigned long number_of_simulations);
  double simulate(MCGatherer<rettype>& mcgatherer,
                  unsigned long initial_number_of_simulations,
                  double required_accuracy,
                  double confidence_level = 0.95);
};
```

Listing 7.2: Template class declaration for generic Monte Carlo simulation

volatility functions \(\sigma_{X_i}(\cdot)\) are piecewise constant. In this case one can simulate the driving Brownian motion component-wise, i.e. for each asset \(X_i\) we have

\(X_i(t) = \frac{X_i(s)}{B(s,t)} \cdot \exp \left\{ (t-s)dX_i - \frac{1}{2}\sigma_{X_i}^2(s)(t-s) + \sum_{j=1}^d \xi^{(j)}\sigma_{X_i}^{(j)}(s)\sqrt{t-s} \right\} \tag{7.12}\)

as long as \(\sigma_{X_i}(u) \equiv \sigma_{X_i}(s)\) for \(u \in [s,t]\). \(\xi^{(j)}\) denotes the \(j\)-th component of a \(d\)-dimensional vector \(\xi\) of independent standard normal random variates.

Algorithm 7.1 gives the general procedure for obtaining a Monte Carlo estimate. We implement this in the class templates MCGatherer (Listing 7.1) and MCGeneric (Listings 7.2 and 7.3).

The MCGatherer object serves to collect the Monte Carlo simulation results, i.e. steps 4 and 5 of the algorithm are implemented by the overloaded operator+=() and the member functions mean() and stddev() report back