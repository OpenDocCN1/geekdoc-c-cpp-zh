systems. First, let us evaluate the roots of Eq. (7.7) with the quadratic formula,

```
$r_1 = \frac{-a_1 \pm \sqrt{a_1^2 - 4a_2a_0}}{a_0}$
$r_2$
```

Thus, we get two roots. If the discriminant $(a_1^2 - 4a_2a_0)$ is positive, the roots are real and the general solution can be represented as

```
$y = c_1 e^{r_1 t} + c_2 e^{r_2 t}$ (7.8)
```

where the c's = constants that can be determined from the initial conditions. This is called the overdamped case.

If the discriminant is zero, a single real root results, and the general solution can be formulated as

```
$y = (c_1 + c_2 t)e^{\lambda t}$ (7.9)
```

This is called the critically damped case.

If the discriminant is negative, the roots will be complex conjugate numbers,

```
$r_1 = \lambda \pm \mu i$
$r_2$
```

and the general solution can be formulated as

```
$y = c_1 e^{(\lambda + \mu i)t} + c_2 e^{(\lambda - \mu i)t}$
```

# FIGURE 7.1

The general solution for linear ODEs can be composed of [a] exponential and [b] sinusoidal components. The combination of the two shapes results in the damped sinusoid shown in [c].

![](bbox=[0.39, 0.57, 0.88, 0.95])