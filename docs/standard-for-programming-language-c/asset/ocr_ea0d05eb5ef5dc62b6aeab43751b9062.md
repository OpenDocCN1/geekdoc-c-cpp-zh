# 26.9.5.12 Incomplete elliptic integral of the second kind

```
double ellint_2(double k, double phi);
float ellint_2f(float k, float phi);
long double ellint_2l(long double k, long double phi);
```

Effects: These functions compute the incomplete elliptic integral of the second kind of their respective arguments k and phi (phi measured in radians).

Returns:

```
E(k, \phi) = \int_0^\phi \sqrt{1 - k^2 \sin^2 \theta} d\theta, \text{ for } |k| \le 1
```

where k is k and phi is phi.

# 26.9.5.13 Incomplete elliptic integral of the third kind

```
double ellint_3(double k, double nu, double phi);
float ellint_3f(float k, float nu, float phi);
long double ellint_3l(long double k, long double nu, long double phi);
```

Effects: These functions compute the incomplete elliptic integral of the third kind of their respective arguments k, nu, and phi (phi measured in radians).

Returns:

```
\Pi(\nu, k, \phi) = \int_0^\phi \frac{d\theta}{(1 - \nu \sin^2 \theta) \sqrt{1 - k^2 \sin^2 \theta}}, \text{ for } |k| \le 1
```

where nu is nu, k is k, and phi is phi.

# 26.9.5.14 Exponential integral

```
double expint(double x);
float expintf(float x);
long double expintl(long double x);
```

Effects: These functions compute the exponential integral of their respective arguments x.

Returns:

```
Ei(x) = - \int_{-x}^\infty \frac{e^{-t}}{t} dt
```

where x is x.

# 26.9.5.15 Hermite polynomials

```
double hermite(unsigned n, double x);
float hermitef(unsigned n, float x);
long double hermitel(unsigned n, long double x);
```

Effects: These functions compute the Hermite polynomials of their respective arguments n and x.

Returns:

```
H_n(x) = (-1)^n e^{x^2} \frac{d^n}{dx^n} e^{-x^2}
```

where n is n and x is x.

Remarks: The effect of calling each of these functions is implementation-defined if n >= 128.