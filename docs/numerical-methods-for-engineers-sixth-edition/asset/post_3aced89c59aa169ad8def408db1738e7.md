
Starting with an initial guess of $x_0 = 0$, this iterative equation can be applied to compute

| i | $x_i$ | $\epsilon_a$ (%) | $\epsilon_t$ (%) |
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

## 6.1.1 Convergence

Notice that the true percent relative error for each iteration of Example 6.1 is roughly proportional (by a factor of about 0.5 to 0.6) to the error from the previous iteration. This property, called linear convergence, is characteristic of fixed-point iteration.

Aside from the “rate” of convergence, we must comment at this point about the “possibility” of convergence. The concepts of convergence and divergence can be depicted graphically. Recall that in Sec. 5.1, we graphed a function to visualize its structure and behavior (Example 5.1). Such an approach is employed in Fig. 6.2a for the function $f(x) = e^{-x} - x$. An alternative graphical approach is to separate the equation into two component parts, as in

Then the two equations

$y_1 = f_1(x)$

(6.3)

and

$y_2 = f_2(x)$

(6.4)

can be plotted separately (Fig. 6.2b). The $x$ values corresponding to the intersections of these functions represent the roots of $f(x) = 0$.

## EXAMPLE 6.2 The Two-Curve Graphical Method

Problem Statement. Separate the equation $e^{-x} - x = 0$ into two parts and determine its root graphically.

Solution. Reformulate the equation as $y_1 = x$ and $y_2 = e^{-x}$. The following values can be computed:

| x | y1 | y2 |
|---|---|---|
| 0.0 | 0.0 | 1.000 |
| 0.2 | 0.2 | 0.819 |
| 0.4 | 0.4 | 0.670 |
| 0.6 | 0.6 | 0.549 |
| 0.8 | 0.8 | 0.449 |
| 1.0 | 1.0 | 0.368 |

These points are plotted in Fig. 6.2b. The intersection of the two curves indicates a root estimate of approximately x = 0.57, which corresponds to the point where the single curve in Fig. 6.2a crosses the x axis.

## FIGURE 6.2

Two alternative graphical methods for determining the root of $f(x) = e^{-x} - x$. [a] Root at the point where it crosses the x axis; [b] root at the intersection of the component functions.

![](img/fc7b42e05f5134f23c6670046af93d32_166_0.png)

The two-curve method can now be used to illustrate the convergence and divergence of fixed-point iteration. First, Eq. (6.1) can be re-expressed as a pair of equations y1 = x and y2 = g(x). These two equations can then be plotted separately. As was the case with Eqs. (6.3) and (6.4), the roots of f(x) = 0 correspond to the abscissa value at the intersection of the two curves. The function y1 = x and four different shapes for y2 = g(x) are plotted in Fig. 6.3.

For the first case (Fig. 6.3a), the initial guess of $x_0$ is used to determine the corresponding point on the y2 curve [$x_0$, g($x_0$)]. The point ($x_1$, $x_1$) is located by moving left horizontally to the y1 curve. These movements are equivalent to the first iteration in the fixed-point method:

$x_1 = g(x_0)$

Thus, in both the equation and in the plot, a starting value of $x_0$ is used to obtain an estimate of $x_1$. The next iteration consists of moving to [$x_1$, g($x_1$)] and then to ($x_2$, $x_2$). This iteration

![](img/fc7b42e05f5134f23c6670046af93d32_167_0.png)

## Box 6.1 Convergence of Fixed-Point Iteration

From studying Fig. 6.3, it should be clear that fixed-point iteration converges if, in the region of interest, $|g'(x)| < 1$. In other words, convergence occurs if the magnitude of the slope of $g(x)$ is less than the slope of the line $f(x) = x$. This observation can be demonstrated theoretically. Recall that the iterative equation is

Suppose that the true solution is
$x_r = g(x_r)$

Subtracting these equations yields
$x_r - x_{i+1} = g(x_r) - g(x_i)$ (B6.1.1)

The derivative mean-value theorem (recall Sec. 4.1.1) states that if a function $g(x)$ and its first derivative are continuous over an interval $a \le x \le b$, then there exists at least one value of $x = \xi$ within the interval such that
$g'(\xi) = \frac{g(b) - g(a)}{b - a}$ (B6.1.2)

The right-hand side of this equation is the slope of the line joining $g(a)$ and $g(b)$. Thus, the mean-value theorem states that there is at least one point between $a$ and $b$ that has a slope, designated by $g'(\xi)$, which is parallel to the line joining $g(a)$ and $g(b)$ (recall Fig. 4.3).

Now, if we let $a = x_r$ and $b = x_i$, the right-hand side of Eq. (B6.1.1) can be expressed as
$g(x_r) - g(x_i) = (x_r - x_i)g'(\xi)$

where $\xi$ is somewhere between $x_i$ and $x_r$. This result can then be substituted into Eq. (B6.1.1) to yield
$x_r - x_{i+1} = (x_r - x_i)g'(\xi)$ (B6.1.3)

If the true error for iteration $i$ is defined as
$E_{t,i} = x_r - x_i$

Then Eq. (B6.1.3) becomes
$E_{t,i+1} = g'(\xi)E_{t,i}$

Consequently, if $|g'(\xi)| < 1$, the errors decrease with each iteration. For $|g'(x)| > 1$, the errors grow. Notice also that if the derivative is positive, the errors will be positive, and hence, the iterative solution will be monotonic (Fig. 6.3a and c). If the derivative is negative, the errors will oscillate (Fig. 6.3b and d).

An offshoot of the analysis is that it also demonstrates that when the method converges, the error is roughly proportional to and less than the error of the previous step. For this reason, simple fixed-point iteration is said to be *linearly convergent*.

is equivalent to the equation
$x_2 = g(x_1)$

The solution in Fig. 6.3a is *convergent* because the estimates of $x$ move closer to the root with each iteration. The same is true for Fig. 6.3b. However, this is not the case for Fig. 6.3c and d, where the iterations diverge from the root. Notice that convergence seems to occur only when the absolute value of the slope of $y_2 = g(x)$ is less than the slope of $y_1 = x$, that is, when $|g'(x)| < 1$. Box 6.1 provides a theoretical derivation of this result.

## 6.1.2 Algorithm for Fixed-Point Iteration

The computer algorithm for fixed-point iteration is extremely simple. It consists of a loop to iteratively compute new estimates until the termination criterion has been met. Figure 6.4 presents pseudocode for the algorithm. Other open methods can be programmed in a similar way, the major modification being to change the iterative formula that is used to compute the new root estimate.

```
FUNCTION Fixpt(x0, es, imax, iter, ea)
xr = x0
iter = 0
DO
xrold = xr
xr = g(xrold)
iter = iter + 1
IF xr ~= 0 THEN
ea = | (xr - xrold) / xr | * 100
END IF
IF ea < es OR iter >= imax EXIT
END DO
Fixpt = xr
END Fixpt
```

FIGURE 6.4
Pseudocode for fixed-point iteration. Note that other open methods can be cast in this general format.

![](img/fc7b42e05f5134f23c6670046af93d32_169_0.png)

FIGURE 6.5
Graphical depiction of the Newton-Raphson method. A tangent to the function of x [that is, f(x)] is extrapolated down to the x axis to provide an estimate of the root at $x_{i+1}$.

## 6.2 THE NEWTON-RAPHSON METHOD

Perhaps the most widely used of all root-locating formulas is the Newton-Raphson equation (Fig. 6.5). If the initial guess at the root is $x_i$, a tangent can be extended from the point [$x_i$, f($x_i$)]. The point where this tangent crosses the x axis usually represents an improved estimate of the root.

The Newton-Raphson method can be derived on the basis of this geometrical interpretation (an alternative method based on the Taylor series is described in Box 6.2). As in Fig. 6.5, the first derivative at x is equivalent to the slope:

\( f'(x_i) = \frac{f(x_i) - 0}{x_i - x_{i+1}} \) (6.5)

which can be rearranged to yield

\( x_{i+1} = x_i - \frac{f(x_i)}{f'(x_i)} \) (6.6)

which is called the Newton-Raphson formula.

## EXAMPLE 6.3 Newton-Raphson Method

Problem Statement. Use the Newton-Raphson method to estimate the root of \( f(x) = e^{-x} - x \), employing an initial guess of \( x_0 = 0 \).

Solution. The first derivative of the function can be evaluated as

\( f'(x) = -e^{-x} - 1 \)

which can be substituted along with the original function into Eq. (6.6) to give

\( x_{i+1} = x_i - \frac{e^{-x_i} - x_i}{-e^{-x_i} - 1} \)

Starting with an initial guess of \( x_0 = 0 \), this iterative equation can be applied to compute

| i | $x_i$ | $\epsilon_t$ (%) |
|---|---|---|
| 0 | 0 | 100 |
| 1 | 0.500000000 | 11.8 |
| 2 | 0.566311003 | 0.147 |
| 3 | 0.567143165 | 0.0000220 |
| 4 | 0.567143290 | < $10^{-8}$ |

Thus, the approach rapidly converges on the true root. Notice that the true percent relative error at each iteration decreases much faster than it does in simple fixed-point iteration (compare with Example 6.1).

## 6.2.1 Termination Criteria and Error Estimates

As with other root-location methods, Eq. (3.5) can be used as a termination criterion. In addition, however, the Taylor series derivation of the method (Box 6.2) provides theoretical insight regarding the rate of convergence as expressed by \( E_{i+1} = O(E_i^2) \). Thus the error should be roughly proportional to the square of the previous error. In other words, the
