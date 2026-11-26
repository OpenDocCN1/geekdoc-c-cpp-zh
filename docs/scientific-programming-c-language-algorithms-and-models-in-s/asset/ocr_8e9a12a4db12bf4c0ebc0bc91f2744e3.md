# 8.3 The Monte Carlo method

The deterministic methods of the previous sections cannot always be applied because the integrand is not always well-approximated by polynomials. Periodic, strongly oscillating functions with discontinuities or asymptotes could create serious problems. To overcome the latter we can use a stochastic method which is less dependent on the choice of points where we want to compute the function to be integrated, namely the Monte Carlo method. Moreover, this method is easily implemented. The corresponding error can be estimated in a statistical way, and can be shown to decrease as \(1/\sqrt{N}\), where \(N\) is the number of points where the integrand has to be evaluated. With the deterministic methods described in the previous sections, the function is evaluated \(N = Mn\) times, with \(M\) equal to the number of intervals in which the integration interval is subdivided and \(n\) the order of the Lagrange polynomial interpolating the integrand. The method is particularly useful to estimate the integrals of complicated functions, and systematic errors due to badly chosen points dividing the interval \([a, b]\) are more under control.

Suppose we want to compute the integral of a function \(f(x)\) between the points \(a\) and \(b\). We randomly chose the points \(x_i, i = 1, ..., N\), which are distributed according to a certain probability distribution \(P(x)\), which, by definition, is positive-definite and such that

```
\(\int_a^b P(x) dx = 1.\) (8.31)
```

We define a new function \(s(x)\) as \(s(x) \equiv f(x)/P(x)\), whose expectation value \(\langle s \rangle_P\) on \(P(x)\) is given, by definition, as,

```
\(\langle s \rangle_P \equiv \int_a^b s(x)P(x) dx = \int_a^b \frac{f(x)}{P(x)}P(x) dx = \int_a^b f(x) dx,\)
```

which is exactly the integral we wanted to compute. The best estimator of the expectation value of a random variable is its average value. Thus, if we extract \(N\) points \(x_i \in [a, b]\) in a random way with the distribution \(P(x)\), we have that

```
\(I \equiv \int_a^b f(x)dx \simeq \frac{1}{N} \sum_{i=1}^N s(x_i).\)
```