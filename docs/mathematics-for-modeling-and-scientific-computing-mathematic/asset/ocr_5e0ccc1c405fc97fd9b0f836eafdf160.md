The stability constant is 1: here, a crucial difference emerges with respect to the stability analysis for the explicit Euler scheme [1.11] whose stability constant depends on the Lipschitz constant of f and the final time.

Finally, in order to describe consistency, we can write

```
\epsilon_n = y(t_{n+1}) - y(t_n) - h f(t_{n+1}, y(t_{n+1}))
= \int_{t_n}^{t_{n+1}} y'(s) \, ds - \int_{t_n}^{t_{n+1}} ds \, y'(t_{n+1}) = - \int_{t_n}^{t_{n+1}} \left( \int_s^{t_{n+1}} y''(\sigma) \, d\sigma \right) \, ds.
```

This makes it possible to bound it from above by, for example,

```
|\epsilon_n| \le \|y''\|_{L^\infty(0,T)} h^2.
```

We can therefore conclude our discussion of the implicit Euler scheme's convergence.

Explicit and implicit Euler schemes are both first-order consistent, stable and therefore convergent. Nevertheless, for certain differential equations, there might be a good reason to prefer the implicit method, which provides more favorable estimations. These phenomena are very subtle and their analysis is delicate.

To this end, we will attempt to quantify the propensity that a numerical solution might have to distance itself from the real solution. Let \( T > 0 \) be a simulation time that is strictly less than the lifetime of the solution \( t \mapsto y(t) \), which we assume to be defined from the initial time \( t_{\text{init}} = 0 \). We can write

```
M = \max \left\{ |y(t)|, \quad 0 \le t \le T \right\}.
```

There is no apparent reason for the approximate solution \( y_n \) to remain in the ball \( B(0, M) \). Also, for a given \( C > 0 \), we seek to know under what conditions the approximate solution remains in \( B(0, M + C) \). In order to perform this study, we assume that \( B(0, M + C) \subset \mathscr{U} \) and denote the Lipschitz constant of \( f \) on \( [0, T] \times \mathscr{U} \) as \( L \) (this is to say that \( |f(t, x) - f(t, y)| \le L|x - y| \) for all \( 0 \le t \le T \) and \( x, y \in \mathscr{U} \)). Recall that

```
y_n = e_n + y(t_n), \quad e_n = y_n - y(t_n)
```

such that \( |y_n| \le M + |e_n| \) and the question comes down to estimating the local error \( e_n \). For the implicit Euler scheme, we have

```
y_{n+1} = y_n + h f(t_{n+1}, y_{n+1}),
```

```
y(t_{n+1}) = y(t_n) + h f(t_{n+1}, y(t_{n+1})) + \epsilon_n
```