[subsection 5.1.3 (5.1.2)] must be used. The C-discriminant is obtained by eliminating C between (5.59b) ≡ (5.60a) and (5.60b):

```
0 = f(x, y, C) = (y - C)^3 - x^2: \quad 0 = \frac{\partial f}{\partial C} = 3(y - C)^2, \quad y = C, \quad x^2 = 0,
(5.60a-d)
```

leading (5.60c) to (5.60d) that shows that the y-axis is a double root. The p-discriminant is obtained by eliminating p between (5.58a) ≡ (5.61a) and (5.61b):

```
0 = f(x, y, p) = p^3 x - \frac{8}{27}: \quad 0 = \frac{\partial F}{\partial p} = 3 p^2 x, \quad \frac{8}{9 p} = 0, \quad p = \infty, \quad x = 0,
(5.61a-e)
```

leading to (5.61c), showing that the slope is infinite (5.61d) on the y-axis (5.61e). Thus the special line (5.60d) ≡ (5.61e) is the vertical axis to which all integral curves are tangent because they have infinite slope there (5.99b) ≡ (5.61d). The special line is a cusp-locus (Figure 5.15) to which the integral curves are tangent (Figure 5.8). It is not an envelope (Figures 5.1 and 5.4) because there are integral curves on both sides (Figure 5.15). Considering the sub-set of integral curves on the first and fourth x > 0 (second and third x < 0) quadrants the special line becomes an envelope.

# 5.4.4 Equation of Degree N Solvable for the Slope

Having considered the first-order differential equation (5.1a, b), in the cases when it is solvable for the dependent y in (5.45a, b) and dependent x in (5.47a, b) variables, the third case is solvable for the slope y' = p; thus considered next (5.62a) the (standard ClIII) first-order differential equation of degree M in the slope:

```
0 = \sum_{m=0}^M p^m A_m(x, y) = A_0(x, y) + y' A_1(x, y) + y'^2 A_2(x, y) + ... + y'^M A_M(x, y),
(5.62a, b)
```

that is a polynomial of degree M in p = y' that can be factorized.

```
0 = A_M(x, y) \prod_{m=1}^M [p - a_m(x, y)]
= A_M(x, y) [\frac{dy}{dx} - a_1(x, y)] [\frac{dy}{dx} - a_2(x, y)] ... [\frac{dy}{dx} - a_m(x, y)].
(5.62c, d)
```