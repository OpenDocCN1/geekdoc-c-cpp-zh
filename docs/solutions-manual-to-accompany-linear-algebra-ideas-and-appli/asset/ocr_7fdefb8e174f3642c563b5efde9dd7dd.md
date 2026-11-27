4.18 ✓Use the row interchange, scalar, and additive properties to prove that any $3 \times 3$ matrix with linearly dependent rows has a zero determinant.

4.19 Let

$$A = [A_1, A_2, A_3]$$

represent a $3 \times 3$ matrix and suppose that $A_3 = 2A_1 + A_2$. Use the column scalar and additive properties to prove that $\det A = 0$.

4.20 ✓Use the column interchange, scalar, and additive properties to prove that any $3 \times 3$ matrix with linearly dependent columns has a zero determinant.

4.21 Prove the row scalar property for the function $D$ used in the proof of the product theorem.

4.22 Suppose $D$ is a function that transforms $n \times n$ matrices into numbers and satisfies the row scalar property. Let $A$ be an $n \times n$ matrix whose first row is $\mathbf{0}$. Prove that $D(A) = 0$. Does the same proof apply to other rows?

4.23 Prove Theorem 4.11 on page 257. Hint: Let $D(A) = \det(A')$ and make use of the Remark on page 248.

4.24 Let $A$ be an $n \times n$ invertible matrix. Prove that $\det A^{-1} = 1 / \det A$. (Think about the fact that $AA^{-1} = I$.)

4.25 ✓Two $n \times n$ matrices $A$ and $B$ are said to be similar if there is an invertible matrix $Q$ such that $A = QBQ^{-1}$. Prove that similar matrices have the same determinant.

4.26 Later we shall study $n \times n$ matrices with the property that $AA' = I$. What are the possible values of the determinant of such a matrix?

4.27 Let $A$ be an $n \times n$ matrix. By

$$B = \begin{bmatrix} 1 & \mathbf{0} \\ \mathbf{0} & A \end{bmatrix}$$

we mean the $(n + 1) \times (n + 1)$ matrix $B$, which has $B_{11} = 1$, all other entries in the first row and column equal to $0$, and $A$ is an $n \times n$ submatrix in the lower right-hand corner. Thus, for example, if

$$A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$$

then

$$
\begin{bmatrix} 1 & \mathbf{0} \\ \mathbf{0} & A \end{bmatrix} = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 2 \\ 0 & 3 & 4 \end{bmatrix}$$