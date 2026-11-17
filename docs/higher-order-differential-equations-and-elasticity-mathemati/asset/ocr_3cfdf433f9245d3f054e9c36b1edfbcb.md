coefficients (5.229b–d) ≡ (5.245a) ≡ (5.243a), the standard invariant form (5.242b) can be used (Note 5.9) to: (i) compare two linear second-order differential equations and their solutions.

# NOTE 5.9: Transformation or Equivalence of Differential Equations

As an example of reduction to the invariant form (5.242b), consider the linear second-order differential equation (5.229a) with coefficients (5.229b–d). The change (5.242a) of dependent variable (5.246a) suppresses the first-order derivative in (5.246b):

```
v(x) = y(x)\exp\left(-\frac{x^2}{4}\right): \quad v'' + \left(\frac{1}{2} - \frac{x^2}{4}\right)v = x^5 \exp\left(-\frac{x^2}{4}\right), \quad (5.246a, b)
```

using the invariant (5.243a) and forcing term (5.234b). Next consider the linear second-order differential equation (5.247):

```
z'' + \frac{4}{x}z' + \left(\frac{1}{2} + \frac{2}{x} - \frac{x^2}{4}\right)z = x^{-2} \exp\left(-\frac{x^2}{4}\right), \quad (5.247)
```

that includes the first-order derivative:

```
\{P_2, Q_2, F_2\} = \left\{ \frac{4}{x^5} + \frac{1}{2} + \frac{2}{x} - \frac{x^2}{4}, x^{-2} \exp\left(-\frac{x^2}{4}\right) \right\}. \quad (5.248a-c)
```

It is transformed to the invariant form (5.242b): (i) using (5.242a) the change of dependent variable (5.249a); (ii) leading (5.243a) to the invariant (5.249b); (iii) and (5.242b) to the forcing term (5.249c):

```
v(x) = z(x)\exp\left(-2 \int^* \frac{d\xi}{\xi}\right) = \frac{z(x)}{x^2}, \quad (5.249a)
```

```
I(x) = Q_2(x) - \frac{[P_2(x)]^2}{4} - \frac{P_2'(x)}{2} = \frac{1}{2} - \frac{x^2}{4}, \quad (5.249b)
```

```
G_2(x) = F_2(x) \exp\left(-2 \int^* \frac{d\xi}{\xi}\right) = x^2 F_2(x) = x^5 \exp\left(-\frac{x^2}{4}\right). \quad (5.249c)
```