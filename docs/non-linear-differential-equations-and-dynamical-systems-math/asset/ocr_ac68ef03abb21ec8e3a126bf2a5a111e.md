and hence is a constant \( u = C \); any value may be chosen for the constant, such as zero (3.162c), so that the general integral (3.161) of (3.158) is by (3.163):

```
\(\Phi(x, y) = x e^y \log y = C; \qquad (3.163)\)
```

it can be checked that the differential of (3.163) is (3.158). Three other exact differentials are considered in the EXAMPLE 10.8.

# 3.8.3 Transformation between Exact and Inexact Differentials

The solution of a differential (3.145b) is unchanged when multiplying by an arbitrary function \(\lambda(x, y)\); this multiplication may change an exact differential into an inexact differential, since if \((X, Y)\) satisfy the integrability condition (3.148c), then generally \((\lambda X, \lambda Y)\) do not; the reverse is always possible, that is, if \((X, Y)\) do not meet the integrability condition (3.148c), a function \(\lambda\) can be found so that \((\lambda X, \lambda Y)\) do. This function is called an **integrating factor** and before addressing its general properties (subsections 3.8.4–3.8.5) and giving examples (subsections 3.8.6–3.8.11), the two preceding exact differentials (3.154a, b) and (3.158, 3.163) are reconsidered. The exact differential (3.154a) [(3.158)] in two variables is equivalent to the first-order differential equation (3.164a) [(3.165a)]:

```
\(y' = - \frac{2xy^3}{3x^3 y^2} = - \frac{2y}{3x}, \qquad (3.164a, b)\)
```

```
\(y' = - \frac{e^x (1+x) y \log y}{x e^x (1+\log y)} = - \left(1 + \frac{1}{x}\right) \frac{y \log y}{1 + \log y}, \qquad (3.165a, b)\)
```

that may be simplified to (3.164b) [(3.165b)]. The latter lead to the differentials (3.166a) [(3.167a)]:

```
\(2y \, dx + 3x \, dy = 0: \quad \frac{\partial Y}{\partial x} = 3 \neq 2 = \frac{\partial X}{\partial y}, \qquad (3.166a, b)\)
```

```
\(\left(1 + \frac{1}{x}\right) y \log y \, dx + (1 + \log y) \, dy = 0: \quad \frac{\partial Y}{\partial x} = 0 \neq \left(1 + \frac{1}{x}\right) (1 + \log y) = \frac{\partial X}{\partial y}, \qquad (3.167a, b)\)
```

that are no longer exact (3.166b) [(3.167b)] because they do not satisfy the integrability condition (3.148c); thus, simplifying an exact differential form by dividing out by a common factor may render it inexact.