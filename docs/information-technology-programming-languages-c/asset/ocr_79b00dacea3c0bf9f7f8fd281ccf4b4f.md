# 29.9.5.15 Hermite polynomials

```
double hermite(unsigned n, double x);
float hermitef(unsigned n, float x);
long double hermitel(unsigned n, long double x);
```

+   1 Effects: These functions compute the Hermite polynomials of their respective arguments n and x.

+   2 Returns:

$H_n(x) = (-1)^n e^{x^2} \frac{d^n}{dx^n} e^{-x^2}$

where $n$ is n and $x$ is x.

+   3 Remarks: The effect of calling each of these functions is implementation-defined if n >= 128.

# 29.9.5.16 Laguerre polynomials

```
double laguerre(unsigned n, double x);
float laguerref(unsigned n, float x);
long double laguerrel(unsigned n, long double x);
```

+   1 Effects: These functions compute the Laguerre polynomials of their respective arguments n and x.

+   2 Returns:

$L_n(x) = \frac{e^x}{n!} \frac{d^n}{dx^n} (x^n e^{-x}), \text{ for } x \ge 0$

where $n$ is n and $x$ is x.

+   3 Remarks: The effect of calling each of these functions is implementation-defined if n >= 128.

# 29.9.5.17 Legendre polynomials

```
double legendre(unsigned l, double x);
float legendref(unsigned l, float x);
long double legendrel(unsigned l, long double x);
```

+   1 Effects: These functions compute the Legendre polynomials of their respective arguments l and x.

+   2 Returns:

$P_l(x) = \frac{1}{2^l l!} \frac{d^l}{dx^l} (x^2 - 1)^l, \text{ for } |x| \le 1$

where $l$ is l and $x$ is x.

+   3 Remarks: The effect of calling each of these functions is implementation-defined if l >= 128.

# 29.9.5.18 Riemann zeta function

```
double riemann_zeta(double x);
float riemann_zetaf(float x);
long double riemann_zetal(long double x);
```

+   1 Effects: These functions compute the Riemann zeta function of their respective arguments x.

+   2 Returns:

$\zeta(x) = \begin{cases} \sum_{k=1}^{\infty} k^{-x}, & \text{for } x > 1 \\ \frac{1}{1-2^{1-x}} \sum_{k=1}^{\infty} (-1)^{k-1} k^{-x}, & \text{for } 0 \le x \le 1 \\ 2^z \pi^{z-1} \sin(\frac{\pi z}{2}) \Gamma(1-z) \zeta(1-x), & \text{for } x < 0 \end{cases}$