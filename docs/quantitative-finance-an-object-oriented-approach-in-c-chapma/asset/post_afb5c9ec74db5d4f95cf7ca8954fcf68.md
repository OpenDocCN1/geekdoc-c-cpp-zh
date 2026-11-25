
in the form (4.52), i.e.

```
V_t = \xi B \mathcal{N}_m(S \overline{H}; S \overline{C} S') \prod_{j=1}^n (Y_{i(j)}(t))^{\alpha_j} \quad (8.72)
```

with modified coefficients

```
\xi = B(t, T) \exp \left\{ \alpha^\top \overline{\mu} + \frac{1}{2} \alpha^\top \overline{\Upsilon} \alpha \right\} \quad \text{scalar}
\overline{H} = \overline{D}^{-1} (\ell + A(\overline{\mu} + \overline{\Upsilon} \alpha)) \quad \text{vector}
\overline{C} = \overline{D}^{-1} (A \overline{\Gamma} A^\top) \overline{D}^{-1} \quad \text{matrix}
```

A and S are matrices and \alpha is a vector as per (4.51), \ell is an m-dimensional vector which remains unchanged as per (4.55), and \overline{D} is an m \times m diagonal matrix given by

```
\overline{D}^2 = \text{diag}(A \overline{\Gamma} A^\top) \quad (8.73)
```

Thus the modifications are restricted to \overline{\Gamma} and \overline{\mu}. These are, respectively, the n \times n covariance matrix of logarithmic asset prices for the n (asset, time) combinations, and the n-dimensional vector entering the expectations of the logarithmic asset prices under the time T_M forward measure. In order to derive \overline{\Gamma} and \overline{\mu} for the chosen building blocks, consider first X_{i(j)}(\overline{T}). We have

```
X_{i(j)}(\overline{T}) = X_{i(j)}(\overline{T}) D_{i(j)}(\overline{T}, \overline{T}) \quad (8.74)
```

Divided by the numeraire B_{\pi(i(j))}(\cdot; \overline{T}), this becomes an exponential martingale under the time \overline{T} forward measure, i.e.

```
\frac{X_{i(j)}(t) D_{i(j)}(t, \overline{T})}{B_{\pi(i(j))}(t, \overline{T})} = \frac{X_{i(j)}(0) D_{i(j)}(0, \overline{T})}{B_{\pi(i(j))}(0, \overline{T})}
\cdot \exp \left\{ \int_0^t \overline{\sigma}_{i(j)}(s) d\overline{W}_{\overline{T}}(s) - \frac{1}{2} \int_0^t \overline{\sigma}_{i(j)}^2(s) ds \right\} \quad (8.75)
```

Here \overline{\sigma}_{i(j)} is the volatility of the quotient on the left hand side of the equation, i.e.

```
\overline{\sigma}_i = \sigma_{X_i} - \sigma^*_{D_i}(s, \overline{T}) + \sigma^*(s, \overline{T}) \quad (8.76)
```

We have

```
\overline{\mu}_j = E_{T_M} [\ln Y_{i(j)}(T_{k(j)})]
= \ln \frac{X_{i(j)}(0) D_{i(j)}(0, \overline{T})}{B(0, \overline{T})} - \frac{1}{2} \int_0^{T_{k(j)}} \overline{\sigma}_{i(j)}^2(s) ds
+ E_{T_M} \left[ \int_0^{T_{k(j)}} \overline{\sigma}_{i(j)}(s) d\overline{W}_{\overline{T}}(s) \right] \quad (8.77)
```

for terminal forward prices, while for zero coupon bonds

```
\overline{P}_j = E_{T_M}[\ln Y_{i(j)}(T_{k(j)})]
= E_{T_M}[\ln B_{\pi(i(j))}(T_{k(j)}, T_{m(j)})]
= \ln \frac{B_{\pi(i(j))}(0, T_{m(j)})}{B_{\pi(i(j))}(0, T_{k(j)})}
- \frac{1}{2} \int_0^{T_{k(j)}} (\sigma^*_{\pi(i(j))}(s, T_{k(j)}) - \sigma^*_{\pi(i(j))}(s, T_{m(j)}))^2 ds
+ E_{T_M} \left[ \int_0^{T_{k(j)}} (\sigma^*_{\pi(i(j))}(s, T_{k(j)}) - \sigma^*_{\pi(i(j))}(s, T_{m(j)})) dW^{\bar{\tau}(\pi(i(j)))}_{T_{k(j)}}(s) \right]
(8.78)
```

where $-\sigma^*_{\pi(\bar{i}(j))}(s, T)$ is the volatility of the zero coupon bond in currency $\bar{\tau}(\bar{i}(j))$, $B_{\pi(\bar{i}(j))}(s, T)$, $W^{\bar{\tau}(\pi(i(j)))}_{T_{k(j)}}$ is a standard Brownian motion under the currency $\bar{\tau}(\bar{i}(j))$, time $T_{k(j)}$ forward measure. By (8.36), we have

```
E_{T_M} \left[ \int_0^{T_{k(j)}} (\sigma^*_{\pi(i(j))}(s, T_{k(j)}) - \sigma^*_{\pi(i(j))}(s, T_{m(j)})) dW^{\bar{\tau}(\pi(i(j)))}_{T_{k(j)}}(s) \right]
= E_{T_M} \left[ \int_0^{T_{k(j)}} (\sigma^*_{\pi(i(j))}(s, T_{k(j)}) - \sigma^*_{\pi(i(j))}(s, T_{m(j)})) dW^{\bar{\tau}(\pi(i(j)))}_{T_M}(s) \right]
+ \int_0^{T_{k(j)}} (\sigma^*_{\pi(i(j))}(s, T_{k(j)}) - \sigma^*_{\pi(i(j))}(s, T_{m(j)}))
(\sigma^*_{\pi(i(j))}(s, T_{k(j)}) - \sigma^*_{\pi(i(j))}(s, T_M)) ds
(8.79)
```

If $\bar{\tau}(\bar{i}(j)) = 0$ (i.e. domestic currency), the expectation of the stochastic integral with respect to $W_{T_M}$ is zero. Otherwise, we use (8.62) and (8.63) to change measures one more time:

```
E_{T_M} \left[ \int_0^{T_{k(j)}} (\sigma^*_{\pi(i(j))}(s, T_{k(j)}) - \sigma^*_{\pi(i(j))}(s, T_{m(j)})) dW^{\bar{\tau}(\pi(i(j)))}_{T_M}(s) \right]
= E_{T_M} \left[ \int_0^{T_{k(j)}} (\sigma^*_{\pi(i(j))}(s, T_{k(j)}) - \sigma^*_{\pi(i(j))}(s, T_{m(j)})) dW^{(0)}_{T_M}(s) \right]
+ \int_0^{T_{k(j)}} (\sigma^*_{\pi(i(j))}(s, T_{k(j)}) - \sigma^*_{\pi(i(j))}(s, T_{m(j)}))
(\sigma^*_{\pi(i(j))}(s, T_M) - \sigma_{X_{\pi(i(j))}}(s) - \sigma^0_i(s, T_M)) ds
(8.80)
```

where $\sigma_{X_{\pi(i(j))}}$ is the volatility of the exchange rate between domestic currency and currency $\bar{\tau}(\bar{i}(j))$. Thus $\bar{P}_j$ is given by the logarithm of the initial forward zero coupon bond price in (8.78) and the volatility integrals in (8.78), (8.79) and (8.80). For the matrix $\mathbf{T}$, we have

```
$\mathbf{\Gamma}_{jt} = \text{Cov}[\ln Y_{i(j)}(T_{k(j)}), \ln Y_{i(j)}(T_{k(j)})]$
$= \min_{0} T_{k(j)}, T_{k(j)} \int \sigma_{Y_{i(j)}}(u) \sigma_{Y_{i(j)}}(u) du$ (8.81)
```

If $Y_i$ is a terminal forward price, $\sigma_{Y_i} = \mathbf{\tau}_i$, given by (8.76). Note that when $Y_i$ is the terminal forward price of an asset paying a deterministic dividend yield, $\sigma_{D_i}^T$ in (8.76) will be zero. If $Y_i$ is a zero coupon bond, i.e. as in the above notation

```
$Y_{i(j)}(T_{k(j)}) = B_{\mathbb{F}(t_j)}(T_{k(j)}, T_{m(j)}),$
```

then $\sigma_{Y_{i(j)}}$ is the volatility of the $T_{k(j)}$ forward zero coupon bond price, i.e.

```
$\sigma_{Y_{i(j)}}(s) = \sigma_{\mathbb{F}(j)}^T(s, T_{k(j)}) - \sigma_{\mathbb{F}(j)}^T(s, T_{m(j)})$
```

Thus the M-Binary pricing formula in a multicurrency Gauss/Markov HJM setting is now complete, and we can price a large class of payoffs by simply casting them in M-Binary form using terminal forward assets, terminal forward exchange rates, and zero coupon bonds as building blocks. This is straightforward and best illustrated by way of example. Consider a model with two currencies, domestic and foreign, with a domestic equity asset and a foreign equity asset. In this context we wish to price each of the following options:

- 1. a European call option, expiring at time $T_1$, on a domestic equity asset
- 2. an FX European call option, expiring at time $T_1$
- 3. a European call option, expiring at time $T_1$, on a foreign equity asset
- 4. a European call option, expiring at time $T_1$, on a domestic zero coupon bond maturing at time $T_2$
- 5. a European call option, expiring at time $T_1$, on a foreign zero coupon bond maturing at time $T_2$ (strike paid in foreign currency)
- 6. A European option where the payoff is given by the greater of zero and the price of the foreign equity asset, converted to domestic currency by a fixed exchange rate $X_0$, minus a strike $K$ in domestic currency (this is known as a *quanto option*)
- 7. a European option paying the difference (if positive) of the foreign interest rate with simple compounding over a given future accrual period, and a given strike level. The payoff occurs at the end of the accrual period and is converted to domestic currency at a fixed exchange rate $X_0$ (this is known as a *quanto caplet*).

Firstly, we denote

- $X_1(t)$ is the exchange rate in units of domestic currency per unit of foreign currency, $\sigma_{X_1}(t)$ is its volatility. Thus $Y_1(t)$ is the corresponding terminal forward exchange rate:

```
$Y_1(t) = \frac{X_1(t)\tilde{B}(t, \bar{T})}{B(t, \bar{T})}$
```

- $X_2(t)$ is the domestic equity asset price in units of domestic currency, $\sigma_{X_2}(t)$ is its volatility. Thus $Y_2(t)$ is the corresponding terminal forward price:

```
\( Y_2(t) = \frac{X_2(t)D_{X_3}(t, \overline{T})}{B(t, \overline{T})} \)
```

- $X_3(t)$ is the foreign equity asset price in units of foreign currency, $\sigma_{X_3}(t)$ is its volatility. Thus $Y_3(t)$ is the corresponding terminal forward price:

```
\( Y_3(t) = \frac{X_3(t)D_{X_3}(t, \overline{T})}{B(t, \overline{T})} \)
```

- $Y_4(t)$ is the price of the domestic zero coupon bond maturing in $\overline{T}$, i.e. $Y_4(t) = B(t, \overline{T})$

- $Y_5(t)$ is the price of the foreign zero coupon bond maturing in $\overline{T}$, i.e. $Y_5(t) = \overline{B}(t, \overline{T})$

- $Y_6(t)$ is the price of the domestic zero coupon bond maturing in $T_2$, i.e. $Y_6(t) = B(t, T_2)$

- $Y_7(t)$ is the price of the foreign zero coupon bond maturing in $T_2$, i.e. $Y_7(t) = \overline{B}(t, T_2)$

We can then proceed to express the payoffs in terms of the building blocks as follows.

For the call option on the domestic equity asset, we have (note that $D_{X_3}$ is assumed to be deterministic)

\( [X_2(T_1) - K]^+ = \frac{1}{D_{X_3}(T_1)\overline{T}} \left[ \frac{X_2(T_1)D_{X_3}(T_1, \overline{T})}{B(T_1, \overline{T})} B(T_1, \overline{T}) - D_{X_3}(T_1, \overline{T}) K \right]^+ = \frac{1}{D_{X_3}(T_1, \overline{T})} [Y_2(T_1)Y_4(T_1) - D_{X_3}(T_1, \overline{T}) K ]^+ \) (8.82)

If $T_1 = \overline{T}$, this simplifies to

\( [X_2(T_1) - K]^+ = [Y_2(\overline{T}) - K]^+ \)

For the FX option, we have

\( [X_1(T_1) - K]^+ = \left[ \frac{X_1(T_1)\overline{B}(T_1, \overline{T})}{B(T_1, T)} \frac{B(T_1, \overline{T})}{\overline{B}(T_1, T)} - K \right]^+ = [Y_1(T_1)Y_4(T_1)Y_5^{-1}(T_1) - K]^+ \) (8.83)

If $T_1 = \overline{T}$, this simplifies to

\( [X_1(T_1) - K]^+ = [Y_1(\overline{T}) - K]^+ \)

For the call option on the foreign equity asset, note that the M-Binary formula
