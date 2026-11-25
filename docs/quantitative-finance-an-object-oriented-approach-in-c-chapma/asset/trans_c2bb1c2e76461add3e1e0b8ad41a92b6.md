

(1991) 和 Chan, Karolyi, Longstaff and Sanders (1992) 也必须遵守 HJM 框架的无套利条件——隐含地，因为这些模型中的远期利率动态没有闭式解。在本章中，在介绍一般 HJM 设置后，我们将考虑最易处理子集（即多因素 Gauss/Markov HJM 期限结构模型，其中 Vasicek (1977) 和 Hull and White (1990) 是单因素特例）中或有索赔的闭式和蒙特卡洛定价。

## 8.1 The model framework

Assumption 8.1 For every given \(T \le T^*\), the dynamics of the instantaneous forward rate \(f(t, T)\) are given by

```
\(f(t, T) = f(0, T) + \int_0^t \alpha(u, T) du + \int_0^t \sigma(u, T) dW(u) \quad \forall t \in [0, T]\) (8.1)
```

Assumption 8.2 For any maturity \(T\), \(\alpha(\cdot, T)\) and \(\sigma(\cdot, T)\) follow adapted processes, such that

```
\(\int_0^T |\alpha(u, T)| du + \int_0^T |\sigma(u, T)|^2 du < \infty \quad \mathbf{P}\text{-}a.s.\) (8.2)
```

Note that \(\sigma(u, T)\) and \(W\) are, in general, vector-valued and \(\sigma(u, T) dW(u)\) is to be interpreted as a sum product.

Since the zero coupon bond price \(B(t, T)\) can be written as

```
\(\begin{aligned} B(t, T) &= \exp \left\{ - \int_t^T f(t, u) du \right\} \\ &= \exp \left\{ - \int_t^T f(0, s) ds - \int_t^T \int_0^t \alpha(u, s) du ds \right. \\ &\quad \left. + \int_t^T \int_0^t \sigma(u, s) dW(u) ds \right\} \\ &= \frac{B(0, T)}{B(0, t)} \exp \left\{ - \int_t^T \int_0^t \alpha(u, s) du ds + \int_t^T \int_0^t \sigma(u, s) dW(u) ds \right\}, \end{aligned}\) (8.3)
```

the resulting bond price dynamics are

```
\(\begin{aligned} dB(t, T) = B(t, T) \bigg( &f(0, t) dt + \int_0^t \alpha(u, t) du dt - \int_0^t \sigma(u, t) dW(u) dt \\ &- \int_t^T \alpha(t, s) ds dt - \int_t^T \sigma(t, s) ds dW(t) + \frac{1}{2} \left( \int_t^T \sigma(t, s) ds \right)^2 dt \bigg) \end{aligned}\)
```

so we can write

```
\(dB(t, T) = B(t, T)(\mu(t, T) dt + b(t, T) dW(t))\) (8.4)
```

where \(\mu\) and \(b\) are given by the following formulae

\(\mu(t, T) = f(t, t) - \alpha^*(t, T) + \frac{1}{2}[\sigma^*(t, T)]^2, \quad b(t, T) = -\sigma^*(t, T) \quad (8.5)\)

and for any \(t \in [0, T]\) we have

\(\alpha^*(t, T) = \int_t^T \alpha(t, u) du \quad , \quad \sigma^*(t, T) = \int_t^T \sigma(t, u) du\)

To derive the forward rate dynamics under the spot martingale measure, i.e. the equivalent martingale measure \(\mathbf{P}_\beta\) associated with the numeraire

\(\beta(t) = \exp \left\{ \int_0^t r(s) ds \right\} \quad (8.6)\)

note that the bond price dynamics must be

\(dB(t, T) = B(t, T)(r(t) dt - \sigma^*(t, T) dW_\beta(t)) \quad (8.7)\)

where \(W_\beta\) is a standard Brownian motion under \(\mathbf{P}_\beta\), and so under this measure

\(\alpha^*(t, T) = \frac{1}{2}[\sigma^*(t, T)]^2 \quad (8.8)\)

Differentiating with respect to \(T\) on either side of (8.8) yields \(\alpha(t, T)\) in terms of \(\sigma(t, \cdot)\), and so the forward rate satisfies

\(df(t, T) = \sigma(t, T)\sigma^*(t, T) dt + \sigma(t, T) dW_\beta(t) \quad (8.9)\)

The continuously compounded short rate is given by

\(r(t) = f(0, t) + \int_0^t \sigma(u, t) \sigma^*(u, t) du + \int_0^t \sigma(u, t) dW_\beta(u) \quad (8.10)\)

## 8.2 Gauss/Markov HJM

The most tractable — in the sense of ease of derivation of closed-form pricing formulas for interest rate derivatives — of the models within the HJM framework is one in which the volatility function \(\sigma(t, T)\) is specified in such a way that \(\sigma(t, T)\) is a deterministic function of process time \(t\) and maturity \(T\), and the model is *Markovian*$^4$ with respect to a limited set of state variables, say just \(r(t)\) in the one-factor case. To achieve the desired properties, set

\(b_i(t, T) = \frac{\nu_i(t)}{a_i} (e^{-a_i(T-t)} - 1) \quad \forall t \le T \le T^* \quad (8.11)\)

$^4$ A stochastic process X has the Markov property (i.e. is *Markovian*) with respect to a probability measure Q if for all \(s \le t \le T^*\) \(E_Q[h(X(t))|\mathcal{F}_s] = E_Q[h(X(t))|X(s)]\) for any (bounded Borel-measurable) function \(h : \mathbf{R} \to \mathbf{R}\) Note that, in general, this is a measure-dependent property.

for each component \( b_i \) of the bond volatility vector \( b \), some constants \( a_i \) and deterministic functions \( \nu_i(t) \).

This results in

```
\sigma_i(t, T) = -\partial_T b_i(t, T)
= \nu_i(t) e^{-a_i(T-t)}
```

for each component of the forward rate volatility function \( \sigma(t, T) \).

In the one-factor case

```
f(t, T) = f(0, T) + \int_0^t \nu(u) e^{-a(T-u)} \frac{\nu(u)}{a} (1 - e^{-a(T-u)}) du
+ \int_0^t \nu(u) e^{-a(T-u)} dW_\beta(u)
```

```
r(t) = f(t, t) = f(0, t) + \int_0^t \nu(u) e^{-a(t-u)} \frac{\nu(u)}{a} (1 - e^{-a(t-u)}) du
+ \int_0^t \nu(u) e^{-a(t-u)} dW_\beta(u)
```

So we can represent the forward rates as functions of the short rate

```
f(t, T) = e^{-a(T-t)} (r(t) - f(0, t)) + f(0, T)
+ \int_0^t \frac{\nu(u)^2}{a} \left( e^{-a(T-u)} (e^{-a(t-u)} - e^{-a(T-u)}) \right) du
```

In the multifactor case, \( W_\beta \) is a vector Brownian motion with \( d \) independent components \( W_\beta^{(i)} \). Then

```
f(t, T) = f(0, T) + \sum_{i=1}^d \int_0^t \frac{\nu_i(u)^2}{a_i} e^{-a_i(T-u)} (1 - e^{-a_i(T-u)}) du
+ \sum_{i=1}^d \int_0^t \nu_i(u) e^{-a_i(T-u)} dW_\beta^{(i)}(u)
```

Thus we need \( d \) state variables, say \( f(0, T_i) \) for \( i = 1, \dots, d \) and for any \( t \le \min_i T_i \) and \( T \ge t \) we can write \( f(t, T) \) as a linear function of the \( f(t, T_i) \). Alternatively, we can write \( f(t, T) \) as a linear combination of \( d \) independent, normally distributed state variables \( z_i(t) \):

```
f(t, T) = f(0, T) + \sum_{i=1}^d \int_0^t \frac{\nu_i(u)^2}{a_i} e^{-a_i(T-u)} (1 - e^{-a_i(T-u)}) du
+ \sum_{i=1}^d e^{-a_i T} z_i(t)
```

where

```
z_i(t) = \int_0^t \nu_i(u) e^{a_i u} dW_\beta^{(i)}(u)
\Rightarrow z_i(t) \sim^{\mathbf{P}_*} \mathcal{N}\left(0, \int_0^t \nu_i(u)^2 e^{2 a_i u} du\right)
```

### 8.2.1 Zero coupon bond prices — one-factor case

By (8.15), we have in the one-factor case

```
f(t,u) = \mathcal{A}'(t,u) + \mathcal{B}'(t,u)r(t)
```

with

```
\mathcal{A}'(t,u) = f(0,u) - e^{-a(u-t)} f(0,t)
+ \int_t^u \frac{\nu(s)^2}{a} \left( e^{-a(u-s)}(e^{a(t-s)} - e^{-a(u-s)}) \right) ds
```

```
\mathcal{B}'(t,u) = e^{-a(u-t)}
```

By (8.3) and (8.19), the zero coupon bond price is thus an exponential-affine function of the short rate:

```
B(t,T) = \mathcal{A}(t,T)e^{-\mathcal{B}(t,T)r(t)}
```

with

```
\mathcal{A}(t,T) = \exp \left\{ - \int_t^T \mathcal{A}'(t,u) du \right\}
```

```
\mathcal{B}(t,T) = \int_t^T \mathcal{B}'(t,u) du
```

### 8.2.2 Zero coupon bond prices — multifactor case

Analogously we can define for the multifactor case

```
\mathcal{A}(t,T) = \exp \left\{ - \int_t^T f(0,u) du \right\}
\cdot \exp \left\{ - \int_t^T \sum_{i=1}^d \int_0^t \frac{\nu_i(s)^2}{a_i} e^{-a_i(u-s)}(1 - e^{-a_i(u-s)}) ds du \right\}
= \frac{B(0,T)}{B(0,t)} \exp \left\{ - \int_t^T \sum_{i=1}^d \int_0^t \frac{\nu_i(s)^2}{a_i} e^{-a_i(u-s)}(1 - e^{-a_i(u-s)}) ds du \right\}
```

```
\mathcal{B}_i(t,T) = \int_t^T e^{-a_i u} du = \frac{1}{a_i}(e^{-a_i t} - e^{-a_i T})
```

i.e. \(B(t,T)\) is a \(d\)-dimensional vector with components \(B_i(t,T)\) and \(\mathcal{A}(t,T)\) is a scalar. To make (8.24) more explicit, one would need to make assumptions about \(\nu_i(s)\), e.g. stepwise constant.

We now have

\(B(t, T) = \mathcal{A}(t, T)e^{-B(t, T) \cdot z(t)}\) (8.26)

where \(z(t)\) is a \(d\)-dimensional random vector with

\(z_i(t) \sim^{\mathbf{P}_*} \mathcal{N}\left(0, \int_0^t \nu_i(u)^2 e^{2 a_i u} du\right)\) (8.27)

## 8.3 Option pricing in the Gaussian HJM framework

Note that the only assumption made in this section (except where explicitly stated otherwise) is that the forward rate volatility function \(\sigma(t, T)\) is deterministic. In particular, the dynamics need not be Markovian in any particular set of factors.

### 8.3.1 Pricing a European call option on a zero coupon bond

The option payoff is

\(\max(0, B(T_0, T_1) - K)\) (8.28)

where \(T_0\) is option expiry and \(T_1\) is the maturity of the underlying bond. The option price at time 0 is given by

\(C = E_\beta \left[ \exp \left\{ - \int_0^{T_0} r(s) ds \right\} B(T_0, T_1) \mathbb{I}_{[B(T_0, T_1) > K]} \right] - E_\beta \left[ \exp \left\{ - \int_0^{T_0} r(s) ds \right\} K \mathbb{I}_{[B(T_0, T_1) > K]} \right]\) (8.29)

We evaluate each of the expectations using a measure change. For the second expectation,

\(E_\beta \left[ \exp \left\{ - \int_0^{T_0} r(s) ds \right\} K \mathbb{I}_{[B(T_0, T_1) > K]} \right] = E_{T_0} \left[ \frac{1}{\beta(T_0)} K \mathbb{I}_{[B(T_0, T_1) > K]} \frac{\beta(T_0) B(0, T_0)}{\beta(0) B(T_0, T_0)} \right] = B(0, T_0) K \mathbf{P}_{T_0} \{ B(T_0, T_1) > K \}\) (8.30)

