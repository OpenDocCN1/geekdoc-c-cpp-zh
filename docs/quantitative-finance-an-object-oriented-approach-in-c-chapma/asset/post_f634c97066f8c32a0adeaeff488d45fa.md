
```cpp
double GaussianHJM::ZCBOption(double T1, ///< Option expiry
double T2, ///< Maturity of the underlying bond
double K, ///< Exercise price
int sign ///< 1 if call (default), -1 if put
) const
{
    double vol = v->FwdBondVol(0.0,T1,T2);
    double B1 = initialTS()->operator()(T1);
    double B2 = initialTS()->operator()(T2);
    double h1 = (log(K/(K+B1)) * 0.5*vol * vol;
    return sign * ( (K+B1)*boost::math::cdf(N,sign*(h1-vol)));
}
```

### Listing 8.4: GaussianHJM::ZCBOption().

zero coupon bond price in (8.39), given by an integral over the forward bond volatility. This is implemented by classes derived from the abstract base class DeterministicAssetVol (representing the Gauss/Markov HJM volatility) in the virtual member function FwdBondVol(). That is to say, the concrete classes derived from the abstract base class DeterministicAssetVol, e.g. ConstVol, ExponentialVol or PiecewiseConstVol, represent the HJM instantaneous forward rate volatility \(\sigma(t, T)\), and implement FwdBondVol() to calculate the integral over the respective forward bond volatility accordingly. By delegating the calculation of volatility integrals to the volatility function objects, the zero coupon bond option pricing formula and all other closed form calculations in the Gauss/Markov HJM model are implemented independently of the specific functional form of the instantaneous forward rate volatility. A similar approach was taken in Chapter 4 (see in particular Section 4.4.1), and now is extended to include zero coupon bond volatilities = \(\sigma^-(t, T)\).

As discussed in Section 8.3, options on coupon bonds can be priced in (almost) closed form in the one- and two-factor versions of the Gauss/Markov HJM model. These two cases are implemented in the member function CBOption(), which throws a std::logic_error if the model has more than two factors. The bond notional is assumed to be $1, and the bond is characterised by a tenor structure Array<double,1> tenor defining the coupon accrual periods, and an Array<double,1> coupon of the associated coupon payments (i.e. accrual periods go from tenor(i) to tenor(i + 1)), and coupon(i) is paid at time tenor(i+1)). In the one-factor case, the coupon bond option can be represented as a sum of zero coupon bond options as per (8.46), each of which is priced by a call to ZCBOption(). In the two-factor case, CBOption() implements the method of Brigo and Mercurio (2001) as reproduced in equations (8.47) to (8.55). As noted in Chapter 2, 10 a swap can be represented in terms of a coupon bond; consequently an option to enter a fixed-for-floating interest rate swap (a swaption) as a receiver (payer) of the fixed leg can be represented

```cpp
double GaussianHJM::FXOption(double X0, /// Initial exchange rate.
 double T1, /// Option expiry.
 double K, /// Strike.
 const GaussianHJM model,
 const deterministicVolatility vol,
 int sign /// Call = 1, put = -1.
 )
{
 double B = initialTS->operator()(T1);
 double fB = model.initialTS->operator()(T1);
 double var = fvol.volProduct(0.0,T1,fvol);
 var += v->bondBondvolProduct(0.0,T1,T1,v->v);
 var += fmodel.v->bondBondvolProduct(0.0,T1,T1,v->fmodel.v);
 var += 2.0 * v->bondvolProduct(0.0,T1,T1,fvol);
 var -= 2.0 * fmodel.v->bondvolProduct(0.0,T1,T1,fvol);
 var += fmodel.v->volProduct(0.0,T1,T1,fmodel.fvol);
 double sd = sqrt(var);
 double h1 = (log(X0*B/K)+0.5*var) / sd;
 return sign * (X0*fB*boost::math::cdf(N,sign*h1)
 - K*B*boost::math::cdf(N,sign*(h1-sd)));
}
```

### Listing 8.5: GaussianHJM::FXOption().

as a call (put) on a coupon bond struck at par. This is implemented in the member function `swaption()`, which calls `CBOption()`.

A *caplet* pays the difference (if positive) between the interest rate with simple compounding \(r_a(T, T+\delta)\) over a given future accrual period \([T, T+\delta]\), and a given strike level \(\kappa\). The payoff occurs at time \(T+\delta\), but the amount is already known at time \(T\). The time \(T+\delta\) payoff is

\(\delta \max(0, r_a(T, T+\delta) - \kappa)\)

Via Definition 2.3 in Chapter 2, this can be expressed in terms of a zero coupon bond price as

\(\delta \max \left( 0, \frac{1}{\delta} \left( \frac{1}{B(T, T+\delta)} - 1 \right) - \kappa \right)\) (8.89)

Discounted to time \(T\), this becomes

\(\max(0, 1 - B(T, T+\delta) - \delta \kappa B(T, T+\delta)) = (1+\delta\kappa) \max \left( 0, \frac{1}{1+\delta\kappa} - B(T, T+\delta) \right)\)

Thus the caplet is equivalent to \((1+\delta\kappa)\) put options on a zero coupon bond maturing at \(T+\delta\), struck at \(1/(1+\delta\kappa)\), where the option expires at time \(T\). The member function `caplet()` implements this through a call to the member function `ZCOption()`.

The FX option formula of Section 8.4.1 is implemented in the member function `FXOption()`. The instance `*this` of `GaussianHJM`, from which this member function is called, is assumed to represent the domestic economy. As can be seen in Listing 8.5, `FXOption()` takes as arguments a reference to an instance of `GaussianHJM` representing the foreign economy, a reference to an instance of (a class derived from) `DeterministicAssetVol` representing the volatility of the exchange rate, and the initial value $X(0)$ of the exchange rate. The bulk of the code in `FXoption()` serves to calculate the integral (collected in the variable `var`) over the volatility of the forward exchange rate. In order to be able to abstract from the specific form of the three volatility functions involved in the pricing formula in Section 8.4.1 ($\sigma_X(u)$, $\tilde{\sigma}_B(u, T)$, $\sigma_B(u, T)$), integrals over the products between these volatility functions are calculated by virtual member functions of `DeterministicAssetVol`. These member functions are

```
DeterministicAssetVol::volproduct()
DeterministicAssetVol::bondvolproduct()
DeterministicAssetVol::bondbondvolproduct()
```

These versions are necessary because an instance of `DeterministicAssetVol` may enter the calculation of the volatility integral directly (e.g. $\sigma_X(u)$), or indirectly via a zero coupon bond volatility, which is itself an integral, i.e.

$$\sigma_B(u, T) = -\sigma^*(u, T) = \int_u^T \sigma(u, s) ds$$

where an instance of `DeterministicAssetVol` represents $\sigma(u, s)$, the HJM volatility of the instantaneous forward rates. Thus, in Listing 8.5, the statement

```
fxvol.volproduct(0.0,T1,fxvol);
```

calculates

$$\int_0^{T_1} \sigma_X^2(u) du$$

The general calling convention for `DeterministicAssetVol::volproduct()` is (if the `DeterministicAssetVol vol1` represents the volatility function $\sigma^{(1)}(u)$ and vol2 the volatility function $\sigma^{(2)}(u)$) that

```
vol1.volproduct(t, \(\Delta t\), vol2);
```

calculates

$$\int_t^{t+\Delta t} \sigma^{(1)}(u)\sigma^{(2)}(u)du$$

If vol1 represents the HJM volatility of instantaneous forward rates, we have

$$\sigma_B^{(1)}(u, T) = -\int_u^T \sigma^{(1)}(u, s)ds$$

and the statement

```
vol1.bondvolproduct(t, \Delta t, t, vol2);
```

calculates

$$\int_t^{t+\Delta t} \sigma_B^{(1)}(u, T)\sigma^{(2)}(u)du$$

If in addition vol2 represents the HJM volatility of foreign instantaneous forward rates, the statement

```
vol1.bondbondvolproduct(t, \Delta T, T_1, T_2, vol2);
```

calculates

$$\int_t^{t+\Delta T} \sigma_B^{(1)}(u, T_1) \sigma_B^{(2)}(u, T_2) du$$

Like the implementation of (8.92), the implementation of (8.93) and (8.94) is a non-trivial task, as it depends on the concrete specification (e.g. ConstVol, ExponentialVol or PiecewiseVol) of not only vol1, but also vol2 (and these may be mixed and matched). Section 4.4.1 of Chapter 4 discussed how for the implementation of volproduct(), the interaction of volatility function objects of different concrete types is handled through the class DeterministicVolMediator. DeterministicVolMediator also handles this interaction for bondvolproduct() and bondbondproduct(). Thus, when a new concrete class derived from DeterministicAssetVol is added to the library, the corresponding functionality for calculating volatility integrals has to be added to DeterministicVolMediator. This is admittedly tedious, but still far less tedious than modifying the volatility integral calculations wherever they are needed — the latter is avoided by encapsulating the volatility integral calculations in the three member functions of the abstract base class DeterministicAssetVol.

Similarly, in order to price a European option on an asset with deterministic volatility and a deterministic term structure of dividend yields (i.e. a BlackScholesAsset) under stochastic interest rates given by a Gauss/Markov HJM model, GaussianHJM::option() calculates the integral over the volatility of the forward asset price using the three member functions of DeterministicAssetVol. (8.92), (8.93) and (8.94).

GaussianHJM also supplies the member function QuantoCaplet(), which prices the payoff of a foreign caplet, converted to domestic currency at a fixed exchange rate X_0. To price the appropriately modified caplet payoff (8.89) by calculating the expectation under the domestic forward measure at the payoff time T + \delta, consider

$$B(0, T + \delta)X_0 \delta E_{T+\delta} \left[ \left[ \frac{1}{\delta} \left( \frac{1}{\tilde{B}(T, T + \delta)} - 1 \right) - \bar{\kappa} \right]^+ \right]
= B(0, T + \delta)X_0 \delta E_{T+\delta} \left[ \left[ \frac{\tilde{B}(0, T)}{\tilde{B}(0, T + \delta)} \right] \right.
\left. \exp \left\{ \int_0^T (\bar{\sigma}_B(u, T) - \bar{\sigma}_B(u, T + \delta)) d\tilde{W}_{T+\delta}(u) \right. \right.
\left. \left. - \frac{1}{2} \int_0^T (\bar{\sigma}_B(u, T) - \bar{\sigma}_B(u, T + \delta))^2 du \right\} - (1 + \delta \bar{\kappa}) \right]^+$$
