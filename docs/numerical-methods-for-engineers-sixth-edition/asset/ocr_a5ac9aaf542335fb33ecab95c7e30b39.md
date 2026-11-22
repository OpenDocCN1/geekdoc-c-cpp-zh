FIGURE 23.5 Illustration of how small data errors are amplified by numerical differentiation: [a] data with no error, [b] data modified slightly, [c] the resulting numerical differentiation of curve [a], and [d] the resulting differentiation of curve [b] manifesting increased variability. In contrast, the reverse operation of integration [moving from (d) to (b) by taking the area under [d]] tends to attenuate or smooth data errors.

![](bbox=[0.3, 0.06, 0.97, 0.48])

# 23.4.1 Differentiation versus Integration of Uncertain Data

Just as curve-fitting techniques like regression can be used to differentiate uncertain data, a similar process can be employed for integration. However, because of the difference in stability between differentiation and integration, this is rarely done.

As depicted in Fig. 23.5, differentiation tends to be unstable—that is, it amplifies errors. In contrast, the fact that integration is a summing process tends to make it very forgiving with regard to uncertain data. In essence, as points are summed to form an integral, random positive and negative errors tend to cancel out. In contrast, because differentiation is subtractive, random positive and negative errors tend to add.

# 23.5 PARTIAL DERIVATIVES

Partial derivatives along a single dimension are computed in the same fashion as ordinary derivatives. For example, suppose that we want to determine to partial derivatives for a two-dimensional function, f(x, y). For equally-spaced data, the partial first derivatives can be approximated with centered differences.

```
$$\frac{\partial f}{\partial x} = \frac{f(x + \Delta x, y) - f(x - \Delta x, y)}{2\Delta x}$$ (23.10)
```