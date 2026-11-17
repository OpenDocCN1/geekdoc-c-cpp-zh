
### 5.4.3 Equation Solvable for the Dependent Variable and Its Special Integral

As an example of equation of the type (5.47a, b) solvable for the independent variable consider (5.58a):

\(\frac{8}{27x} = p^3 \equiv \left(\frac{dy}{dx}\right)^3, \quad dy = \frac{2}{3} x^{-\frac{1}{3}} dx = d\left(x^{\frac{2}{3}}\right),\) (5.58a, b)

that is separable (5.58b); it has general integral (5.59a) that is a cubic in the arbitrary constant of integration C in (5.59b).

\(y = C + x^{2/3}: \quad x^2 = (y - C)^3, \quad \frac{dy}{dx} = \frac{2}{3} \frac{x}{(y - C)^2} = \frac{2}{3x^{1/3}} = \frac{2}{3} x^{-1/3},\) \(y(0) = C, \quad y'(0) = \infty.\) (5.59a-e)

and slope (5.59c). The integral curves (5.59b) are a family of semi-cubical parabolas (Figure 5.15), with cusps at (5.59d) along the y-axis, to which they are tangent (5.59e). Thus the y-axis is a line of special points that is not an envelope; yet, exceptionally, it is a solution \(\infty = \infty\) of the differential equation (5.58a), because the integral curves happen to be tangent to the special line at the special points. The differential equation (5.58a) [general integral (5.59b)] is a cubic of the slope (arbitrary constant) and thus the particular quadratic case in the subsection 5.2.1 does not apply, and the p(C)-discriminant

![](img/04d3e1c1ff59f4b3da2fbddfb62f9081_54_0.png)

FIGURE 5.15 The family of cubics (5.59b) that has cusps along the y-axis with vertical tangent \(-\infty(+\infty)\) on the right (left) side of the positive (negative) real axis, has the y-axis \(x=0\) as envelope that is a special integral of the differential equation (5.58a).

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

### 5.4.4 Equation of Degree N Solvable for the Slope

Having considered the first-order differential equation (5.1a, b), in the cases when it is solvable for the dependent y in (5.45a, b) and dependent x in (5.47a, b) variables, the third case is solvable for the slope y' = p; thus considered next (5.62a) the (standard CIII) first-order differential equation of degree M in the slope:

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

The differential equation (5.62a) ≡ (5.62b) is satisfied when any of the factors in (5.62c) ≡ (5.62d) vanishes, leading to M first-order differential equations of the first degree (5.63a) with general integrals (5.63b).

```
$$\frac{dy}{dx} = a_m(x, y) \Leftrightarrow f_m(x, y) = C; \qquad 0 = \prod_{n=0}^N \{f_n(x, y) - C\}, \quad (5.63a-c)$$
```

any of the equalities (5.63b) is a solution of both the first-order differential equations of degree one (5.63a) and degree M in (5.62a-d). Thus the general integral of (5.62a-d) is their product (5.63c); that is, the differential equation (standard CIII) of first-order and degree M in the slope (5.62a,b) has general integral (5.63c) formed by the product of the factors (5.63b) that are solutions of (5.62c, d) ≡ (5.63a), all with the same arbitrary constant of integration C. It would appear that a different constant of integration Cm could be used in each factor in (5.63b); however, (5.63a) is satisfied if one of the factors vanishes, and since the constant Cm is arbitrary, it can be designated by C in all factors. This agrees with the known property (subsection 1.1.3) that the general integral (5.1c) of a first-order differential equation (5.1b) involves one constant of integration.

As an example, consider the first-order differential equation of degree two (5.64a):

```
$$0 = p^2 + \left(y - \frac{1}{x}\right)p - \frac{y}{x} = \left(p + y\right)\left(p - \frac{1}{x}\right); \quad (5.64a, b)$$
```

the two factors in (5.64b) correspond to the differential equations of first degree (5.65a) [(5.65b)]:

```
$$y' = -y, \frac{1}{x}; \qquad y(x;C) = Ce^{-x}, \quad C + \log x, \quad (5.65a-d)$$
```

whose general integrals respectively (5.65c) [(5.65d)]. Thus:

```
$$(y - Ce^{-x})(y - \log x - C) = 0, \quad (5.66)$$
```

is the general integral of the differential equation (5.64a).

## 5.5 Dual Differentials and Thermodynamics

A variety of methods of solving a number of types of first-order differential equations has been presented as concerns the general (special) integrals [chapter 3 (sections 5.1-5.4)]. As a final method it is shown that to each equation is associated a dual form (subsection 5.5.2), and that if the latter can be solved, the former is solvable too (subsection 5.5.3). The dual and original differential equations are related by the Legendre transformation that interchanges the variable and the corresponding coefficients in an inexact differential (subsection 5.5.1).

The most important application of dual differentials is in thermodynamics (subsections 5.5.4–5.5.15). It can be illustrated for a simple thermodynamic system performing work (subsection 5.5.4) and exchanging heat (subsection 5.5.5). The simple thermodynamic system is specified by two extensive variables, namely the specific volume (entropy) that can be replaced by (subsection 5.5.6) the dual intensive variables, namely pressure (temperature); the latter specify mechanical (thermal) equilibrium (subsection 5.5.7). The four possible pairs of thermodynamic variables chosen between specific volume and pressure (entropy and temperature) lead (subsection 5.5.9) to four alternative and equivalent functions of state (subsection 5.5.8), namely the internal energy, enthalpy, free energy, and free enthalpy.

The function of state can be chosen so as to provide the simplest description of a particular thermodynamic process, for example: equi-volumlar, adiabatic, isobaric, and isothermal (subsections 5.5.10–5.5.11) respectively for constant volume, entropy, pressure, or temperature. The heat exchanges are specified by the specific heats at constant volume and pressure (subsection 5.5.12); their ratio describes an adiabatic process (subsection 5.5.13); that is, without heat exchanges. The derivatives of the functions of state specify the thermodynamic coefficients (subsection 5.5.14) like the adiabatic sound speed and non-adiabatic coefficient (subsection 5.5.15).

The thermodynamic functions of state imply the existence of an equation of state relating any three thermodynamic variables, for example (subsection 5.5.14) the pressure as a function of the specific volume (or its inverse the mass density), plus another variable like entropy or temperature. The equation of state depends on the substance, and is particularly simple for a perfect (ideal) gas [subsection(s) 5.5.16–5.5.19 (5.5.18–5.5.25)] corresponding to non-interacting molecules (subsection 5.5.16) [without internal degrees-of-freedom (subsection 5.5.12)]. The perfect gas is specified by [subsection 5.5.17 (5.5.18)] the internal energy (equation of state), that lead to specific heats and adiabatic exponent dependent on temperature (subsection 5.5.19). These are constant for an ideal gas (subsection 5.5.18) simplifying: (i) the adiabatic relations (subsection 5.5.19); (ii) the entropy (subsection 5.5.20); (iii) the adiabatic exponent (subsections 5.5.21–5.5.23); and (iv) the non-adiabatic exponent and adiabatic and isothermal sound speeds (subsections 5.5.24–5.5.25). The ideal gas is a reasonable approximation to the atmosphere of the earth at low altitudes (subsection 5.5.26).
