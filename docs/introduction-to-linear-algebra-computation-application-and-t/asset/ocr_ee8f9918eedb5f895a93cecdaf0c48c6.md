$$
\begin{cases}
2x_1 + x_3 - x_4 = 0 \\
-3x_2 - 2x_3 + x_4 = 0 \\
-x_1 - 2x_3 + x_4 = 0 \\
x_1 - 3x_2 = 0
\end{cases}
$$

5. Consider the following matrix:

| 1 | -2 | 3 |
|---|---|---|
| 3 | -3 | 0 |
| 2 | -1 | -3 |
| -2 | 4 | -6 |

+   a. Compute the \(rk(B)\).
+   b. Use part a. describe the solution set to \(BX = 0\).

6. Consider the following matrices:

\(B = \begin{bmatrix} 3 & -6 & 0 & 3 \\ -2 & 4 & 2 & -2 \\ 4 & -8 & 6 & 7 \end{bmatrix} \quad C = \begin{bmatrix} 0 \\ 3 \\ 9 \end{bmatrix}\).

+   a. Without actually computing it, what can we say about \(rk(B)\)?
+   b. Using part a, can we conclude anything about the solution set of \(BX = C\)?
+   c. Use Gaussian Elimination to solve the system in part b.

7. Prove that if \(a \in \mathbb{R}\) and \(X_0, X_1\) are solutions to the homogeneous linear system \(AX = 0\), then \(aX_0 + X_1\) is also a solution to \(AX = 0\).

8. Our goal in this exercise is to prove that for \(A \in M_{mn}\) and \(B \in M_{mr}\), we have \(rk(AB) \le rk(A)\).

+   a. Show that if \(A\) is equivalent to \(C\), then \(rk(A) = rk(C)\).
+   b. Show that for an elementary matrix \(E \in M_{mn}\), we have \(rk(EB) = rk(B)\) (use part a.).
+   c. If \(A\) has \(k\) zero rows, what can be said about \(rk(A)\)?
+   d. Show that if \(R \in M_{mn}\) is a matrix in reduced row-echelon form that \(rk(RB) \le rk(R)\) (use part c.).
+   e. Use parts a. through d. to achieve the goal of this exercise.