
unit variance by setting \(c_1 = 0\) and \(c_2 = 0\). We truncate the series expansion by setting \(c_j = 0 \forall j > k\) for some choice of \(k \ge 4\). Denote by

```
\(\mathcal{C}_k = \{(c_3, c_4, \dots, c_k) \in \mathbb{R}^{k-2} | f(x) \ge 0 \forall x\} \quad (6.12)\)
```

the set of permissible coefficients when the series is truncated at \(k\). Note that if \(c_j \neq 0\) for \(j\) odd, then we must have \(c_{j+1} \neq 0\) in order to obtain a valid density. This is because if the highest exponent, say \(j\), in the polynomial term of \(f(x)\) is odd, for \(c_j > 0\) there exists a \(\eta < 0\) such that \(f(x) < 0 \forall x > \eta\), and for \(c_j < 0\) there exists a \(\eta > 0\) such that \(f(x) < 0 \forall x > \eta\). Thus, for odd \(k\), \(\mathcal{C}_k = \mathcal{C}_{k-1}\), and it is therefore sufficient to consider only even \(k\). Furthermore, we have

## Lemma 6.4 (6.12) defines a convex set.

PROOF: If the coefficient vectors \(c^{(1)}\) and \(c^{(2)}\) are elements of \(\mathcal{C}_k\), i.e.

```
\(\sum_{i=0}^k c_i^{(1)}\text{He}_i(x) \ge 0 \text{ and } \sum_{i=0}^k c_i^{(2)}\text{He}_i(x) \ge 0 \forall x\)
```

then it immediately follows that for any \(0 \le \alpha \le 1\)

```
\(\sum_{i=0}^k (\alpha c_i^{(1)} + (1-\alpha)c_i^{(2)})\text{He}_i(x) \ge 0 \forall x\)
```

i.e. \(\alpha c^{(1)} + (1-\alpha)c^{(2)} \in \mathcal{C}_k\).

Let \(x_1, \dots, x_k\) denote the \(k\) (possibly complex) roots of the polynomial

```
\(\sum_{i=0}^k c_i \text{He}_i(x)\)
```

Then \(c \notin \mathcal{C}_k\) if for at least one \(1 \le i \le k, x_i \in \mathbb{R}\) and \(x_i = x_j\) for an even number of different \(j \neq i\). The boundaries of \(\mathcal{C}_k\) along any given direction \(d \in \mathbb{R}^{k-2}\) can be determined by two one-dimensional searches. Suppose the current position is \(c^{(0)} \in \mathcal{C}_k\). Then a move along the direction \(d\) can be represented as \(c^{(1)} = c^{(0)} + \lambda d, \lambda \in \mathbb{R}\), and we search for the smallest \(\lambda_{\text{upper}} > 0\) and the largest \(\lambda_{\text{lower}} < 0\) such that \(c^{(1)} \notin \mathcal{C}_k\), as determined by the above criterion.12

12 The polynomial roots can easily be calculated using Laguerre’s method — see e.g. Press, Teukolsky, Vetterling and Flannery (2007).

We can then modify Brent’s line search to find a \(\lambda_{\text{min}}\) moving us from \(c^{(0)}\) to the minimum of the calibration objective function along the direction \(d\) while ensuring that \(\lambda_{\text{lower}} < \lambda_{\text{min}} < \lambda_{\text{upper}}\). Once we have this one-dimensional minimisation algorithm along an arbitrary direction \(d\), we can use Powell’s algorithm for minimisation in multiple dimensions.

A probability density \(f(x)\) given by a truncated Gram/Charlier Type A

```
// Constructor.
GramCharlierAsset(
GramCharlier& xgc, //<< Gram/Charlier expanded density for the
// standardised risk-neutral distribution.
double xsgm, //<< Volatility level.
double ini, //<< Initial ("time zero.") value of the
// underlying asset.
double xT //<< Maturity for which the risk-neutral
// distribution is valid.
) : gc(xgc),sgm(xsgm),xzero(ini),T(xT),prices_(3) {};
```

## Listing 6.2: The constructor of GramCharlierAsset

series expansion, i.e.

\(f(x) = \sum_{j=0}^m c_j \text{He}_j(x) \phi(x)\) (6.13)

is represented by the class GramCharlier. The default constructor sets \(m = 0\), \(c_0 = 1\), i.e. \(f(x)\) is then the standard normal density \(\phi(x)\). Alternatively, the constructor

```
GramCharlier(const Array<double,1>& xcoeff); (6.14)
```

allows the coefficients \(c_j\) to be specified directly. Furthermore, the coefficients \(c_j\) and a volatility scaling parameter \(\sigma\) are calibrated by the member function

```
double fit::coefficients(
boost::function<double (double)> objective_function,
double sgm,int dim,double eps = 1e-12);
```

by minimising an externally supplied objective_function, where sgm is an initial guess of \(\sigma\), dim is the truncation threshold \(m\) in (6.13), and eps determines when the Powell minimisation is deemed to have converged.

The class GramCharlier is used by the class GramCharlierAsset to represent the risk neutral distribution of the underlying asset; its constructor is given in Listing 6.2. Note that an instance of GramCharlier is passed to GramCharlierAsset by reference; thus when the risk neutral distribution of GramCharlierAsset is calibrated to market data, this changes the coefficients in the original instance of GramCharlier accordingly. The member function

```
double call (double K,
double domestic_discount,
double foreign_discount = 1.0) const; (6.15)
```

implements a slightly more general version of the call option formula (6.10), i.e.

\(C = X(t)\tilde{B}(t,T)\mathcal{N}(d^+) - B(t,T)K\mathcal{N}(d^+ - \sigma)\) (6.16)
\(+ X(t) \left( \sum_{j=0}^\infty c_j \sigma^j \right)^{-1} \phi(d') \sum_{j=2}^\infty \sum_{i=1}^{j-1} c_j \sigma^j \text{He}_{j-1-i}(-d' + \sigma)\)

/* Best fit calibration to a given set of Black/Scholes implied
volatilities. */
double GramCharlierAsset::calibrate(const Array<double,1>* xtrikes,
                                     const Array<double,1>* xvols,
                                     double domestic_discount,
                                     double foreign_discount,
                                     int highest_moment)
{
   int i;
   strikes = *xtrikes;
   int len = strikes->extent(firstDim);
   if (len) prices_.resize(len);
   // Forward price of underlying
   double fwd = xzero * foreign_discount/domestic_discount;
   // Convert implied volatilities to call option prices
   for (i=0;i<len;++i)
      prices_(i) = domestic_discount *
                   genericBlackScholes(fwd,(*strikes)(i),
                                       (*xvols)(i)*sqrt(i),(*i),T,1);
   domestic_ = domestic_discount;
   foreign_ = foreign_discount;
   // Pass objective function to Gram/Charlier calibration routine
   boost::function<double (double)> objective_function =
       boost::bind(std::mem_fun(
       &GramCharlierAsset::calibration_objective_function),this,_1);
   return gc.fit_coefficients(objective_function,
                              (*xvols)(0),highest_moment);
}

## Listing 6.3: Calibrating the risk neutral distribution of GramCharlierAsset

with

\( d^* = \frac{\mu - \ln K + \sigma^2}{\sigma} \)
\( \mu = \ln \frac{X(t)\tilde{B}(t,T)}{B(T,T)} - \ln \sum_{j=0}^\infty c_j \sigma^j - \frac{1}{2}\sigma^2 \)

where \(\tilde{B}(T, T)\) is the "foreign discount factor", that is, if \(X(t)\) is an exchange rate in units of domestic currency per unit of foreign currency, (6.16) is the price of a call option on foreign currency struck in domestic currency, and \(\tilde{B}(t, T)\) is the foreign currency discount factor. Alternatively, if \(X(t)\) represents an equity index with, say, a dividend yield of \(y\), \(\tilde{B}(t, T) = \exp\{-y(T - t)\}\) can be interpreted as a "dividend discount factor". If \(X(t)\) represents an asset that does not pay any dividends during the life of the option, simply set \(\tilde{B}(t, T) = 1\) (the default in `call()`).

Calibration of the `GramCharlier` risk neutral distribution to market data is implemented in the member function `calibrate()` ( Listing 6.3). Market

/* Objective function for best fit calibration to a given set of
Black/Scholes implied volatilities. Note that this function
updates the volatility parameter sgm of GramCharlierAsset. */
double GramCharlierAsset::calibration_objective_function(double xsgm)
{
  int i;

  double result = 0.0;
  sgm = xsgm;

  for (i=0;i<strikes_->extent(firstDim);i++) {
    double redlf =
      (prices(i)-call((*strikes_)(i),domestic_, foreign_))
      / prices(i);

    result += redlf*redlf;
  }
  return result * 10000.0;
}

## Listing 6.4: The objective function when calibrating the risk neutral distribution of GramCharlierAsset

data is given in the form of the Black/Scholes implied volatilities xvols for
a given set of strikes. highest_moment determines the truncation threshold m. In calibrate(), the Black/Scholes implied volatilities are converted
to option prices. The objective of the calibration is to choose the volatility
scale parameter \(\sigma\) and the Gram/Charlier coefficients \(c_j\) so as to minimise the
sum of the squared relative differences between the “market” option prices
and the “model” option prices given by the member function call(). This is
implemented in the member function calibration_objective_function()
(Listing 6.4), which is passed to GramCharlier::fit_coefficients() by
calibrate().

As an example, consider the market data for EUR/USD options with one
month time to maturity on 24 January 2008 (Table 6.1). Option values are
given as “implied volatility quotes,” for at-the-money, and 25% and 10%
“delta” risk reversals (RR) and butterflies (BF). The “implied volatility” \(\sigma_{RR}\)
of a risk reversal is given by the difference of the Black/Scholes implied volatility
of an out-of-the-money call and put, and the “implied volatility” \(\sigma_{BF}\)
of a butterfly is given by the average of the Black/Scholes implied volatilities
of the out-of-the-money call and put, minus the at-the-money volatility \(\sigma_{ATM}\).
Denoting by \(\sigma_C\) and \(\sigma_P\) the implied volatilities, respectively, of the out-of-the-money
call and put, we have at each level of “delta”

\(\sigma_C = \sigma_{BF} + \frac{1}{2}\sigma_{RR} + \sigma_{ATM}\) (6.17)

\(\sigma_P = \sigma_C - \sigma_{RR}\) (6.18)

The “delta” determines the strikes of the out-of-the-money options, which
are such that the absolute value of the option delta equals the prescribed
