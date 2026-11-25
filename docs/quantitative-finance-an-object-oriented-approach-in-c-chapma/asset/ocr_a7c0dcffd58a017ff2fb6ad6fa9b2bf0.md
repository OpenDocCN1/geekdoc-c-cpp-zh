```
// setup MBinaries
Array<int,2> xS(1,1);
xS = 1;
Array<int,2> mindex(2,2);
mindex = 0, 1,
     N, N;
Array<double,1> malpha(2);
malpha = 1.0, 0.0;
Array<double,2> mA(1,2);
mA = 1.0, -1.0;
Array<double,1> ma(1);
ma = K/S;
MBinaries M(underlying,ts,T,T,index,malpha,xS,mA,ma);
double MiPrice = M1.price();
Array<double,1> malpha2(2);
malpha2 = 0.0, 1.0;
MBinaries M2(underlying,ts,T,T,index,malpha2,xS,mA,ma);
cout << "MBinaries price of Margrabe option: "
     << MiPrice-K/S+m2_2.price() << endl;
```

Listing 7.23: Setting up M-binaries for a Margrabe option to benchmark quasi-random Monte Carlo simulation

step length \(\sqrt{\Delta t}\) this \((j \times n)\) `Array` can be used to generate \(n\) increments of a \(j\)-dimensional Brownian motion.

Listings 7.22–7.24 demonstrate how to use quasi-random Monte Carlo to price a Margrabe option (i.e. option to exchange one asset for another, see Theorem 4.7) in a two-factor Black/Scholes model with \(N\) time steps, comparing the result to the closed-form solution.37 The multiple time steps are for demonstration purposes only, as in this case of a European option a single time step would be sufficient. Note that the quasi-random Monte Carlo setup is essentially the same as the pseudo-random setup,38 the only difference being that an instance of

```
RandomArray<ranlib::NormalUnit<double>, double>
```

is replaced by an instance of SobolArrayNormal, and on a quasi-random simulation the standard deviation of the Monte Carlo estimate (as supplied by MCGatherer::stddev()) does not provide a meaningful error estimate.

# 7.8.4 Randomised quasi-random Monte Carlo

It is difficult to obtain a meaningful error estimate through quasi-random methods alone, but a particularly simple way of getting around this problem

37 The full working code for this example is given in the file QRMargrabeExampleReduced.cpp on the website.
38 Both quasi-random and pseudo-random Monte Carlo for this option are implemented in the file QRMargrabeExample.cpp on the website.