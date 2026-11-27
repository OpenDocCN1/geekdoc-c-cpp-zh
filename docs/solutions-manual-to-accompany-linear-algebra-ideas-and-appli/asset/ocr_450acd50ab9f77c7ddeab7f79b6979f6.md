# Write C as a partitioned matrix

C = \begin{bmatrix} \lambda_1 & c_{12} & \cdots & c_{1n} \\ 0 & c_{22} & \cdots & c_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ 0 & c_{n2} & \cdots & c_{nn} \end{bmatrix} = \begin{bmatrix} \lambda_1 & C_{12} \\ \mathbf{0} & C_{22} \end{bmatrix}

where C_{22} is an (n - 1) \times (n - 1) matrix.

Assume by mathematical induction that our proposition holds for all m \times m matrices where m < n. (Note that it holds trivially for 1 \times 1 matrices.) We will show that the characteristic polynomial of C_{22} is

\bar{p}(x) = \pm(x - \lambda_1)^{n-1}(x - \lambda_2)^{y_2} \cdots (x - \lambda_k)^{y_k} \quad (7.14)

Granted this, it follows from the inductive hypothesis that there is an (n - 1) \times (n - 1) invertible matrix P_o such that

P_o^{-1} C_{22} P_o = B_{22}

where B_{22} is an upper triangular matrix (n - 1) \times (n - 1) matrix in standard form with respect to either \lambda_1, \dots, \lambda_n if \lambda > 1 or \lambda_2, \dots, \lambda_n if n_1 = 1.

Let Q_o be the n \times n matrix

Q_o = \begin{bmatrix} 1 & 0 \\ 0 & P_o \end{bmatrix}

and let P = Q_o Q. Then

PAP^{-1} = Q_o Q A Q^{-1} Q_o^{-1}
= Q_o C Q_o^{-1}
= \begin{bmatrix} 1 & 0 \\ 0 & P_o \end{bmatrix} \begin{bmatrix} \lambda_1 & C_{12} \\ 0 & C_{22} \end{bmatrix} \begin{bmatrix} 1 & 0 \\ 0 & P_o^{-1} \end{bmatrix}
= \begin{bmatrix} \lambda_1 & C_{12} P_o^{-1} \\ P_o C_{22} P_o^{-1} \end{bmatrix}
= \begin{bmatrix} \lambda_1 & D \\ 0 & B_{22} \end{bmatrix}

which is an upper triangular matrix with respect to \lambda_2, \dots, \lambda_n. Hence, our proposition will follow once we prove formula (7.14).

However, expanding determinants along the first column in (7.13) shows that the characteristic polynomial of C is

p_C(x) = (\lambda_1 - x)p_2(x)