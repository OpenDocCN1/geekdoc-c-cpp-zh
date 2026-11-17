As an example of second-order differential equation omitting the independent variable (5.143a) consider (5.145a):

```
\(\frac{y''}{y'} = 2y, \quad \frac{dy'}{dy} = 2y, \quad y' + C_1^2 = y^2, \quad (5.145a-c)\)
```

whose associated first-order equation is (5.145b), leads to a first integral (5.145c), a single quadrature (5.155a):

```
\(x + \frac{C_2}{C_1} = \int \frac{dy}{y'} = \int \frac{dy}{\sqrt{y^2 - C_1^2}} = \frac{1}{C_1} \operatorname{arc\,th} \left( \frac{y}{C_1} \right), \quad (5.146a)\)
```

specifies the general integral:

```
\(y = C_1 \operatorname{th} \left\{ C_1 \left[ x + \frac{C_2}{C_1} \right] \right\} = C_1 \operatorname{th} \left( C_1 x + C_2 \right), \quad (5.146b)\)
```

of the second-order differential equation (5.145a).

# 5.6.3 Both Independent Variable and Slope Missing

If the second-order differential equation (5.136a) \(\equiv\) (5.136b) omits not only the slope (5.143a) \(\equiv\) (5.143b) but also (standard CIX) the independent variable (5.147a) \(\equiv\) (5.147a) \(\equiv\) (5.147b):

```
\(h(y) = y'' = y' \frac{dy'}{dy}, \quad m x = G(x), \quad (5.147a-c)\)
```

it corresponds to one-dimensional motion (5.147c) under a force that depends only on position. The first integral of (5.147b) is (5.148a) that may be solved (5.148b) for \(y'\):

```
\(y'^2 - C_1 = 2 \int h(\xi) d\xi; \quad y' = \left| C_1 + 2 \int h(\xi) d\xi \right|^{1/2} = \frac{dy}{dx}; \quad (5.148a-c)\)
```

a further integration of (5.148c) leads to:

```
\(x + C_2 = \int dx = \int \frac{dy}{y'} = \int \left| C_1 + 2 \int h(\xi) d\xi \right|^{-1/2} d\eta, \quad (5.149)\)
```