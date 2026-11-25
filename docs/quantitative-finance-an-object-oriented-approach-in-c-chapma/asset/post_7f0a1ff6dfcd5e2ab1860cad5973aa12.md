
```cpp
// Calculate the implied volatility for a given price.
double BlackScholesAsset::
impliedVolatility(double price,double mat,double K,double r,
int sign) const
{
	/* Create function for Black/Scholes formula with only the
	volatility variable, all other inputs fixed. Volatility
	is represented as the integral over squared volatility
	over the life of the option. */
	boost::function<double> objective_function
	= boost::bind(&BlackScholesAsset::genericBlackScholes,
	this,(double)(zero+(+dividend)(mat))/(+dividend)(0.0)),
	(double)(K*exp(-mat*r)),_1,sign);
	// instantiate Roots class
	RootsBoost::function<double (double),double,double>
	rs(objective_function,price,0.3,0.2,1e-9);
	// Solve for volatility input
	double vol = rs.solve();
	// Return implied volatility as annualised volatility.
	return sqrt(vol/mat);
}
```

## Listing 6.1: Calculating Black/Scholes implied volatility

thoughts about the future, model calibration is forward looking, while model estimation is backward looking.

Given market prices for options on the same underlying asset with different maturities, one will typically obtain different implied volatilities for different maturities. Usually, this can still be reconciled with the Black/Scholes model if one allows for time-varying deterministic volatility, as for example in Theorem 4.7 in Chapter 4.³ This is called the term structure of volatility. Given market prices for options on the same underlying asset with different strikes, typically one will also obtain different implied volatilities. As the implied volatilities of options away from the money are often higher than those of at-the-money options, this is called the volatility smile. A term structure of volatility smiles yields the volatility surface. However, the volatility smile cannot be reconciled with the assumptions of the Black/Scholes model; the presence of the smile is an unequivocal statement by the market that the model is wrong,⁴ specifically its assumption that the underlying asset follows geometric Brownian motion and has a lognormal distribution for each time horizon.

Much research has gone into constructing models that better reflect option prices observed in the market, though to date none has achieved the dominance and widespread acceptance to rival Black/Scholes. In this chapter, we will consider two approaches: implied distributions and stochastic volatility.

## 6.1 Calculating implied distributions

Early on, Breeden and Litzenberger (1978) noted that given option prices for a continuum of strikes for a particular maturity, the risk neutral probability distribution for the value of the underlying asset at maturity that can be recovered: Postulate a risk neutral probability density f(x) for the underlying asset X(T) and consider the forward price P of a put option with strike K,

$P = E[(K - X(T))^+] = \int_{-\infty}^{K} (K - x)f(x)dx$ (6.2)

Differentiating with respect to K, one obtains

$\frac{\partial P}{\partial K} = (K - K)f(K) + \int_{-\infty}^{K} f(x)dx$ (6.3)

$\frac{\partial^2 P}{\partial K^2} = f(K)$ (6.4)

Fitting a model to the implied risk neutral distribution is the most direct way of ensuring consistency with current market prices. In practice, market prices for options are available only for a small number of strikes, so it becomes necessary to interpolate. This interpolation could be implemented at any one of three levels: the option prices, the implied volatilities, or the implied distribution. At first glance, interpolation at the level of implied volatilities is attractive, because this abstracts from all other market and contract variables that enter into the option price and focuses on the incremental (i.e., volatility) information contained in these prices. However, the conditions one needs to impose on the interpolation of implied volatilities in order to maintain the absence of arbitrage are not straightforward.6 In contrast, any interpolated implied probability density, as long as it is a valid density, is arbitrage-free by construction.

5 Note that considering the forward price of the option removes the need to discount the expected payoff. If interest rates are deterministic, this means that f(x) will still correspond to the usual spot risk neutral probability measure. If interest rates are stochastic, f(x) will correspond to the time T forward measure (see Chapter 9). 6 See Jackwerth (2004) for a discussion of this issue. Alternatively, one possible approach to arbitrage-free interpolation of European call option prices is discussed in Section 6.2 below.

A particularly tractable way of representing the implied risk neutral density for fitting observed option prices is the Gram/Charlier Type A series expansion. Under the appropriate assumptions, a model where the risk neutral densities of the logarithm of the underlying asset value(s) are given by a Gram/Charlier Type A series expansion arguably is as tractable as the Black/Scholes model: As first demonstrated by Corrado (2007), European options can be priced analytically in terms of the full (untruncated) series

expansion; in fact, the Skipper/Buchen formula (4.52) for pricing a large class of exotic options in the Black/Scholes setting also generalises to the case where the joint distribution of multiple assets at multiple time points is given by Gram/Charlier Type A series expansions. The latter case is beyond the present scope, but the reader so inclined may wish to refer to Schlögl (2013).

In the case of a single asset X and a single maturity T, denote by x the standardised logarithmic value of X(T), i.e.

```
x = \frac{\ln X(T) - E[\ln X(T)]}{\sqrt{\text{Var}[\ln X(T)]}} \quad (6.5)
```

and make the following

### Assumption 6.1. The standardised risk-neutral distribution, viewed at a fixed time t for a fixed maturity T, of the logarithm of the asset price X(T) is given by the Gram/Charlier Type A series expansion

```
f(x) = \sum_{j=0}^\infty c_j \text{He}_j(x) \phi(x) \quad (6.6)

c_r = \frac{1}{r!} \int_{-\infty}^\infty f(x) \text{He}_r(x) dx

\phi(x) = \frac{1}{\sqrt{2\pi}} e^{-\frac{x^2}{2}}
```

i.e. \(\phi(x)\) is the standard normal density function.

The Hermite polynomials \(\text{He}_c(\cdot)\) are defined by the identity

```
(-D)^c \phi(x) = \text{He}_c(x) \phi(x) \quad (6.7)
```

where

```
D = \frac{d}{dx}
```

is the differential operator. Thus \(\text{He}_0(x) = 1\) and \(\text{He}_1(x) = x\), and the higher order polynomials can be generated by the recurrence relation

```
\text{He}_{n+1}(x) = x \text{He}_n(x) - n \text{He}_{n-1}(x) \quad (6.8)
```

Absence of arbitrage requires what Corrado (2007) calls an “explicit martingale restriction” on \(E[\ln X(T)]\), i.e.

### Proposition 6.2. Under Assumption 6.1, the risk-neutral expected value \(\mu\) of the logarithm of the asset price \(X(T)\) must satisfy

```
\mu = \ln \frac{X(t)}{B(t,T)} - \ln \sum_{j=0}^\infty c_j \sigma^j - \frac{1}{2} \sigma^2 \quad (6.9)
```

where \(X(t)\) is the current asset value, \(B(T,t)\) is the value at time \(t\) of a zero coupon bond maturing in \(T\), and \(\sigma\) is the standard deviation of \(\ln X(T)\).

Setting \(\sigma = \sqrt{\text{Var}[\ln X(T)]}\), one then obtains⁸

### Proposition 6.3. Under Assumption 6.1, the price of a call option at time \(t\) on the asset \(X(T)\) with expiry \(T\) is given by

```
\(\begin{aligned} C &= B(T,t) \int_{-\infty}^{\infty} [e^{\sigma x + \mu} - K]^+ f(x) \, dx \\ &= X(t)N(d^*) - B(T,t)KN(d^* - \sigma) \\ &+ X(t) \left( \sum_{j=0}^{\infty} c_j \sigma^j \right)^{-1} \phi(d^*) \sum_{j=2}^{\infty} \sum_{i=1}^{j-1} c_i \sigma^i He_{j-1-i}(-d^* + \sigma) \end{aligned}\)
```

with

```
\(d^* = \frac{\mu - \ln K + \sigma^2}{\sigma}\)
```

Given Proposition 6.3, one can use a set of market option prices for different strikes at a fixed maturity to calibrate the risk-neutral distribution of the underlying asset price. When calculating option prices using (6.10), the infinite sum is truncated after a finite number of terms. It is well known that in this case, due to the polynomial terms in the Gram/Charlier Series A expansion, conditions need to be imposed on the expansion coefficients \(c_j\) in (6.6) in order to ensure that \(f(x)\) represents a valid probability density with \(f(x) \ge 0 \forall x\).⁹ For truncation after the fourth moment, the case most commonly considered in the literature, Jondeau and Rockinger (2001) characterise the set of permissible values of \(c_3\) and \(c_4\). On the basis of their result, one can constrain the optimisation in the calibration (typically involving the minimisation of some sort of squared distance between market and model prices) to always yield a valid density. Unfortunately, it is not clear how one can extend their approach in a practicable manner to truncated Gram/Charlier expansions involving moments of higher order. However, common well-known unconstrained non-linear optimisation algorithms can be adapted to ensure that the calibrated expansion coefficients in fact yield a valid probability density. Here, we proceed to do so by confining Brent’s line search within Powell’s algorithm to a convex set of permissible coefficients in a truncated Gram/Charlier expansion.

It always holds that \(c_0 = 1\), and we standardise \(f(x)\) to zero expectation and
