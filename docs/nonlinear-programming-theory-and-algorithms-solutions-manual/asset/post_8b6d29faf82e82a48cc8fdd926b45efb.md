
## 4.1

\( f(x) = xe^{-2x} \). Then \( f'(x) = -2xe^{-2x} + e^{-2x} = 0 \) implies that \( e^{-2x}(1 - 2x) = 0 \Rightarrow x = \bar{x} = 1/2 \). Also, \( f''(x) = 4e^{-2x}(x - 1) \). Hence, at \( \bar{x} = 1/2 \), we have that \( f''(\bar{x}) < 0 \), and so \( \bar{x} = 1/2 \) is a strict local max for \( f \). This is also a global max and there does not exist a local/global min since from \( f'' \), the function is concave for \( x \le 1 \) with \( f(x) \to -\infty \) as \( x \to -\infty \), and \( f \) is convex and monotone decreasing for \( x \ge 1 \) with \( f(x) \to 0 \) as \( x \to \infty \).

## 4.4

Let \( f(x) = 2x_1^2 - x_1x_2 + x_2^2 - 3x_1 + e^{2x_1+x_2} \).

### a.

The first-order necessary condition is \( \nabla f(x) = 0 \), that is:

\( \begin{bmatrix} 4x_1 - x_2 - 3 + 2e^{2x_1+x_2} \\ -x_1 + 2x_2 + e^{2x_1+x_2} \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}. \)

The Hessian \( H(x) \) of \( f(x) \) is

\( H(x) = \begin{bmatrix} 4 + 4e^{2x_1+x_2} & 2e^{2x_1+x_2} - 1 \\ 2e^{2x_1+x_2} - 1 & 2 + 4e^{2x_1+x_2} \end{bmatrix} \), and as can be easily verified, \( H(x) \) is a positive definite matrix for all \( x \). Therefore, the first-order necessary condition is sufficient in this case.

### b.

\( \bar{x} = (0,0) \) is not an optimal solution. \( \nabla f(\bar{x}) = [-1 \ 1]^t \), and any direction \( d = (d_1, d_2) \) such that \( -d_1 + d_2 < 0 \) (e.g., \( d = (1,0) \)) is a descent direction of \( f(x) \) at \( \bar{x} \).

### c.

Consider \( d = (1,0) \). Then \( f(\bar{x} + \lambda d) = 2\lambda^2 - 3\lambda + e^{2\lambda} \). The minimum value of \( f(\bar{x} + \lambda d) \) over the interval \( [0, \infty) \) is 0.94 and is attained at \( \lambda^* = 0.1175 \).

### d.

If the last term is dropped, \( f(x) = 2x_1^2 - x_1x_2 + x_2^2 - 3x_1 \). Then the first-order necessary condition yields a unique solution \( \bar{x}_1 = 6/7 \) and \( \bar{x}_2 = 3/7 \). Again, the Hessian of \( f(x) \) is positive definite for all \( x \), and so the foregoing values of \( x_1 \) and \( x_2 \) are optimal. The minimum value of \( f(x) \) is given by -63/49.

## 4.5

The KKT system is given by:

\( 4x_1^3 + 24x_1 - x_2 - u_1 - 2u_2 - u_3 = 1 \)
\( 4x_2^3 + 12x_2 - x_1 - u_1 + u_2 - u_4 = 1 \)
\( x_1 + x_2 \ge 6 \)
\( 2x_1 - x_2 \ge 3 \)
\( u_1(6 - x_1 - x_2) = 0, u_2(3 - 2x_1 + x_2) = 0 \)
\( u_3x_1 = 0, u_4x_2 = 0 \)
\( x_1 \ge 0, x_2 \ge 0, u_i \ge 0 \text{ for } i = 1, 2, 3, 4. \)

If \( \bar{x} = (3, 3) \), then denoting the Lagrange multipliers by \( \bar{u} \), we have that \( \bar{u}_3 + \bar{u}_4 = 0 \). Consequently, the first two equations give \( \bar{u}_1 = 152 \) and \( \bar{u}_2 = 12 \). Thus, all the KKT conditions are satisfied at \( \bar{x} = (3, 3) \). The Hessian of the objective function is positive definite, and so the problem involves minimizing a strictly convex function over a convex set. Thus, \( \bar{x} = (3, 3) \) is the unique global optimum.

## 4.6

### a.

In general, the problem seeks a vector \( y \) in the column space of \( A \) (i.e., \( y = Ax \)) that is the closest to the given vector \( b \). If \( b \) is in the column space of \( A \), then we need to find a solution of the system \( Ax = b \). If in addition to this, the rank of \( A \) is \( n \), then \( x \) is unique. If \( b \) is not in the column space of \( A \), then a vector in the column space of \( A \) that is the closest to \( b \) is the projection of the vector \( b \) onto the column space of \( A \). In this case, the problem seeks a solution to the system \( Ax = y \), where \( y \) is the projection vector of \( b \) onto the column space of \( A \). In answers to Parts (b), (c), and (d) below it is assumed that \( b \) is not in the column space of \( A \), since otherwise the problem trivially reduces to “find a solution to the system \( Ax = b \).”

### b.

Assume that \( \| \cdot \|_2 \) is used, and let \( f(x) \) denote the objective function for this optimization problem. Then, \( f(x) = b^Tb - 2x^TA^Tb + x^TA^TAx \), and the first-order necessary condition is \( A^TAx = A^Tb \). The Hessian matrix of \( f(x) \) is \( A^TA \), which is positive semidefinite. Therefore, \( f(x) \) is a convex function. By Theorem 4.3.8 it then follows that the necessary condition is also sufficient for optimality.

### c.

The number of optimal solutions is exactly the same as the number of solutions to the system \( A^TAx = A^Tb \).

### d.

If the rank of \( A \) is \( n \), then \( A^TA \) is positive definite and thus invertible. In this case, \( x = (A^TA)^{-1}A^Tb \) is the unique solution. If the rank of \( A \) is less than \( n \), then the system \( A^TAx = A^Tb \) has infinitely many solutions. In this case, additional criteria can be used to select an appropriate optimal solution as needed. (For details see *Linear Algebra and Its Applications* by Gilbert Strang, Harcourt Brace Jovanovich, Publishers, San Diego, 1988, Third Edition.)

### e.

The rank of \( A \) is 3, therefore, a unique solution exists. \( (A^TA) = \begin{bmatrix} 5 & -2 & 1 \\ -2 & 6 & 4 \\ 1 & 4 & 5 \end{bmatrix} \), and \( A^Tb = [4 \ 12 \ 12]^t \). The unique solution is \( x^* = [2 \ \frac{20}{7} \ \frac{-2}{7}]^t \).

## 4.7

### a.

The KKT system for the given problem is:

\( 2x_1 + 2u_1x_1 + u_2 - u_3 = 9/2 \)
\( 2x_2 - u_1 + u_2 - u_4 = 4 \)
\( x_1^2 - x_2 \le 0 \)
\( x_1 + x_2 \le 6 \)
\( u_1(x_1^2 - x_2) = 0, u_2(6 - x_1 - x_2) = 0, x_1u_3 = 0, x_2u_4 = 0 \)
\( x_1 \ge 0, x_2 \ge 0, u_i \ge 0 \text{ for } i = 1, 2, 3, 4. \)

At \( \bar{x} = (3/2, 9/4)^t \), denoting the Lagrange multipliers by \( \bar{u} \), we necessarily have \( \bar{u}_2 = \bar{u}_3 = \bar{u}_4 = 0 \), which yields a unique value for \( u_1 \) namely, \( \bar{u}_1 = 1/2 \). The above values for \( x_1, x_2 \), and \( u_i \) for \( i = 1, 2, 3, 4 \) satisfy the KKT system, and therefore \( \bar{x} \) is a KKT point.

### b.

Graphical illustration: From the graph, it follows that at \( \bar{x} \), the gradient of \( f(x) \) is a negative multiple of the gradient of \( g_1(x) = x_1^2 - x_2 \), where \( g_1(x) \le 0 \) is the only active constraint at \( \bar{x} \).

![](img/2ce420a32f8b3962c0be959feb5a63d9_39_0.png)

### c.

It can be easily verified that the objective function is strictly convex, and that the active constraint function is also convex (in fact, the entire feasible region is convex in this case). Hence, \( \bar{x} \) is the unique (global) optimal solution to this problem.

## 4.8

### a.

The objective function \( f(x_1, x_2) = \frac{x_1 + 3x_2 + 3}{2x_1 + x_2 + 6} \) is pseudoconvex over the feasible region (see the proof of Lemma 11.4.1). The constraint functions are linear, and are therefore quasiconvex and quasiconcave. Therefore, by Theorem 4.3.8, if \( \bar{x} \) is a KKT point for this problem, then \( \bar{x} \) is a global optimal solution.

### b.

First note that \( f(0,0) = f(6,0) = 1/2 \), and moreover, \( f(\lambda(0,0) + (1-\lambda)(6,0)) = 1/2 \) for any \( \lambda \in [0,1] \). Since \( (0, 0) \) and \( (6, 0) \) are feasible solutions, and the feasible region is a polyhedral set, any convex combination of \( (0, 0) \) and \( (6, 0) \) is also a feasible solution. It is thus sufficient to verify that one of these two points is a KKT point. Consider \( (6, 0) \). The KKT system for this problem is as follows:

\( \frac{-5x_2}{(2x_1 + x_2 + 6)^2} + 2u_1 - u_2 - u_3 = 0 \)
\( \frac{5x_1 + 15}{(2x_1 + x_2 + 6)^2} + u_1 + 2u_2 - u_4 = 0 \)
\( 2x_1 + x_2 \le 12 \)
\( -x_1 - 2x_2 \le 4 \)
\( x_1 \ge 0, x_2 \ge 0, u_i \ge 0 \text{ for } i = 1, 2, 3, 4 \)
\( u_1(2x_1 + x_2 - 12) = 0, u_2(-x_1 - 2x_2 - 4) = 0, u_3 x_1 = 0, u_4 x_2 = 0 \)

Substituting \( (6, 0) \) for \( (x_1, x_2) \) into this KKT system yields the following unique values for the Lagrangian multipliers: \( u_1 = u_2 = u_3 = 0 \), and \( u_4 = 5/6 \). Since \( u_i \ge 0, \forall i = 1, 2, 3, 4 \), we conclude that \( (6, 0) \) is indeed a KKT point, and therefore, by Part (a), it solves the given problem. Hence, by the above argument, any point on the line segment joining \( (0, 0) \) and \( (6, 0) \) is an optimal solution.

## 4.9

Note that \( c \neq 0 \), as given.

### a.

Let \( f(d) = -c'd \), and \( g(d) = d'd - 1 \). The KKT system for the given problem is as follows:

\( -c + 2du = 0 \)
\( d'd \le 1 \)
\( u(d'd - 1) = 0 \)
\( u \ge 0. \)

\( d = \bar{d} \equiv c/\|c\| \) and \( u = \bar{u} \equiv \|c\|/2 \) yields a solution to this system. Hence, \( \bar{d} \) is a KKT point. Moreover, \( \bar{d} \) is an optimal solution, because it is a KKT point and sufficiency conditions for optimality are met since \( f(d) \) is a linear function, hence it is pseudoconvex, and \( g(d) \) is a convex function, hence it is quasiconvex. Furthermore, \( \bar{d} \) is the unique global optimal solution since the KKT system provides necessary and sufficient conditions for optimality in this case, and \( \bar{d} = c/\|c\|, \bar{u} = \|c\|/2 \) is its unique solution. To support this statement, notice that if \( u > 0 \), then \( d'd = 1 \), which together with the first equation results in \( d = c/\|c\| \) and \( u = \|c\|/2 \). If \( u = 0 \), then the first equation is inconsistent regardless of \( d \) since \( c \neq 0 \).
