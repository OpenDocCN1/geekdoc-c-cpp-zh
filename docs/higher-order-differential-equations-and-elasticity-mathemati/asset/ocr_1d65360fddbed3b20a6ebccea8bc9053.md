equation (5.220a, b) ≡ (5.221a, b) can be obtained [note 5.5 (5.6)] starting with a transformed equation indicated next. Replacing the dependent variable by the product of two functions (5.222a), the differential equation (5.221b) leads to (5.222b):

```
$y = u \cdot v: \quad v(u'' + Pu' + Qu) + v'(2u' + Pu) + v''u = F, \quad (5.222a, b)$
```

that will be used: (i) to obtain the complete integral of the forced differential equation from a particular integral of the unforced equation (note 5.4); (ii) to reduce the differential equation to an invariant form omitting the first-order derivative (note 5.5).

# NOTE 5.4: General Integral Derived from a Particular Integral

Assuming that a particular integral of the unforced differential equation (5.220b) is known (5.223a):

```
$y'' + P y'_1 + Q y_1 = 0: \quad y = y_1 v, \quad v'(2y'_1 + P y_1) + v'' y_1 = F, \quad (5.223a-c)$
```

choosing $y_1 \equiv u$ and $y_2 \equiv v$ in (5.222a) leads to (5.223b) to (5.223c). The latter (5.223c) ≡ (5.224a) is a linear differential equation for $v'$ with coefficients (5.224b, c):

```
$v'' = P_1 v' + Q_1: \quad P_1 = -P - 2 \frac{y'_1}{y_1}, \quad Q_1 = \frac{F}{y_1}. \quad (5.224a-c)$
```

The method of integration (3.20a; 3.31a, b) leads to (5.225a-c):

```
$X(x) = \exp \left\{ - \left[ \int P(\xi) + 2 \frac{y'_1}{y_1(\xi)} d\xi \right] \right\} = \frac{1}{[y_1(x)]^2} \exp \left\{ - \int P(\xi) d\xi \right\}, \quad (5.225a)$
```

```
$Y(x) = \int \frac{\dot{F}(\xi)}{y_{t1}(\xi) X(\xi)} \frac{d\xi}{X(\xi)} = \int \dot{f}(y) y_{t1}(\xi) \exp \left\{ \int P(\eta) d\eta \right\} d\xi, \quad (5.225b)$
```

```
$v(x) = C_1 + \int v'(\xi) d\xi = C_1 + \int X(\xi) [C_2 + Y(\xi)] d\xi = \frac{y(x)}{y_1(x)}; \quad (5.225c)$
```

from (5.225d) follows the general (compete) integral of the unforced (forced) differential equation (5.221b) with $f = 0 (f \neq 0)$.