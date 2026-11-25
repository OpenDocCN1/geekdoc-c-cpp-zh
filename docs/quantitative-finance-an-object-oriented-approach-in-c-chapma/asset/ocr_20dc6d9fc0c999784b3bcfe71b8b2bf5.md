```
// ---------- create underlying asset ----------
Array<double,1> sgm1(1);
sgm1 = sgm;
ConstVol vol(sgm1);
BlackScholesAsset stock(@vol,S,0.03);
std::vector<cstd BlackScholesAsset*> underlying;
underlying.push_back(&stock);
// ---------- closed form option price ----------
cout << "S: " << S << " uK: " << uK << " K: " << mr << " r
<< "nN: " << mat << "nvolatility: " << sgm << endl;
double CFcall = stock.option(mat,K,r);
cout << "Closed form call: " << CFcall << endl;
double CPcall = CFcall;
// flat term structure for discounting
FlatTermStructure ts(r,0.0,mat+10.0);
```

Listing 7.12: Pricing a European call option in a model driven by geometric Brownian motion (i.e. Black/Scholes) — setup and closed form price. Full code available in AntitheticExample.cpp on the website.

The Monte Carlo estimator \(\hat{I}_N\) in (7.2) then becomes

```
\(\hat{I}_N = (b-a)\frac{1}{N} \sum_{i=1}^N \hat{f}(u_i)\)
```

and its variance

```
\(\hat{\sigma}_N = \frac{(b-a)^2}{N(N-1)} \sum_{i=1}^N (\hat{f}(u_i) - \hat{I}_N)^2\)
```

By (7.45) this requires twice as many evaluations of the function \(f(\cdot)\) as in plain Monte Carlo, so antithetic variates lead to a worthwhile variance reduction if

```
\(\text{Var}[\hat{f}(u)] < \frac{1}{2}\text{Var}[f(u)]\)
```

which is equivalent to

```
\(\text{Cov}[f(u), f(u')] < 0\)
```

If \(f(\cdot)\) is monotonic in \(u\), this condition is satisfied, but when \(f(\cdot)\) is symmetric around the mean of \(u\), antithetic variates would lead to no variance reduction at all. For most models and payoff functions encountered in finance, monotonicity of \(f(\cdot)\) will hold.\(^{20}\)

In the C++ implementation, at the level of the generic Monte Carlo algorithm class template `MCGeneric`, \(f(u)\) is calculated for each draw of \(u\) and the result collected in an `MCGatherer`. For antithetic sampling, \(f(u)\) is replaced by

\(^{20}\) A notable exception would be the “quadratic Gaussian” models such as the one discussed by Beaglehole and Tenney (1991), which involve a quadratic form of the driving state variable.