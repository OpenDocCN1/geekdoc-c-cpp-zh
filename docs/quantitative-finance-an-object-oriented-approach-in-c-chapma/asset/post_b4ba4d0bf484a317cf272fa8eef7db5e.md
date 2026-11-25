
```
template <class argtype,class rettype,
class random_number_generator_type>
double MCGenericer<argtype,rettype,random_number_generator_type>::
simulate(MCGatherer<rettype>& mcGatherer,
unsigned long initial_number_of_simulations,
double required_accuracy,
double confidence_level)
{
unsigned long n = initial_number_of_simulations;
simulate(mcGatherer,initial_number_of_simulations);
double d = N::inverse(confidence_level);
double current_accuracy = d * mcGatherer.max_stddev();
while (required_accuracy<current_accuracy) {
double q = current_accuracy/required_accuracy;
q *= q;
unsigned long additional_simulations = n * q - n;
if (!additional_simulations) break;
simulate(mcGatherer,additional_simulations);
n += additional_simulations;
current_accuracy = d * mcGatherer.max_stddev(); }
return current_accuracy;
}
```

### Listing 7.4: Generating a Monte Carlo estimate to a desired accuracy

the Monte Carlo estimator. Additional simulations are then performed until (7.18) is reduced to the desired level. The number of additional simulations required can be predicted by noting that (7.18) will decrease approximately proportionately to the square root of the number of simulations, so we set the size of the next batch of simulations to

\(\left( \frac{\text{current accuracy}}{\text{required accuracy}} \right)^2 n - n\) (7.19)

As a simple example of using MCGenericer and MCGatherer, consider the Black/Scholes model implemented in MCGenericTest.cpp,7 where the stock price under the risk neutral measure at time T is given by

\(S(T) = S(0) \exp \left\{ \left( r - \frac{1}{2}\sigma^2 \right) T + \sigma W(T) \right\}\) (7.20)

where W(T) is normally distributed with mean 0 and variance T. We want to

6 In order to cater for multiple payoffs evaluated in the same Monte Carlo simulation (e.g. a rtype of Array<double,1>), σn is accessed via MCGatherer::max_stddev(). The implementation of this template member function is specialised for different cases of rtype: MCGatherer<double>::max_stddev() simply returns MCGatherer::stdev(), which is the standard deviation of the Monte Carlo estimator as defined in (7.4), while MCGatherer<Array<double,1> >::max_stddev() returns the root mean square deviation of the multiple Monte Carlo estimators collected by this MCGatherer object.

7 Available on the website for this book.

| Paths | MC value | 95% CI lower bound | 95% CI upper bound | Difference in standard errors |
|---|---|---|---|---|
| 100 | 14.1060 | 9.8154 | 18.3966 | -1.4738 |
| 400 | 15.8688 | 13.5168 | 18.2209 | -1.4558 |
| 1600 | 16.6760 | 15.5070 | 17.8450 | -1.7933 |
| 6400 | 17.9812 | 17.3623 | 18.6002 | 0.0817 |
| 25600 | 18.0816 | 17.7796 | 18.3835 | 0.7139 |
| 102400 | 18.0850 | 17.9346 | 18.2354 | 1.4710 |
| 409600 | 17.9905 | 17.9156 | 18.0653 | 0.8784 |
| 1638400 | 17.9628 | 17.9255 | 18.0002 | 0.5435 |

Table 7.1 Convergence of the Monte Carlo estimator for the price of a European call option to the closed form solution. The closed form price is 17.9505.

use Monte Carlo simulation to calculate the price of a European call option via the expected discounted value

```
E[e^{-rT} \max(0, S(T) - K)] \tag{7.21}
```

We can write the discounted payoff inside the expectation as a function f of a standard normal random variable \(\xi\):

```
f(\xi) = e^{-rT} \max\left(0, S(0) \exp\left\{\left(r - \frac{1}{2}\sigma^2\right)T + \sigma\sqrt{T}\xi\right\} - K\right) \tag{7.22}
```

This function can be bound to a boost::function<double (double)> function and passed to an MCGeneric<double,ranlib::NormalUnit<double>> object, which is then used to run the Monte Carlo simulations.

Table 7.1 gives the output of MCGenericTest.cpp for 100 up to 1638400 simulations.8 One clearly sees the convergence of the Monte Carlo estimate to the closed form Black/Scholes price. As per (7.5), the 95% confidence interval around the Monte Carlo estimate tightens proportionally to the square root of the number of simulations. The last column gives the difference between the Monte Carlo estimate and the closed form value in terms of the number of standard deviations \(\hat{\sigma}_n\), i.e.

```
\frac{\text{MC value} - \text{closed form value}}{\hat{\sigma}_n} \tag{7.23}
```

This is a useful when testing the correctness of a Monte Carlo simulator against a closed form solution. The probability that the absolute value of (7.23) is greater than 2 is about 5%. Thus an absolute value greater than 2 is "suspicious" and indicates a possible bias in the simulation. If one subsequently increases the number of simulations, this value will either drop back

8 The initial stock price was 100, the volatility 30%, the continuously compounded interest rate 5%. The price is for a European call option with strike 100 maturing in 1.5 years.

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_228_0.png)

Figure 7.2 The two-stage mapping of random numbers to asset prices, to the discounted payoff

below 2 (as in Table 7.1) or continue to increase, reaching ever larger and more improbable values. The latter effectively proves the presence of a bias in the simulator. Whenever possible, an implementation of a Monte Carlo simulator should be tested on a payoff with a known closed form expectation, before proceeding to use the simulator to calculate expectations for which no closed form is available.

## 7.3 Simulating asset price processes following geometric Brownian motion

In many cases, the payoff that one wishes to evaluate may depend on the value of several assets at several points in time. It is thus convenient to view steps 2 and 3 in Algorithm 7.1 as a two-stage mapping, as illustrated in Figure 7.2: First, a set of random numbers is used to generate the required asset prices at the required points in time, based on the stochastic model. Second, the asset prices thus obtained are mapped to the discounted payoff.

We encapsulate the two steps in the template class MCMapping, the public interface of which is given in Listing 7.5. In turn, the mapping of random numbers to asset prices is delegated to the template parameter class price_process, and the asset prices are then mapped to a payoff by a class derived from the abstract base class MCPayoff.

The logic of MCMapping is best demonstrated in an example. Consider the option to exchange one asset for another in Theorem 4.7. There are two underlying assets, the dynamics of which are given by (4.50), i.e. by two geometric Brownian motions driven by the same (generally multidimensional) Wiener process. We can represent each asset by the BlackScholesAsset class introduced in Chapter 4. Assume that the dimension of the driving Wiener

```
template <class price_process,class random_variable>
class MCMapping {
public:
	// Constructor.
	MCMapping(MCPayoff& xpayoff,
		price_process& xprocess,
		const TermStructure& xts,
		int xnumeraire_index = -1);
	/// Choose the numeraire asset for the equivalent martingale
	/// measure under which the simulation is carried out.
	bool set_numeraire_index(int xnumeraire_index);
	/// The function mapping a realisation of the (often
	/// multidimensional) random variable x to the discounted
	/// payoff.
	double mapping(random_variable x);
	/// The function mapping a realisation of the (often
	/// multidimensional) random variable x to multiple discounted
	/// payoffs.
	Array<double,1> mappingArray(random_variable x);
};
```

### Listing 7.5: The public interface of the template class MCMapping

process is two$^9$ and for simplicity set volatilities to be constant using the class ConstVol.$^{10}$ Thus we could initialise the two assets by

```
Array<double,1> sgm1(2);
sgm1 = 0.3, 0.0;
ConstVol vol1(sgm1);
BlackScholesAsset asset1(vol1,100.0);
Array<double,1> sgm2(2);
sgm2 = 0.2, 0.1;
ConstVol vol2(sgm2);
BlackScholesAsset asset2(vol2,100.0);
```

To represent the joint stochastic process of assets with Black/Scholes-type dynamics and to map random variables representing increments of geometric Brownian motion to a realisation of the asset price paths, we use the class GeometricBrownianMotion. This class has a constructor, which takes as its argument a set of underlying assets, represented by a std::vector<const BlackScholesAsset*>&; thus we need the following sequence of statements:$^{11}$

9 This is by no means a necessary assumption. However, a dimension of one would lead to unnecessarily poorly correlated asset dynamics, while a dimension greater than two is unnecessary when there are only two assets. 10 In practice we are only two assets. In the presence of a term structure of volatility one might instead use PiecewiseConstVol. 11 The implementation of GeometricBrownianMotion is discussed below.
