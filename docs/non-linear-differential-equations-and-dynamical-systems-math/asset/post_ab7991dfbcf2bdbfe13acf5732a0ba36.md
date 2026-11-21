
quadratures (3.20a; 3.31a). If a particular integral is known (3.55a), the general integral satisfies the linear unforced equation (3.55b) ≡ (3.19a):

```
y'_1 = Py_1 + Q: \quad y' - y'_1 = P(y - y_1), \quad y(x) = y_1(x) + C_1 X(x), \quad (3.55a-c)
```

and hence (3.20b, a) can be obtained by one quadrature (3.55c). If a second linearly independent particular integral is known (3.56a), then from (3.55c) it follows (3.56b):

```
y'_2 = Py_2 + Q: \quad y(x) - y_2(x) = C_2 X(x), \quad (3.56a, b)
```

that: (i) three solutions of a linear first-order differential equation (3.27, 3.55a; 3.56a) have a constant three-point cross-ratio (3.57a):

```
\frac{y(x) - y_1(x)}{y(x) - y_2(x)} = C_3 \equiv C \Leftrightarrow y(x) = \frac{y_1(x) - C y_2(x)}{1 - C}, \quad (3.57a, b)
```

(ii) If two particular integrals of a linear first-order differential equation are known (3.55a; 3.56a) the general integral can be obtained without any quadrature (3.57b). As shown in the Table 3.1 for the linear forced first-order differential equation, the sum of (i) the number of known linearly independent particular integrals p and (ii) the number of quadratures in the general integral q is always 2 = p + q, because adding one unit to (i) subtracts one unit to (ii). Although the general integral of the Riccati equation is not known, it can be shown (subsections 3.5.2-3.5.4) that if p = 1, 2, 3 distinct particular integrals are known, the general integral can be obtained with q = 3 - p = 2, 1, 0 quadratures so that the sum is p + q = 3 as indicated in the Table 3.1.

### 3.5.2 Solution by Two Quadratures if One Particular Integral Is Known

A famous first-order non-linear differential equation for which no general solution is known is the Riccati (1724) – D’Alembert (1763) equation:

```
y' = R(x)y^2 + P(x)y + Q(x). \quad (3.58)
```

For R = 0 it reduces to the forced linear differential equation (3.27), whose complete integral is (3.20a; 3.31a, b); for Q = 0 it is a particular quadratic case (3.44a, b) of Bernoulli’s equation (3.38); hence also solvable (3.44c–e). In the case P = 0, the general solution is not known; for example, the equation \(y' = y^2 + x^2\) has no elementary solution. The general integral y of the Riccati equation (3.58) can be determined if at least one particular integral y_1 is known (3.59a):

```
Q + Py_1 + Ry_1^2 - y'_1 = 0; \quad y = y_1 + \frac{1}{v}, \quad (3.59a, b)
```

changing the dependent variable (3.59b) into (3.58) leads to (3.60a):

```
0 = Q + Py_1 + \frac{P}{v} + Ry_1^2 + \frac{2Ry_1}{v} + \frac{R}{v^2} - y_1' + \frac{v'}{v^2} = \frac{P + 2Ry_1}{v} + \frac{R + v'}{v^2}, \quad (3.60a, b)
```

bearing in mind (3.59a). From (3.60a) it follows that \(v\) satisfies a linear first-order differential equation (3.60b) \(\equiv\) (3.61):

```
v' = -(P + 2Ry_1)v - R. \quad (3.61)
```

The solution of (3.61) \(\equiv\) (3.27) involves the substitutions:

```
y, P, Q \rightarrow v, -P - 2Ry_1, -R. \quad (3.62a-c)
```

From (3.20a; 3.31a, b) it follows that:

```
Z(x) \equiv \frac{1}{X(x)} = \exp \left[ \int^x \left[ P(\xi) + 2R(\xi)y_1(\xi) \right] d\xi \right], \quad (3.63a, b)
```

```
Y(x) = -\int^x \frac{R(\xi)}{X(\xi)} d\xi = -\int^x R(\xi)Z(\xi)d\xi. \quad (3.63c, d)
```

Substitution of (3.63a) in (3.31b) specifies (3.64a):

```
v(x) = \frac{C + Y(x)}{Z(x)}, \quad y(x) = y_1(x) + \frac{Z(x)}{C + Y(x)}, \quad (3.64a, b)
```

and hence (3.59b) is the general integral (3.64b) of the Riccati equation (3.58). It has been shown that if a particular integral (3.59a) of the Riccati equation (3.58) is known (standard LV), the general integral (3.64b) is specified by two quadratures (3.63b, d).

As an example, consider the Riccati differential equation (3.65a):

```
y' = (1-xy)f(x) - y^2: \quad y_1(x) = \frac{1}{x}, \quad (3.65a, b)
```

that has a particular integral (3.65b). The non-linear first-order differential equation (3.65a) is of the Riccati type with coefficients:

```
Q(x) = f(x), \quad P(x) = -xf(x), \quad R(x) = -1, \quad (3.66a-c)
```

that lead to (3.63b, d) the quadratures:

```
Z(x) = \exp\left\{-\int^x \left[\xi f(\xi) + \frac{2}{\xi} \right] d\xi \right\} = \exp\left\{-\int^x \xi f(\xi) d\xi \right\} \exp(-2\log x) = \frac{F(x)}{x^2}, \quad (3.67a)
```

```
F(x) \equiv \exp\left[-\int^x \xi f(\xi) d\xi \right], \quad Y(x) = \int^x \frac{F(\xi)}{\xi^2} d\xi, \quad (3.67b, c)
```

Substitution of (3.65b; 3.67a, c) in (3.64b) leads to:

```
y(x) = \frac{1}{x} + \frac{x^2 F(x)}{C + Y(x)}, \quad (3.68)
```

as the general integral (3.68; 3.67b, c) of the Riccati differential equation (3.65a) where f(x) is an arbitrary function.

A particular example (3.69a) of the Riccati differential equation (3.65a) is (3.69b):

```
f(x) = \frac{1}{x^2}; \quad y' = \frac{1}{x^3} - \frac{y}{x^2} - y^2. \quad (3.69a, b)
```

Substitution of (3.69a) evaluates the integrals (3.67b, c):

```
F(x) = \exp\left(-\int^x \frac{d\xi}{\xi^2}\right) = \exp\left(\frac{1}{x}\right), \quad (3.70a)
```

```
Y(x) = \int^x \exp\left(\frac{1}{\xi}\right) \frac{d\xi}{\xi^2} = -\int^x \exp\left(\frac{1}{\xi}\right) d\left(\frac{1}{\xi}\right) = -\exp\left(\frac{1}{x}\right). \quad (3.70b)
```

Substitution of (3.70a, b) in (3.68) leads to:

```
y(x) = \frac{1}{x} + \frac{x^2 \exp(1/x)}{C - \exp(1/x)} = \frac{1}{x} + \frac{1}{x^2} \frac{1}{C \exp(-1/x) - 1}, \quad (3.71)
```

as the general integral (3.71) of the Riccati differential equation (3.69b). The boundary condition (3.72a) implies (3.72b):

```
0 = y(1) = 1 + \frac{1}{C/e - 1}; \quad C = 0, \quad y(x) = -\frac{1}{x} - \frac{1}{x^2}, \quad (3.72a-c)
```

and leads to the unique solution (3.72c).

### 3.5.3 Solution by One Quadrature if Two Particular Integrals Are Known

If a second linearly independent particular integral \(y_2\) of the Riccati differential equation (3.73a), one quadrature can be dispensed with (standard LVI). Knowledge of two particular integrals (3.59a; 3.73a) specifies (3.59b) \(\equiv\) (3.73b), a function \(v_1\) satisfying (3.61) \(\equiv\) (3.73c):

```
Q + Py_2 + Ry_2^2 - y_2' = 0: \quad y_2 - y_1 = \frac{1}{v_1}, \quad 0 = R + (P + 2y_1R)v_1 + v_1'. \quad (3.73a-c)
```

The general integral of the Riccati equation (3.58) is sought in the form (3.74a):

```
y = y_1 + \frac{1}{v_1u}, \quad v = v_1u, \quad (3.74a, b)
```

that is equivalent by (3.59b) to (3.74b). Substituting (3.74b) into (3.61) and using (3.73c) leads to:

```
0 = R + \{(P + 2y_1R)v_1 + v_1'\}u + v_1u' = R(1 - u) + v_1u'. \quad (3.74c)
```

The latter, (3.74c), is a separable (3.11b) differential equation (3.75a):

```
\frac{du}{u-1} = \frac{R}{v_1}dx, \quad \log[u(x) - 1] = \log C + \int^x \frac{R(\xi)}{v_1(\xi)}d\xi, \quad (3.75a, b)
```

```
u(x) - 1 = C \exp\{\int^x \frac{R(\xi)}{v_1(\xi)}d\xi\} \equiv CS(x); \quad (3.75c)
```

in (3.75c) the following function (3.73b) appears:

```
S(x) \equiv \exp\{\int^x R(\xi)[y_2(\xi) - y_1(\xi)]d\xi\}, \quad (3.76)
```

using (3.73b). Substitution of (3.75c) and (3.73b) in (3.74a) gives:

```
y(x) = y_1(x) + \frac{y_2(x) - y_1(x)}{1 + CS(x)}, \quad (3.77)
```

as the general integral of Riccati's equation. Thus, if two particular integrals (3.59a; 3.73a) of the (standard LVI) Riccati equation (3.58) are known, the general integral can be obtained (3.77) by one quadrature (3.76).

As an example, consider (3.78b) as the particular case (3.78a) of the Riccati differential equation (3.65a):

```
f(x) = \frac{1+x^2}{1-x^2} : \quad (y' + y^2)(1-x^2) = (1-xy)(1+x^2). \quad (3.78a, b)
```

Besides (3.65b) another particular integral is (3.79a), leading by (3.66c; 3.76) to (3.79b):

```
y_2(x) = x: \quad S(x) = \exp \left\{ \int^x \left( \frac{1}{\xi} - \xi \right) d\xi \right\} = x \exp \left( - \frac{x^2}{2} \right). \quad (3.79a, b)
```

Substitution of (3.65b; 3.79a, b) in (3.77) specifies:

```
y(x) = \frac{1}{x} + \frac{x^2 - 1}{x + Cx^2 \exp(-x^2/2)}, \quad (3.80)
```

as the general integral (3.80) of the Riccati differential equation (3.78b).

### 3.5.4 Four-Point Cross-Ratio for the Riccati Equation

The preceding results (subsections 3.5.2–3.5.3) suggest that the more particular integrals of the Riccati differential equation are known, the less quadratures are needed to find the general integral (Table 3.1); it might be extrapolated that if three particular integrals of the Riccati differential equation are known, then (standard LVII) the general integral can be found without quadratures. This is proved considering a third linearly independent particular integral (3.81a) of the Riccati equation, besides (3.59a; 3.73a):

```
0 = Q + Py_3 + Ry_3^2 - y'_3; \quad y_3 - y_1 = \frac{1}{v_2}. \quad (3.81a, b)
```

In addition to the function $v_1$, defined by (3.73b), the function $v_2$, defined by (3.81b) also satisfies a linear differential equation (3.61) \(\equiv\) (3.73c). Thus, as in (3.57a) the functions $(v, v_1, v_2)$ in (3.59b; 3.73b; 3.81b) have a constant three-point cross-ratio (3.82):

```
C = \frac{v-v_1}{v-v_2} = \frac{1}{y-y_1} \frac{y_2-y_1}{y_2-y} = \frac{(y-y_1)(y_3-y_1)}{y_3-y}. \quad (3.82)
```
