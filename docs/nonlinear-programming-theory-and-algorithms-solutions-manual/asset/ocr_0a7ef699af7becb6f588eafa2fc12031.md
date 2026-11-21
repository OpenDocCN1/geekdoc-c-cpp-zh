$f(x)$ is a convex function. By Theorem 4.3.8 it then follows that the necessary condition is also sufficient for optimality.

+   c. The number of optimal solutions is exactly the same as the number of solutions to the system $A'Ax = A'b$.

+   d. If the rank of $A$ is $n$, then $A'A$ is positive definite and thus invertible. In this case, $x = (A'A)^{-1}A'b$ is the unique solution. If the rank of $A$ is less than $n$, then the system $A'Ax = A'b$ has infinitely many solutions. In this case, additional criteria can be used to select an appropriate optimal solution as needed. (For details see *Linear Algebra and Its Applications* by Gilbert Strang, Harcourt Brace Jovanovich, Publishers, San Diego, 1988, Third Edition.)

+   e. The rank of $A$ is 3, therefore, a unique solution exists. $(A'A) = \begin{bmatrix} 5 & -2 & 1 \\ -2 & 6 & 4 \\ 1 & 4 & 5 \end{bmatrix}$, and $A'b = [4 \ 12 \ 12]^t$. The unique solution is $x^* = [2 \ \frac{20}{7} \ \frac{-2}{7}]^t$.

# 4.7

+   a. The KKT system for the given problem is:
+   
+   \(2x_1 + 2u_1x_1 + u_2 - u_3 = 9/2\)
+   \(2x_2 - u_1 + u_2 - u_4 = 4\)
+   \(x_1^2 - x_2 \le 0\)
+   \(x_1 + x_2 \le 6\)
+   \(u_1(x_1^2 - x_2) = 0, u_2(6 - x_1 - x_2) = 0, x_1u_3 = 0, x_2u_4 = 0\)
+   \(x_1 \ge 0, x_2 \ge 0, u_i \ge 0 \text{ for } i = 1, 2, 3, 4.\)

At $\bar{x} = (3/2, 9/4)^t$, denoting the Lagrange multipliers by $\bar{u}$, we necessarily have $\bar{u}_2 = \bar{u}_3 = \bar{u}_4 = 0$, which yields a unique value for $u_1$ namely, $\bar{u}_1 = 1/2$. The above values for $x_1, x_2$, and $u_i$ for $i = 1, 2, 3, 4$ satisfy the KKT system, and therefore $\bar{x}$ is a KKT point.

+   b. Graphical illustration: