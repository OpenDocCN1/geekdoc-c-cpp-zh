```
bool set_timeline(const Array<double,1>& timeline); (8.131)
```

sets the simulation time line, i.e. the time points for which the state variables, and thus the chosen financial variables, are going to be simulated. For each time step, it creates an instance of the class MultivariateNormal, representing a joint normal distribution with zero means and the variance/covariance matrix for the state variable increments, which is filled with values calculated according to (8.124)-(8.126), etc. By calling the appropriate member function of MultivariateNormal, i.e.

```
mvn[j-1]->transform_random_variables(current_x); (8.132)
```

in Listing 8.8, the input independent random variables are transformed into variates with the correct covariances.16

In addition, set_timeline() appropriately resizes the Arrays state_variables (to hold the state variable realisations) and state_variable_drifts, initialises the (time zero) terminal forward exchange rates and equity prices, and calls set_numeraire(current_numeraire) to refresh the expectations of the state variable increments contained in state_variable_drifts. If the simulation is conducted under the domestic discrete rolling spot martingale measure, these expectations are calculated in set_numeraire() according to equations (8.104), (8.109), (8.116), (8.120) and (8.123). If a different numeraire is chosen, the appropriate measure changes are applied to the state_variable_drifts. Note that the calculations of the expectations and covariances of the state variable increments is expressed in terms of integrals over sum products of vector-valued volatility functions, just as in Section 8.4.2, and therefore — as in Section 8.5 — the implementation of these calculations also abstracts from the concrete specification of the volatility function (e.g. ConstVol, ExponentialVol or PiecewiseVol)17 by encapsulating the volatility integral calculations in three virtual member functions of the abstract base class DeterministicAssetVol. For the calculations involving the state variables z_j or \tilde{z}_j, the pure virtual member function of DeterministicAssetVol,

```
boost::shared_ptr<DeterministicAssetVol>
component.vol(int i) const; (8.133)
```

when called from a concrete instance of a class derived from DeterministicAssetVol representing the interest rate term structure HJM volatility function, returns a Boost shared_ptr to an instance representing the volatility of z_i.18