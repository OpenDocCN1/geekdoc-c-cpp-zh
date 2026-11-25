
as

\[
\left( \begin{matrix} F(\xi_1 \Delta t) \\ \vdots \\ F(\xi_{\overline{n}-1} \Delta t) \end{matrix} \right)^\top_F = F(0) + \left( \begin{matrix} b_1 \Delta t \\ b_2 \Delta t^2 \\ \vdots \\ b_{\overline{n}-1} \Delta t^{\overline{n}-1} \end{matrix} \right)^\top_b \left( \begin{matrix} \xi_1 & \xi_2 & \dots & \xi_{\overline{n}-1} \\ \xi_1^2 & \xi_2^2 & \dots & \xi_{\overline{n}-1}^2 \\ \vdots & \vdots & \ddots & \vdots \\ \xi_1^{\overline{n}-1} & \xi_2^{\overline{n}-1} & \dots & \xi_{\overline{n}-1}^{\overline{n}-1} \end{matrix} \right)_\Xi
\]
(4.169)

Solving this system for \(b\) yields

\[
b^\top = (F^\top - F(0))\Xi^{-1}
\]
(4.170)

Inserting this back into (4.168) for \(n = \overline{n}\) and solving for \(F(0)\) yields

\[
F(\Delta t) = F(0) + (F^\top - F(0))\Xi^{-1} \begin{pmatrix} 1 \\ 1 \\ \vdots \\ 1 \end{pmatrix}
\]
\[
\Rightarrow F(0) = \left( F(\Delta t) - F^\top \Xi^{-1} \begin{pmatrix} 1 \\ 1 \\ \vdots \\ 1 \end{pmatrix} \right) \left( 1 - (1 \ 1 \ \dots \ 1) \Xi^{-1} \begin{pmatrix} 1 \\ 1 \\ \vdots \\ 1 \end{pmatrix} \right)^{-1}
\]

Thus we have the polynomial Richardson extrapolation

\[
F(0) = \sum_{n=1}^{\overline{n}} c_n F(\xi_n \Delta t)
\]
(4.171)

where the coefficients \(c_n\) are given by

\[
c_n = \begin{cases} - \{ \Xi^{-1} (1 \ 1 \ \dots \ 1)^\top \}_n c_0^{-1} & \text{for } 1 \le n < \overline{n} \\ c_0^{-1} & \text{for } n = \overline{n} \end{cases}
\]
(4.172)

and \(c_0 = 1 - (1 \ 1 \ \dots \ 1) \Xi^{-1} (1 \ 1 \ \dots \ 1)^\top\), denoting by \(\{ \dots \}_n\) the \(n\)-th element of the vector given by the expression between the brackets. The coefficients \(c_n, 1 \le n \le \overline{n}\), are returned by the member function **coefficients()** of the class **PolynomialRichardsonExtrapolation**.

Given the general formula \(P_n(X(T_0, T_0, T))\) and the coefficients for the \(\overline{n}\)-th degree Richardson extrapolation, we have the \(\overline{n}\)-th degree Geske-Johnson approximation of the American put price implemented in the member function

| r | strike | σ | expiry | Geske/Johnson | C++ |
|---|--------|---|--------|---------------|-----|
| 0.0488 | 35 | 0.2 | 0.0833 | 0.0062 | 0.0062 |
| 0.0488 | 35 | 0.2 | 0.3333 | 0.1999 | 0.2001 |
| 0.0488 | 35 | 0.2 | 0.5833 | 0.4321 | 0.4321 |
| 0.0488 | 40 | 0.2 | 0.0833 | 0.8528 | 0.8521 |
| 0.0488 | 40 | 0.2 | 0.3333 | 1.5807 | 1.5808 |
| 0.0488 | 40 | 0.2 | 0.5833 | 1.9905 | 1.9906 |
| 0.0488 | 45 | 0.2 | 0.0833 | 4.9985 | 4.9969 |
| 0.0488 | 45 | 0.2 | 0.3333 | 5.0951 | 5.0949 |
| 0.0488 | 45 | 0.2 | 0.5833 | 5.2719 | 5.2718 |
| 0.0488 | 35 | 0.3 | 0.0833 | 0.0774 | 0.0774 |
| 0.0488 | 35 | 0.3 | 0.3333 | 0.6969 | 0.6969 |
| 0.0488 | 35 | 0.3 | 0.5833 | 1.2194 | 1.2191 |
| 0.0488 | 40 | 0.3 | 0.0833 | 1.3100 | 1.3101 |
| 0.0488 | 40 | 0.3 | 0.3333 | 2.4817 | 2.4841 |
| 0.0488 | 40 | 0.3 | 0.5833 | 3.1733 | 3.1718 |
| 0.0488 | 45 | 0.3 | 0.0833 | 5.0599 | 5.0599 |
| 0.0488 | 45 | 0.3 | 0.3333 | 5.7012 | 5.7011 |
| 0.0488 | 45 | 0.3 | 0.5833 | 6.2365 | 6.2365 |
| 0.0488 | 35 | 0.4 | 0.0833 | 0.2466 | 0.2466 |
| 0.0488 | 35 | 0.4 | 0.3333 | 1.3450 | 1.3452 |
| 0.0488 | 35 | 0.4 | 0.5833 | 2.1568 | 2.1543 |
| 0.0488 | 40 | 0.4 | 0.0833 | 1.7679 | 1.7682 |
| 0.0488 | 40 | 0.4 | 0.3333 | 3.3632 | 3.3888 |
| 0.0488 | 40 | 0.4 | 0.5833 | 4.3556 | 4.3556 |
| 0.0488 | 45 | 0.4 | 0.0833 | 5.2855 | 5.2858 |
| 0.0488 | 45 | 0.4 | 0.3333 | 6.5093 | 6.5093 |
| 0.0488 | 45 | 0.4 | 0.5833 | 7.3831 | 7.3813 |

Table 4.10 American put option values from Geske and Johnson (1984) versus values from the C++ implementation. The initial stock price is $40.

```cpp
double GeskeJohnsonAmericanPut::
    option(double maturity,
           double strike,
           const TermStructure& ts,
           int number_of_terms);
```

where \(\overline{n} = \text{number\_of\_terms}\). Table 4.10 replicates the results given in Table I of Geske and Johnson (1984), which uses \(\overline{n} = 4\). The slight differences to Geske and Johnson's numbers are due to inaccuracy in the numerical integration.42 For low volatility and very short times to maturity, the numerical integration of in particular the four-dimensional normal distribution becomes too inaccurate for Richardson extrapolation to yield a reasonable value. In the function GeskeJohnsonAmericanPut::option(), this is fixed by discarding any $P_4(X(T_0), T_0, T) < P_1(X(T_0), T_0, T)$ (i.e. any Bermudan option prices lower than the European option price) and conducting the Richardson extrapolation with a smaller number of terms.

42 When evaluating the CDF, Geske and Johnson (1984) make use of the special structure of the covariance matrix of the multivariate normal distribution, which results in the case where the volatility of the underlying asset is assumed to be constant. The implementation presented here allows for the more general case of time-varying volatility, so this special structure cannot be assumed.

## Finite difference methods for partial differential equations

Option pricing problems can typically be represented as a partial differential equation (PDE) subject to boundary conditions, see for example the Black/Scholes PDE in Section 4.2.1 or the option pricing PDE in the presence of stochastic volatility in Section 6.3. The idea behind finite difference methods is to approximate the partial derivatives in the PDE by a difference quotient, e.g.

\[
\partial_1 C(t, S(t)) \approx \frac{C(t + \Delta t, S(t)) - C(t, S(t))}{\Delta t} \quad (5.1)
\]

\[
\partial_2 C(t, S(t)) \approx \frac{C(t, S(t) + \Delta S) - C(t, S(t))}{\Delta S} \quad (5.2)
\]

Thus the PDE is discretised in both the time and the space dimension and the resulting solution converges to the continuous (true) solution as the discretisation grid is made finer and finer. Potentially there may be more than one space dimension, for example under stochastic volatility. However, finite difference schemes suffer from the “curse of dimensionality” in the sense that computational effort grows exponentially as the number of space dimensions is increased. For this reason Monte Carlo simulation is typically the method of choice for problems involving more than two space dimensions.

This chapter serves as an introduction to finite difference methods and their object-oriented implementation, and thus focuses on the three most common one-dimensional schemes, explicit, implicit and Crank/Nicolson.

### 5.1 The object-oriented interface

The interface and usage of classes representing finite difference schemes are identical to those of the general lattice model described in Section 3.3. That is, the member function `apply::payoff(i,f)` is used to apply the payoff function `f` (represented as a `boost::function` object taking a double argument and returning a `double`) to the underlying asset in each grid node in period `i`, typically the expiry of the option. As in the binomial model, the payoff is then “rolled back” from the `i`-th period to period 0 (“today”) using the member function `rollback()`, and the time zero option value can be read using the member function `result()`. The implementation of the finite difference methods is such that calculation of the option price also generates output (see below), which makes it easy to determine the option delta and gamma,

```cpp
// underlying asset
BlackScholesAsset stock(&vol,S);
/* closed-form price, with
   mat - time to maturity
   K - strike
   r - interest rate */
double FCall = stock.option(mat,K,r);
cout << "Time line refinement: " << N << endl;
cout << "NState space refinement: " << Nj << endl;
FiniteDifference fd(stock,r,mat,N,Nj);
Payoff call(K);
boost::function<double (double)> f;
f = boost::bind(std::mem_fn(&AmericanPayoff::operator()),&call,_1);
fd.apply_payoff(N-1,f);
fd.rollback(N-1,0);
cout << "FD call: " << fd.result() << endl;
cout << "FD difference to closed form: "
<< CFCall - fd.result() << endl;
cout << "FD call delta: " << fd.delta();
cout << " FD call gamma: " << fd.gamma() << endl;
```

Listing 5.1: Pricing a European call option using explicit finite differences in the Black/Scholes model

```cpp
Payoff put(K,-1);
EarlyExercise amput(put);
boost::function<double (double,double)> g;
g = boost::bind(std::mem_fn(&EarlyExercise::operator()),
    amput,_1,_2);
fd.apply_payoff(N-1,f);
fd.rollback(N-1,0,g);
double fdamput = fd.result();
cout << "FD American put: " << fdamput << endl;
cout << "FD American put delta: " << fd.delta()
<< " \nFD American put gamma: " << fd.gamma() << endl;
```

Listing 5.2: Pricing an American put option using explicit finite differences in the Black/Scholes model — variables not explicitly given are the same as in Listing 5.1.

therefore the finite difference scheme classes provide the additional member functions delta() and gamma() to access these values. Listing 5.1 and 5.2 give the code necessary to price, respectively, European and American options using the FiniteDifference class. As in the classes implementing binomial lattice models, the member function rollback() is
