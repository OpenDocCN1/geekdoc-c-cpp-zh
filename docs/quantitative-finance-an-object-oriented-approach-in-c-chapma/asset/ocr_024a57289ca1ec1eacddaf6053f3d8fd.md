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

# Listing 7.4: Generating a Monte Carlo estimate to a desired accuracy

the Monte Carlo estimator.9 Additional simulations are then performed until (7.18) is reduced to the desired level. The number of additional simulations required can be predicted by noting that (7.18) will decrease approximately proportionately to the square root of the number of simulations, so we set the size of the next batch of simulations to

\(\left( \frac{\text{current accuracy}}{\text{required accuracy}} \right)^2 n - n\) (7.19)

As a simple example of using MCGenericer and MCGatherer, consider the Black/ Scholes model implemented in MCGenericTest.cpp,7 where the stock price under the risk neutral measure at time T is given by

\(S(T) = S(0) \exp \left\{ \left( r - \frac{1}{2}\sigma^2 \right) T + \sigma W(T) \right\}\) (7.20)

where W(T) is normally distributed with mean 0 and variance T. We want to

6 In order to cater for multiple payoffs evaluated in the same Monte Carlo simulation (e.g. a rtype of Array<double,1>), σn is accessed via MCGatherer::max_stddev(). The implementation of this template member function is specialised for different cases of rtype: MCGatherer<double>::max_stddev() simply returns MCGatherer::stdev(), which is the standard deviation of the Monte Carlo estimator as defined in (7.4), while MCGatherer<Array<double,1> >::max_stddev() returns the root mean square deviation of the multiple Monte Carlo estimators collected by this MCGatherer object.

7 Available on the website for this book.