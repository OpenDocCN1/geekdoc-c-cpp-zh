where \( I \) is the set of indices of the inequality constraints that are active at \( \bar{x} \). Let \( A' \) be as defined in Part (a), and let \( B' = [\nabla h_i(\bar{x}), i = 1, ..., \ell] \) be the \( n \times \ell \) Jacobian matrix at \( \bar{x} \) for the equality constraints. Then the corresponding Phase I problem is given as follows:

Minimize \( e' y \)
subject to \( A'u + B'v \pm y = c \)
\( u \ge 0, y \ge 0 \).

c. In this example, we have \( \bar{x} = (1, 2, 5)' \), \( c = -\nabla f(\bar{x}) = -(8, 3, 23)' \). Furthermore, \( I = \{1, 3\} \), and therefore,

\( A' = [\nabla g_{I_1}(\bar{x}) \nabla g_{I_3}(\bar{x})] = \begin{bmatrix} 2 & -1 \\ 4 & -1 \\ -1 & 0 \end{bmatrix} \). Thus, \( \bar{x} = (1, 2, 5)' \) is a KKT point if and only if the optimal objective value of the following problem is zero:

Minimize \( y_1 + y_2 + y_3 \)
subject to
\( -2u_1 + u_3 + y_1 = 8 \)
\( -4u_1 + u_3 + y_2 = 3 \)
\( + y_3 = 23 \)
\( u_1 \ge 0, u_3 \ge 0, y_i \ge 0 \text{ for } i = 1, 2, 3 \).

However, the optimal solution to this problem is given by \( \bar{u}_1 = 2.5, \bar{u}_3 = 13, \bar{v}_1 = \bar{v}_2 = 0, \bar{v}_3 = 20.5 \), and the optimal objective value is positive (20.5), and so we conclude that \( \bar{x} = (1, 2, 5)' \) is not a KKT point.

4.12 Let \( y_j = \frac{a_j}{b} x_j \) and \( d_j = \frac{c_j a_j}{b} \) for \( j = 1, ..., n \). Then the given optimization problem is equivalent to the following, re-written in a more convenient form:

Minimize \( \sum_{j=1}^n \left| \frac{d_j}{y_j} \right| \)