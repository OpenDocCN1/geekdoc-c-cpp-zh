a_{13} \begin{vmatrix} -a_{13} & a_{12} \\ -a_{23} & a_{22} \end{vmatrix} + a_{23} \begin{vmatrix} a_{11} & a_{13} \\ a_{21} & a_{23} \end{vmatrix} + a_{33} \begin{vmatrix} a_{11} & a_{12} \\ a_{12} & a_{22} \end{vmatrix} = a_{13} \begin{vmatrix} a_{12} & a_{13} \\ a_{22} & a_{23} \end{vmatrix} - a_{23} \begin{vmatrix} a_{11} & -a_{13} \\ a_{21} & -a_{23} \end{vmatrix} + a_{33} \begin{vmatrix} a_{11} & a_{12} \\ a_{12} & a_{22} \end{vmatrix} = \Delta_3

Therefore, \(\phi(s^*, t^*) = \frac{\Delta_3}{\Delta_2} > 0\), by assumption. Thus, the claim is proved and one direction of the argument is done.

We now assume that \(Q_A\) is positive definite and follow the same two cases. First, consider \((x_1, x_2, x_3)\) with \(x_3 = 0\). As above \(Q_{\bar{A}} = Q_A\) and is positive definite. Therefore, by induction, \(\Delta_1, \Delta_2 > 0\). Now consider \((x_1, x_2, x_3)\) with \(x_3 \neq 0\). Since \(\Delta_2 \neq 0\), using some of the work from the reverse direction, the critical point \((s^*, t^*)\) once again exists for \(\phi\) and

\(\frac{\Delta_3}{\Delta_2} = \phi(s^*, t^*) = \phi(s^*, t^*)(1)^2 = Q_A(s^*, t^*, 1) > 0\)

Therefore, since \(\Delta_2 > 0\), it follows that \(\Delta_3 > 0\).

Example 7.5 Here are several examples for which we apply the Principal Minor criterion.

+   1. Let \(A = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix}\).

\(\Delta_1 = 2 > 0, \quad \Delta_2 = \begin{vmatrix} 2 & 1 \\ 1 & 2 \end{vmatrix} = 3 > 0 \text{ and } \Delta_3 = |A| = 6 > 0.\)

Therefore, by Theorem 7.1.a, \(A\) is positive definite.

+   2. Let \(A = \begin{bmatrix} -1 & 2 & 0 \\ 2 & -5 & 1 \\ 0 & 1 & -2 \end{bmatrix}\).

\(\Delta_1 = -1 < 0, \quad \Delta_2 = \begin{vmatrix} -1 & 2 \\ 2 & -5 \end{vmatrix} = 1 > 0 \text{ and } \Delta_3 = |A| = -1 < 0.\)

Therefore, by Theorem 7.1.b, \(A\) is negative definite.

+   3. Let \(A = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 2 & 0 \\ 0 & 0 & 0 \end{bmatrix}\).