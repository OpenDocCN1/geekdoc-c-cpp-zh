Barrier options. For the eight standard continuously monitored barrier options, we shall see that once the price of one has been derived, the remaining seven follow in a straightforward manner. Following Buchen (2001), we start with a down-and-out call. In the Black/Scholes framework, any derivative financial instrument must satisfy the partial differential equation (4.9), with the appropriate boundary and terminal conditions. Taking \(\sigma\) and \(r\) to be constant in the present analysis, we have for the value \(V_{do}\) of the down-and-out option

```
\(\mathcal{L}V_{do}(x,t) = \frac{\partial V_{do}}{\partial t} - rV_{do} + rx \frac{\partial V_{do}}{\partial x} + \frac{1}{2}\sigma^2 x^2 \frac{\partial^2 V_{do}}{\partial x^2} = 0 \quad (4.76)\)
\(V_{do}(b,t) = 0\)
\(V_{do}(x,T) = f(x)\)
```

on \(x > b, t < T\), where \(f(x)\) is the option payoff. The key to solving (4.76) by the method of images for the Black/Scholes equation is given by the following\(^{27}\)

# **Theorem 4.9** To solve the problem (4.76), first solve the related full-range problem with the introduction of an indicator function in the initial condition:

```
\(\mathcal{L}V_b(x,t) = 0 \quad \text{for } x > 0 \text{ and } t < T \quad (4.77)\)
\(V_b(x,T) = f(x)\mathbb{I}_{\{x>b\}}\)
```

The solution for \(V_{do}(x,t)\) is then given by

```
\(V_{do}(x,t) = V_b(x,t) - V_b^*(x,t) \quad (4.78)\)
```

where

```
\(V_b^*(x,t) = \left(\frac{b}{x}\right)^\alpha V_b\left(\frac{b^2}{x}, t\right), \quad \alpha = 2r/\sigma^2 - 1 \quad (4.79)\)
```

is the image of \(V_b(x,t)\) relative to the operator \(\mathcal{L}\) and the barrier \(b\).

It is easily verified that \(V_b^*(x,t)\) satisfies the five properties of an image function:

+   1. The image of the image is the original function, i.e.

```
\(\left(V_b^*(x,t)\right)^* = \left(\frac{b}{x}\right)^\alpha \left(\frac{b^2}{b^2/x}\right)^\alpha V_b\left(\frac{b^2}{b^2/x}, t\right) = V_b(x,t) \quad (4.80)\)
```

+   2. If \(V_b(x,t)\) satisfies the Black/Scholes PDE \(\mathcal{L}V_b = 0\), then it follows that \(V_b^*(x,t)\) also satisfies \(\mathcal{L}V_b^* = 0\), as applying the Black/Scholes operator \(\mathcal{L}\)