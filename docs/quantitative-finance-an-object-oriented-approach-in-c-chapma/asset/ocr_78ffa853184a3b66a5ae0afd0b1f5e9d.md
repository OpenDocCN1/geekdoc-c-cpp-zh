```
template <class price_process,class random_variable>
double MCMapping<price_process,random_variable>::
mapping(random_variable x)
{
    int i;
    /* Using the random draw x, generate the values of the price
       process at the dates in the required timeline,
       under the martingale measure associated with the chosen
       numeraire. */
    if (numeraire_index > 0)
        process(underlying_values,numeraire_values,
                x,ts,numeraire_index);
    else
        process(underlying_values,x,ts);
    // Map underlying values to the payoff.
    for (i=0;i<mapped_underlying_values.extent(firstDim);i++)
        mapped_underlying_values(i) =
            underlying_values(payoff.index(i,0),payoff.index(i,1));
    // Calculate the discounted payoff.
    return payoff(mapped_underlying_values,numeraire_values);
}
```

Listing 7.9: The member function mapping() of MCMapping.

while operator()() of MCPayoffList returns the sum of the individual results.15 Note that MCPayoff relates to MCPayoffList via both inheritance and composition, i.e. MCPayoffList is an MCPayoff and contains MCPayoffs.

In keeping with a view of each iteration of Monte Carlo simulation as a mapping of a draw of random variables to a discounted option payoff, the object representing the price process has the task of converting the draw of random variables into a realisation of the price path of the underlying asset(s). For geometric Brownian motion, it is straightforward to generate price paths based on the exact (i.e. lognormal) transition densities, and thus there is no bias in the simulation at any level of discretisation. This is implemented in the class GeometricBrownianMotion, the public interface of which is given in Listing 7.8.

After constructing an instance of GeometricBrownianMotion from a vector of BlackScholesAssets, the timeline of dates, for which realisations of the underlying assets need to be observed, can be set using the member function set.timeline(). When GeometricBrownianMotion is used in conjunction with MCMapping, MCMapping passes the timeline of required observation dates from MCPayoff into GeometricBrownianMotion::set.timeline().

The member function mapping() of MCMapping (see Listing 7.9) maps the draw of random variables to a discounted payoff; in order to generate the required price path of the underlying asset(s), mapping() calls the overloaded operator() of the price process class, e.g. GeometricBrownianMotion. De-

15 See McCallPut.cpp on the website for example usage.