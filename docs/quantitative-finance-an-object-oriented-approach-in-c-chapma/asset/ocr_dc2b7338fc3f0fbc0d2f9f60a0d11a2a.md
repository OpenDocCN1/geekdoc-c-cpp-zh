```
template <class price_process,
              class random_variable>
class QR_generator> double
RandomShiftQMCMapping<price_process,random_variable,QR_generator>
:mapping( random_variable x)
{
  size_t i;
  double result = 0.0;
  QRgen.reset();
  for (i=0;i<QRgen.number_of_points();i++)
  result += mc_mapping(mapping(QRgen.random(x));
  return result/QRgen.number_of_points();
}
```

Listing 7.26: Mapping a given random shift to a quasi-random Monte Carlo estimate

No new code is required to implement the outer loop — this is simply a generic Monte Carlo algorithm, which can be instantiated by

```
MCGeneric::Array<double,2>, double,
RandomArray<ranlib::Uniform<double>,double>>
randomQMC(QRfunc,unigen); (7.91)
```

where unigen is a RandomArray<ranlib::Uniform<double>,double> with member function random() returning an Array<double,2>& of the appropriate size — as before in SobolArray, the convention is to have a (j x n) Array when each draw of the Monte Carlo simulation requires n independent points of dimension j, e.g. for n time steps of a j-dimensional stochastic process. Running

```
randomQMC.simulate(mcgatherQRan,32) ; (7.92)
```

on the MCGatherer mcgathererQRan then results in a reasonably meaningful standard deviation for the Monte Carlo estimator mcgatherQRan.mean() being returned by mcgatherQRan.stddev().

The inner, quasi-random simulation loop is contained in the functor boost::function<double (Array<double,2>)> QRfunc (7.93)

```
To instantiate QRfunc by
QRfunc =
boost::bind(&RandomShiftQMCMapping<GeometricBrownianMotion,
Array<double,2>,SobolArrayNormal>::mapping,
&QR_mapping,.1);
```

we need an instance QR mapping of the template class RandomShiftQMCMapping<GeometricBrownianMotion, Array<double,2>, SobolArrayNormal> (7.94)

The public interface of this class template mirrors MCMapping (see Listing 7.5), and it maps a realisation of the random shift v to a quasi-random estimate of a discounted expected payoff. The constructor of RandomShiftQMCMapping