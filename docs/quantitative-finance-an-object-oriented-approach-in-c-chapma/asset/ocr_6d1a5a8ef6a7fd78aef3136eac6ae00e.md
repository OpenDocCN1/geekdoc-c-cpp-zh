(1991) and Chan, Karolyi, Longstaff and Sanders (1992) must also obey the no-arbitrage conditions of the HJM framework — implicitly, as the forward rate dynamics in these models are not known in closed form. In the present chapter, after introducing the general HJM setup, we will consider closed-form and Monte Carlo pricing of contingent claims in the most tractable subset, the multifactor Gauss/Markov HJM term structure models (of which Vasicek (1977) and Hull and White (1990) are single-factor special cases).

# 8.1 The model framework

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