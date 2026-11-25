
```cpp
template <class price_process,
          class random_variable>
double
RandomShiftQMCMapping<price_process, random_variable, QR_generator>::
mapping(random_variable x)
{
  size_t i;
  double result = 0.0;
  QRgen.reset();
  for (i = 0; i < QRgen.number_of_points(); i++)
    result += mc_mapping(mapping(QRgen.random(x));
  return result / QRgen.number_of_points();
}
```

### Listing 7.26: Mapping a given random shift to a quasi-random Monte Carlo estimate

No new code is required to implement the outer loop — this is simply a generic Monte Carlo algorithm, which can be instantiated by

```cpp
MCGeneric<Array<double,2>, double, RandomArray<ranlib::Uniform<double>,double>> randomQMC(QRfunc, unigen); (7.91)
```

where unigen is a RandomArray<ranlib::Uniform<double>,double> with member function random() returning an Array<double,2>& of the appropriate size — as before in SobolArray, the convention is to have a (j x n) Array when each draw of the Monte Carlo simulation requires n independent points of dimension j, e.g. for n time steps of a j-dimensional stochastic process. Running

```cpp
randomQMC.simulate(mcgathererQRan, 32); (7.92)
```

on the MCGatherer mcgathererQRan then results in a reasonably meaningful standard deviation for the Monte Carlo estimator mcgathererQRan.mean() being returned by mcgathererQRan.stddev().

The inner, quasi-random simulation loop is contained in the functor boost::function<double (Array<double,2>)> QRfunc (7.93)

```cpp
QRfunc =
boost::bind(&RandomShiftQMCMapping<GeometricBrownianMotion,
                                      Array<double,2>, SobolArrayNormal>::mapping,
                                      &QR_mapping, _1);
```

we need an instance QR mapping of the template class RandomShiftQMCMapping<GeometricBrownianMotion, Array<double,2>, SobolArrayNormal> (7.94)

The public interface of this class template mirrors MCMapping (see Listing 7.5), and it maps a realisation of the random shift v to a quasi-random estimate of a discounted expected payoff. The constructor of RandomShiftQMCMapping

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_278_0.png)

### Figure 7.6: Convergence of confidence intervals for Monte Carlo estimate of Margrabe option price, log/log scale, trendline added for quasi-random case.

(given in Listing 7.25) creates the appropriate MCMapping from objects representing the payoff, the price process of the underlying(s), the term structure of interest rates and the index of the numeraire asset associated with the martingale measure under which the simulation is conducted. The member function mapping() (given in Listing 7.26) and analogously mappingArray() (for multiple payoffs) calculate the quasi-random estimate for a given shift of the quasi-random sequence generator, e.g. SobolArrayNormal, by overloading the member function random(), e.g.

```cpp
Array<double,2>& SobolArrayNormal::random(Array<double,2>& shift)
```

Listing 7.27 gives an example of pricing a Margrabe option in a two-factor Black/Scholes model using randomised quasi-random Monte Carlo — this is the “randomised” version of Listing 7.24. The full working code is given in QRMargrabeExample.cpp on the website. This example program compares pseudo-random Monte Carlo (with and without antithetic sampling) with randomised quasi-random Monte Carlo. Figure 7.6 plots the convergence of the confidence intervals in the three cases — note how quasi-random sampling improves the speed of convergence, while antithetic sampling reduces the level of the initial error, but converges at the same O(N^-2) rate as “plain” Monte Carlo.

Randomisation allows us to control variates in combination with quasi-random sampling — this is implemented in the file QRCVTest.cpp on the website, for the case of a call option on the arithmetic average. Note that using the template-based implementation of the generic Monte Carlo algorithm

```cpp
// Margrabe option price by randomised quasi-random Monte Carlo
// asset price process
GeometricBrownianMotion gbm(underlying);
// create MCPayoffList from std::libraries
std::vector<MCPayoff*> payoffPtrs; MCPayoff * M1_get_payoff();
boost::shared_ptr<MCPayoff> payoff1 = M1_get_payoff();
boost::shared_ptr<MCPayoff> payoff2 = M2_get_payoff();
MCPayoffList mcpayofflist;
mcpayofflist.push_back(payoff1);
mcpayofflist.push_back(payoff2);
// For nested construction of randomised QMC using random shift
MCPayoffList mcpayofflist2(mcpayofflist);
// * generator for array of uniform random numbers to shift each coordinate
// of the Sobol points *//
RandomArray<ranlib::Uniform<double>,double> ugen(ugen,2,N);
uniform<0,1> uniform;
cout << "randomised QR MC value,95% CI lower bound," ;
cout << " 95% CI upper bound,Difference in standard errors,CI width\n";
boost::math::normal normal;
double d = math::quantile(normal,0.955);
double Fprice = math::quantile(normal);
// loop to demonstrate convergence
while (n<=maxpaths) {
// Nested construction of randomised QMC using random shift
SobolArray<ranlib::sobol<uint,N/2>> sobol;
// MC random array of uniform random numbers to a shifted quasi-random
// simulation estimate of discounted payoffs */
RandomShiftQMCMapping<GeometricBrownianMotion,Array<double,2>,
    SobolArray<Normal>>
QR_mapping(sobol,mcpayofflist,gbm,t,numeraires_index);
// mapping function
boost::function<double (Array<double,2>)> QRfuncn =
    boost::bind(RandomShiftQMCMapping<GeometricBrownianMotion,
    Array<double,2>,
    SobolArray<ranlib::sobol<uint,N/2>>>::mapping,
    &QR_mapping,_1);
// generic Monte Carlo algorithm object
MCGeneric<Array<double,2>,double,
    RandomArray<ranlib::Uniform<double>,double> >
    mcgeneric(QRfuncn,uniform,gen);
mcgeneric.simulate(gen, 64);
cout << mcgeneric.mean() << "," ;
cout << mcgeneric.mean()-d*mcgeneric.stddev() << "," ;
cout << mcgeneric.mean()+d*mcgeneric.stddev() << "," ;
cout << mcgeneric.mean()-0.5*Fprice/mcgeneric.stddev() << "," ;
n += 2; }
```

### Listing 7.27: Pricing a Margrabe option by randomised quasi-random Monte Carlo simulation

![](img/a42cb4a0b97f32a3e3e0c3f2e94e4795_280_0.png)

### Figure 7.7: Convergence of confidence intervals for Monte Carlo estimate of Margrabe option price, with and without control variates (CV), log/log scale, trendline added for quasi-random (QR) cases.

(i.e. MCGeneric and MCGatherer), no new code is required to combine control variates with quasi-random sampling. Figure 7.7 compares the variance reduction achieved using control variates, quasi-random sampling, and a combination of the two. The number of paths in each of the three cases is normalised to maintain the same number of evaluations of the payoff function in each case. Initially, pseudo-random Monte Carlo with control variate is more accurate than quasi-random Monte Carlo, even if a control variate is used with the latter. This is because the control variate is only effective at the level of the randomisation, not at the level of the inner, quasi-random loop, and the randomisation only uses a limited number of draws (here 64). However, as quasi-random sampling provides better convergence, its accuracy eventually surpasses that of pseudo-random sampling with control variate. The contribution of the control variate to variance reduction, when combining quasi-random sampling and control variate, decreases as the number of quasi-random points is increased. One may reach the point where it is counter-productive, since the control variate requires an additional evaluation of the payoff function, so in our normalised comparison the number of quasi-random points without control variate is twice as large as in the case with control variate.

## The Heath/Jarrow/Morton model

Modelling a stochastic evolution of the term structure of interest rates in continuous time initially was based on an “economic equilibrium” approach, beginning with the seminal paper of Vasicek (1977). In that model, continuously compounded interest rates are normally distributed, and thus may become negative with positive probability. Subsequently, the model of Cox, Ingersoll and Ross (1985) guaranteed non-negative interest rates. In both cases, however, the initial term structure of interest rates was a model output, rather than input, making it difficult to fit the model to a term structure currently observed in the market and thus severely limiting the models’ practical usefulness. Hull and White (1990) extended the Vasicek model to allow an exact fit to a current term structure by calibrating a time-dependent drift term. In all these papers, the quantity that was directly modelled was the continuously compounded short rate.¹ By postulating different dynamics for the continuously compounded short rate, various other so-called *short rate models* were proposed by a number of authors, including Brennan and Schwartz (1977), Black and Karasinski (1991) and Chan, Karolyi, Longstaff and Sanders (1992).

Going beyond modelling the short rate, Heath, Jarrow and Morton (1992) developed a *model framework* for the stochastic evolution of the entire term structure, specified in the form of instantaneous forward rates for all maturities.² Under mild technical conditions, it can be shown that all arbitrage-free diffusion-based term structure models are special cases of the general Heath/Jarrow/Morton (HJM) framework.³ The models of Vasicek (1977) and Hull and White (1990) can be considered one-factor Gauss/Markov HJM models — “Gauss” because continuously compounded interest rates in these models form a normal (Gaussian) distribution, and one-factor “Markov” because the term structure dynamics are Markovian in a single “factor.” The model of Cox, Ingersoll and Ross (1985) is also a one-factor Markovian HJM model, with a non-central chi-square-distributed short rate. The less tractable short rate models of Brennan and Schwartz (1977), Black and Karasinski

- 1. See Definition 2.4 in Chapter 2.
- 2. I.e. a representation of the term structure of interest rates as per Definition 2.9 in Chapter 2.
- 3. The HJM approach can be extended to jump-diffusion dynamics for default-free interest rates (see e.g. Chiarella and Nikitopoulos (2003)), as well as to the modelling of term structures of defaultable interest rates (see e.g. Schönbucher (2003) and Chiarella, Schlögl and Nikitopoulos (2007)).
