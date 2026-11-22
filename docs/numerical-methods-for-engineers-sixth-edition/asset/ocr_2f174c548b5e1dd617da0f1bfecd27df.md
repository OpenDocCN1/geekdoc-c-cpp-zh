This equation can be solved by multiplying both sides by \( dx \) and integrating between limits at \( t \) and \( t+1 \):

```
\(\int_{y_i}^{y_{i+1}} dy = \int_{x_i}^{x_{i+1}} f(x, y) \, dx\)
```

The left side can be integrated and evaluated using the fundamental theorem [recall Eq. (25.21)]:

```
\( y_{i+1} = y_i + \int_{x_i}^{x_{i+1}} f(x, y) \, dx \quad \text{(26.16)}\)
```

Equation (26.16) represents a solution to the ODE if the integral can be evaluated. That is, it provides a means to compute a new value of the dependent variable \( y_{i+1} \) on the basis of a prior value \( y_i \) and the differential equation.

Numerical integration formulas such as those developed in Chap. 21 provide one way to make this evaluation. For example, the trapezoidal rule [Eq. (21.3)] can be used to evaluate the integral, as in

```
\(\int_{x_i}^{x_{i+1}} f(x, y) \, dx = \frac{f(x_i, y_i) + f(x_{i+1}, y_{i+1})}{2} h \quad \text{(26.17)}\)
```

where \( h = x_{i+1} - x_i \) is the step size. Substituting Eq. (26.17) into Eq. (26.16) yields

```
\( y_{i+1} = y_i + \frac{f(x_i, y_i) + f(x_{i+1}, y_{i+1})}{2} h\)
```

which is the corrector equation for the Heun method. Because this equation is based on the trapezoidal rule, the truncation error can be taken directly from Table 21.2,

```
\( E_c = -\frac{1}{12} h^3 y^{(3)}(\xi_c) = -\frac{1}{12} h^3 f''(\xi_c) \quad \text{(26.18)}\)
```

where the subscript \( c \) designates that this is the error of the corrector.

A similar approach can be used to derive the predictor. For this case, the integration limits are from \( i-1 \) to \( i+1 \):

```
\(\int_{y_{i-1}}^{y_{i+1}} dy = \int_{x_{i-1}}^{x_{i+1}} f(x, y) \, dx\)
```

which can be integrated and rearranged to yield

```
\( y_{i+1} = y_{i-1} + \int_{x_{i-1}}^{x_{i+1}} f(x, y) \, dx \quad \text{(26.19)}\)
```

Now, rather than using a closed formula from Table 21.2, the first Newton-Cotes open integration formula (see Table 21.4) can be used to evaluate the integral, as in

```
\(\int_{x_{i-1}}^{x_{i+1}} f(x, y) \, dx = 2h f(x_i, y_i) \quad \text{(26.20)}\)
```

which is called the midpoint method. Substituting Eq. (26.20) into Eq. (26.19) yields

```
\( y_{i+1} = y_{i-1} + 2h f(x_i, y_i)\)
```