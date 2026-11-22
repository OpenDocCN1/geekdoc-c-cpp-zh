Starting with an initial guess of $x_0 = 0$, this iterative equation can be applied to compute

| i | x_i | $\epsilon_a$ (%) | $\epsilon_t$ (%) |
|---|---|---|---|
| 0 | 0 | | |
| 1 | 1.000000 | 100.0 | 76.3 |
| 2 | 0.367879 | 171.8 | 35.1 |
| 3 | 0.692201 | 46.9 | 22.1 |
| 4 | 0.500473 | 38.3 | 11.8 |
| 5 | 0.606244 | 17.4 | 6.89 |
| 6 | 0.545396 | 11.2 | 3.83 |
| 7 | 0.579612 | 5.90 | 2.20 |
| 8 | 0.560115 | 3.48 | 1.24 |
| 9 | 0.571143 | 1.93 | 0.705 |
| 10 | 0.564879 | 1.11 | 0.399 |

Thus, each iteration brings the estimate closer to the true value of the root: 0.56714329.

# 6.1.1 Convergence

Notice that the true percent relative error for each iteration of Example 6.1 is roughly proportional (by a factor of about 0.5 to 0.6) to the error from the previous iteration. This property, called linear convergence, is characteristic of fixed-point iteration.

Aside from the “rate” of convergence, we must comment at this point about the “possibility” of convergence. The concepts of convergence and divergence can be depicted graphically. Recall that in Sec. 5.1, we graphed a function to visualize its structure and behavior (Example 5.1). Such an approach is employed in Fig. 6.2a for the function $f(x) = e^{-x} - x$. An alternative graphical approach is to separate the equation into two component parts, as in

Then the two equations

```
$y_1 = f_1(x)$
```

```
(6.3)
```

and

```
$y_2 = f_2(x)$
```

```
(6.4)
```

can be plotted separately (Fig. 6.2b). The $x$ values corresponding to the intersections of these functions represent the roots of $f(x) = 0$.

# EXAMPLE 6.2 The Two-Curve Graphical Method

Problem Statement. Separate the equation $e^{-x} - x = 0$ into two parts and determine its root graphically.

Solution. Reformulate the equation as $y_1 = x$ and $y_2 = e^{-x}$. The following values can be computed: