# 4.3  Line Detection Using Parametric Equation of Lines

Given a line segment with endpoints $(x_1,y_1)$ and $(x_2,y_2)$, any point on the line satisfies

![](bbox=[0.15, 0.2, 0.8, 0.27])

Parameter $t$ is shared by the $x$ and $y$ components of the line. By taking two points randomly from among the given points and hypothesizing a line through them, the correctness of the hypothesis can be verified by finding the number of other points that also fall on the line. A point $(x, y)$ is considered to be on the line passing through points $(x_1,y_1)$ and $(x_2,y_2)$ if

![](bbox=[0.15, 0.38, 0.75, 0.43])

$\Delta t$ is a small error tolerance measured in terms of the parameter of the line, which can be made a function of the distance between points $(x_1,y_1)$ and $(x_2,y_2)$:

![](bbox=[0.15, 0.51, 0.8, 0.57])

$d$ is a small distance such as 1 or 2 pixels. Shorter lines are influenced by the digital inaccuracy of its endpoints more than longer lines; therefore, a larger tolerance is used for a shorter line segment. After randomly selecting points $(x_1,y_1)$ and $(x_2,y_2)$, other points falling on the line are identified and removed from the set and the process is repeated until the set becomes empty or lines of a desired length no longer exist among the points remaining in the set.

In the following algorithm, $N$ is the number of points in point set $\mathbf{P}$, $n_{\min}$ is the minimum number of points on a detected line, and $\Delta t$ (computed from Eq. (4.19)) is the maximum allowed difference between parameter $t$ calculated

# **Algorithm 4.3**  Line detection using the parametric equation of lines

+   1.  If $N < n_{\min}$, stop. Otherwise, empty list $\mathbf{L}$ and let $n = 0$.
+   2.  Move two distinct points randomly selected from point set $\mathbf{P}$ to list $\mathbf{L}$, decrement $N$ by 2, let $n = 2$, and denote the points by $(x_1,y_1)$ and $(x_2,y_2)$.
+   3.  For $k = 0, \cdots, N - 1$:
+       1.  Let $x = x_k$ and $y = y_k$ and calculate $t$ from (4.16) and (4.17) and denote them by $t_x$ and $t_y$, respectively. Then, if $|t_x - t_y| \le \Delta t$, move $(x_k,y_k)$ to $\mathbf{L}$, increment $n$ by 1, and decrement $N$ by 1.
+   4.  If $n < n_{\min}$, return points in $\mathbf{L}$ back to $\mathbf{P}$, increment $N$ by $n$, let $n = 0$, and go to Step 2. Otherwise, declare the points in $\mathbf{L}$ a line and go to Step 1.