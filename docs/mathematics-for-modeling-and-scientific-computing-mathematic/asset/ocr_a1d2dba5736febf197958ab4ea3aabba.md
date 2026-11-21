PROOF.- We identify a convex combination by writing

$$u_j^{n+1} = (1 - C_{j+1/2}^n - D_{j-1/2}^n)u_j^n + C_{j+1/2}^n u_{j+1}^n + D_{j-1/2}^n u_{j-1}^n.$$

This guarantees the preservation of the $L^\infty$ bounds. Next, we must evaluate

$$
\begin{aligned}
u_{j+1}^{n+1} - u_j^{n+1} &= u_j^{n+1} + C_{j+3/2}^n(u_{j+2}^n - u_{j+1}^n) - D_{j+1/2}^n(u_{j+1}^n - u_j^n) \\
\quad &- u_j^n - C_{j+1/2}^n(u_{j+1}^n - u_j^n) + D_{j-1/2}^n(u_j^n - u_{j-1}^n) \\
&= (u_{j+1}^n - u_j^n)(1 - C_{j+1/2}^n - D_{j+1/2}/2) \\
\quad &+ C_{j+3/2}^n(u_{j+2}^n - u_{j+1}^n) + D_{j-1/2}^n(u_j^n - u_{j-1}^n).
\end{aligned}$$

In the term on the right-hand side, all the coefficients are assumed to be positive, and we thus obtain, after summation by parts,

$$
\begin{aligned}
\sum_j |u_{j+1}^{n+1} - u_j^{n+1}| &\le \sum_j |u_{j+1}^n - u_j^n|(1 - C_{j+1/2}^n - D_{j+1/2}^n + C_{j+1/2}^n + D_{j+1/2}^n) \\
&\le \sum_j |u_{j+1}^n - u_j^n|.
\end{aligned}$$

The positivity of $C_{j+1/2}^n, D_{j-1/2}^n$ can be interpreted as a condition of upwinding the scheme, the other is in fact a stability constraint on the step size in time and space. $\square$

# LEMMA 3.8.- Under the CFL constraint, scheme [3.52]-[3.53] is TVD.

PROOF.- We seek to write the scheme in the form said to be incremental, which appears in the statement of the Le Roux-Harten lemma. We have

$$
\begin{aligned}
u_j^{n+1} = u_j^n &+ (u_{j+1}^n - u_j^n)\frac{c\Delta t}{2h_j} - (f(u_{j+1}^n) - f(u_j^n))\frac{c\Delta t}{2h_j} \\
&- (u_j^n - u_{j-1}^n)\frac{c\Delta t}{2h_j} - (f(u_j^n) - f(u_{j-1}^n))\frac{c\Delta t}{2h_j}.
\end{aligned}$$

We thus set

$$C_{j+1/2}^n = \frac{\Delta t}{2h_j}(c - a_{j+1/2}^n), \quad C_{j+1/2}^n = \frac{\Delta t}{2h_j}(c + a_{j+1/2}^n)$$

where

$$f(u_{j+1}^n) - f(u_j^n) = \underbrace{\int_0^1 f'(u_j^n + \tau(u_{j+1}^n - u_j^n)) \, d\tau}_{=a_{j+1/2}^n} (u_{j+1}^n - u_j^n).$$