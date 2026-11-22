# Box 6.1 Convergence of Fixed-Point Iteration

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

# 6.1.2 Algorithm for Fixed-Point Iteration

The computer algorithm for fixed-point iteration is extremely simple. It consists of a loop to iteratively compute new estimates until the termination criterion has been met. Figure 6.4 presents pseudocode for the algorithm. Other open methods can be programmed in a similar way, the major modification being to change the iterative formula that is used to compute the new root estimate.