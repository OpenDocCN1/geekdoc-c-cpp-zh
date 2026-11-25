where

```
z_t(t) = \int_0^t \nu_t(u) e^{a u} dW_\beta^{(t)}(u)
\Rightarrow z_t(t) \sim^{\mathbf{P}_t^*} \mathcal{N}\left(0, \int_0^t \nu_t(u)^2 e^{2 a u} du\right)
```

# 8.2.1 Zero coupon bond prices — one-factor case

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
B(t,T) = \mathcal{A}(t,T)e^{-B(t,T)r(t)}
```

with

```
\mathcal{A}(t,T) = \exp \left\{ - \int_t^T \mathcal{A}'(t,u) du \right\}
```

```
\mathcal{B}(t,T) = \int_t^T \mathcal{B}'(t,u) du
```

# 8.2.2 Zero coupon bond prices — multifactor case

Analogously we can define for the multifactor case

```
\mathcal{A}(t,T) = \exp \left\{ - \int_t^T f(0,u) du \right\}
\cdot \exp \left\{ - \int_t^T \sum_{i=1}^d \int_0^t \frac{\nu_i(s)^2}{a_i} e^{-a_i(u-s)}(1 - e^{-a_i(u-s)}) ds du \right\}
= \frac{B(0,T)}{B(0,t)} \exp \left\{ - \int_t^T \sum_{i=1}^d \int_0^t \frac{\nu_i(s)^2}{a_i} e^{-a_i(u-s)}(1 - e^{-a_i(u-s)}) ds du \right\}
```

```
\mathcal{B}_i(t,T) = \int_t^T e^{-a_i u} du = \frac{1}{a_i}(e^{-a_i t} - e^{-a_i T})
```

Ie. B(t,T) is a d-dimensional vector with components B_i(t,T) and A(t,T) is a scalar. To make (8.24) more explicit, one would need to make assumptions