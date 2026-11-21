which together with the convexity of \( f(x) \) implies that \( v(\gamma_{\lambda}) = f(x^*) \le f(x_{\lambda}) \le \lambda f(x_1) + (1 - \lambda) f(x_2) = \lambda v(\gamma_1) + (1 - \lambda) v(\gamma_2) \). This completes the proof. \(\square\)

# 6.5 The perturbation function from Equation (6.9) for Example 6.3.5 is given by

\( v(y) = \min\{-x_1 - x_2 : x_1 + 2x_2 \le 3 + y, \text{ with } x_1, x_2 \in \{0,1,2,3\}\} \).

Hence, by examining the different combinations of discrete solutions in the \( (x_1, x_2) \)-space, we get

| Value | Condition | Evaluation |
| :--- | :--- | :--- |
| \(\infty\) | if \( y < -3 \) | [evaluated at \( (x_1, x_2) = (0,0) \)] |
| \( 0 \) | if \( -3 \le y < -2 \) | [evaluated at \( (x_1, x_2) = (0,0) \)] |
| \( -1 \) | if \( -2 \le y < -1 \) | [evaluated at \( (x_1, x_2) = (1,0) \)] |
| \( -2 \) | if \( -1 \le y < 0 \) | [evaluated at \( (x_1, x_2) = (2,0) \)] |
| \( -3 \) | if \( 0 \le y < 2 \) | [evaluated at \( (x_1, x_2) = (3,0) \)] |
| \( -4 \) | if \( 2 \le y < 4 \) | [evaluated at \( (x_1, x_2) = (3,1) \)] |
| \( -5 \) | if \( 4 \le y < 6 \) | [evaluated at \( (x_1, x_2) = (3,2) \)] |
| \( -6 \) | if \( y \ge 6 \) | [evaluated at \( (x_1, x_2) = (3,3) \)] |

Note that the optimal primal solution is given by \( (\bar{x}_1, \bar{x}_2) = (3,0) \) of objective value -3, which also happens to be the optimum to the underlying linear programming relaxation in which we restrict \( x_1 \) and \( x_2 \) to lie in \( [0, 3] \), thus portending the existence of a saddle point solution. Indeed, for \( \bar{u} = 1 \), we see from Example 6.3.5 that \( \theta(\bar{u}) = -3 \), and so \( (\bar{x}_1, \bar{x}_2, \bar{u}) \) is a saddle point solution and there does not exist a duality gap in this example. Moreover, we see that

\( v(y) \ge 3 - y, \forall y \).

as in Equation (6.10) of Theorem 6.2.7, thus verifying the necessary and sufficient condition for the absence of a duality gap.

# 6.7 Denote \( S = conv\{x \in X : Dx = d\} \), and note that since \( X \) is a compact discrete set, we have that \( S \) is a polytope. Hence, for any linear function \( f(x) \), we have \( \min f(x) : Dx = d, x \in X \} = \min\{f(x) : x \in S\} \).

Therefore, for each fixed \( \pi \in R^m \), we get