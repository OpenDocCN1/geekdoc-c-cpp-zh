
e. Given that you know $A'$ below, use the adjoint matrix to find $A^{-1}$.

$$A' = \begin{bmatrix} 2 & 1 & 0 \\ 0 & -5 & 0 \\ -3 & -5 \end{bmatrix}$$

f. Use part d or e. to solve the system.

## 15. Consider the following system of linear equations:

$$\begin{cases} 2x + y - z = 3 \\ x - 2y + z = -6 \\ -x + 2y - 2z = 11 \end{cases}$$

a. Use Cramer's Rule to find the value of z in the solution to the system.

b. Use $A'$ partially computed below to find $A^{-1}$.

$$A' = \begin{bmatrix} 2 & 1 & 0 \\ 0 & -5 & 0 \\ -3 & -5 \end{bmatrix}$$

## 16. Consider the following system of equations:

$$\begin{cases} 5x - 3y - 10z = -9 \\ 2x + 2y - 3z = 4 \\ -3x - y + 5z = -1 \end{cases}$$

a. Solve the system by the Gaussian Elimination Method.

b. Solve the system by using Cramer's Rule.

c. Solve the system by using the inverse of the coefficient matrix.

## 17. Compute $u \times v$ for each of the following pair of vectors:

$u = [1, -2, 3], v = [3, 0, -1] \in \mathbb{R}^3 \qquad u = [2, -3], v = [-3, 1] \in \mathbb{R}^2$

## 18. Let $A \in M_{nn}$. Prove the following facts related to adjoint:

- a. $A \text{ adj}(A) = 0_{nn}$ iff $A$ is not invertible.
- b. $\text{adj}(A^T) = \text{adj}(A)^T$.
- c. For $a \in \mathbb{R}$, we have $\text{adj}(aA) = a^{n-1}\text{adj}(A)$.
- d. $|\text{adj}(A)| = |A|^{n-1}$
- e. If $|A| = 1$, then $\text{adj}(\text{adj}(A)) = A$.
- f. If $|A| \neq 0$, then $rk(\text{adj}(A)) = n$.
- g. If \(|A| = 0\), then \(rk(A) + rk(\text{adj}(A)) \le n\).

## 19. Prove Theorem 2.25.

## 20. Prove Corollary 2.7.

## 2.11 APPLICATION: LU FACTORIZATION

Matrix factorizations or decompositions play an important role in numerical methods of computational linear algebra. They help in speeding up algorithms used in linear algebra such as solving linear systems, inverting a matrix or computing its determinant. One such decomposition is the LU factorization. In this section, we will describe this factorization as well as when and to what it applies. The LU factorization expresses a square matrix as a product of a unit lower triangular matrix times an upper triangular matrix, where a unit triangular matrix has ones on the diagonal.

### Example 2.48

Below we express a matrix \(A = LU\), where \(L\) is unit lower triangular and \(U\) is upper triangular. Shortly, we will see the algorithm for performing this factorization.

\[
\begin{bmatrix} 1 & -3 & 1 \\ 2 & -8 & -1 \\ -3 & 1 & 1 \end{bmatrix} = \begin{bmatrix} 1 & 0 & 0 \\ 2 & 1 & 0 \\ -3 & 4 & 1 \end{bmatrix} \begin{bmatrix} 1 & -3 & 1 \\ 0 & -2 & -3 \\ 0 & 0 & 16 \end{bmatrix}
\]

We will show that such a factorization is possible when one can row reduce a square matrix to an upper triangular matrix using only Type 3 elementary row operations, \(aR_i + R_j\). To prove this we need a lemma the proof of which is left as an exercise. We also point out that this is not always possible. For example, for the matrix \(\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}\) it is not possible (exercise).

### Lemma 2.8

The following statements about unit triangular matrices hold.

- 1. A finite product of unit lower (upper) triangular matrices is unit lower (upper) triangular.
- 2. The inverse of a unit lower (upper) triangular matrix is unit lower (upper) triangular.

Note first that the elementary matrix corresponding to an elementary row operation of the form \(aR_i + R_j\) with \(i < j\) is a unit lower triangular matrix (exercise). We can now prove the main result in this section.

### Theorem 2.26

Given a square matrix \(A\), suppose we can put \(A\) in upper triangular form \(U\) using only Type 3 elementary row operations, \(aR_i + R_j\). Then there exists a unit lower triangular matrix \(L\) such that \(A = LU\)

### Proof 2.30

By assumption $A$ row reduces to an upper triangular matrix $U$ using only Type 3 elementary row operations, say $op_1, op_2, \cdots, op_n$. Let $E_1, E_2, \cdots, E_k$ be the corresponding elementary matrices. By Theorem 2.9, $U = E_k \cdots E_2 E_1 A$ and so $A = (E_k \cdots E_2 E_1)^{-1} U$. Since each elementary matrix is unit lower triangular and by Lemma 2.8, $L = (E_k \cdots E_2 E_1)^{-1}$ is unit lower triangular.

Although Theorem 2.26 is a constructive proof and gives an algorithm for performing the LU factorization, one more observation is needed to create a more efficient algorithm for LU factorization.

Recall that the inverse operation for $aR_i + R_j$ is $-aR_i + R_j$ and the corresponding elementary matrices will have the value $a$ for its $jth$ entry and $-a$ in its $jth$ entry. Furthermore, multiplying two such elementary matrices of the form $aR_i + R_j$ and $bR_j + R_j$ with $\{i, j\} \neq \{i', j'\}$ as sets results in a matrix with $a$ in the $jth$ entry and $b$ in the $j'th$ entry. Therefore, it is easy to determine $L$ by simply negating. An example will make this clear.

### Example 2.49

Let's revisit Example 2.48 with

$A = \begin{bmatrix} 1 & -3 & 1 \\ 2 & -8 & -1 \\ -3 & 1 & 1 \end{bmatrix} \xrightarrow{-2R_1+R_2} \begin{bmatrix} 1 & -3 & 1 \\ 0 & -2 & -3 \\ -3 & 1 & 1 \end{bmatrix}$

$\xrightarrow{3R_1+R_3} \begin{bmatrix} 1 & -3 & 1 \\ 0 & -2 & -3 \\ 0 & -8 & 4 \end{bmatrix} \xrightarrow{-4R_2+R_3} \begin{bmatrix} 1 & -3 & 1 \\ 0 & -2 & -3 \\ 0 & 0 & 16 \end{bmatrix} = U.$

Notice, we achieved the upper triangular matrix $U$ performing only elementary row operations of Type 3. Furthermore,

$L = \begin{bmatrix} 1 & 0 & 0 \\ 2 & 1 & 0 \\ -3 & 4 & 1 \end{bmatrix} .$

Having introduced the LU factorization we now show how it can be useful in several numerical methods. First, we use it to solve square linear systems with a unique solution. Here is the general algorithm. Given a linear system $AX = B$ with LU factorization $A = LU$,

- 1. Solve $LX = B$ by forward substitution. Call that solution $B_0$.
- 2. Solve $UX = B_0$ by back substitution. Call that solution $X_0$.
- 3. Then $X_0$ is the solution to $AX = B$, since

$AX_0 = (LU)X_0 = L(UX_0) = LB_0 = B.$

### Example 2.50

Consider the linear system

\[
\begin{cases}
x - 3y + z = 1 \\
2x - 8y - z = -2 \\
-3x + y + z = 0
\end{cases}
\]

The coefficient matrix for this system is the matrix A from Example 2.48. We have already found the LU factorization with

\[
L = \begin{bmatrix} 1 & 0 & 0 \\ 2 & 1 & 0 \\ -3 & 4 & 1 \end{bmatrix} \quad \text{and} \quad U = \begin{bmatrix} 1 & -3 & 1 \\ 0 & -2 & -3 \\ 0 & 0 & 16 \end{bmatrix}
\]

Following the steps in the algorithm we first solve by forward substitution

\[
\begin{cases}
x = 1 \\
2x + y = -2 \\
-3x + 4y + z = 0
\end{cases}
\]

Since x = 1, we have y = -2 - 2x = -4 and so z = 3x - 4y = 19. Therefore, the solution is x = 1, y = -4 and z = 19. Now solve by back substitution

\[
\begin{cases}
x - 3y + z = 1 \\
-2y - 3z = -4 \\
16z = 19
\end{cases}
\]

Since z = 19/16, we have -2y = -4 + 3z = 7/16 and so y = 7/32. Then x = 1 + 3y - z = 15/32. Therefore, the solution is x = 15/32, y = 7/32 and z = 19/16 which is also the solution to the original system.

We can also compute the determinant easily with the LU factorization, for if A = LU, then |A| = |L||U| = |U| and |U| is obtained by multiplying together its diagonal entries.

### Example 2.51

Consider again the matrix A from Example 2.48 with LU factorization

\[
L = \begin{bmatrix} 1 & 0 & 0 \\ 2 & 1 & 0 \\ -3 & 4 & 1 \end{bmatrix} \quad \text{and} \quad U = \begin{bmatrix} 1 & -3 & 1 \\ 0 & -2 & -3 \\ 0 & 0 & 16 \end{bmatrix}
\]

Then |A| = |U| = (1)(-2)(16) = -32.

Finally, we can use the LU factorization to find the inverse of a matrix. Indeed, if A = LU, then A^-1 = U^-1 L^-1 and we can immediately obtain L^-1 simply by negating its entries below the diagonal. Therefore, we are reduced to finding the inverse of U

which is an easier problem since it is upper triangular, thus making the Gaussian elimination quicker.

### Example 2.52

Consider again the matrix $A$ from Example 2.48 with LU factorization

\[ L = \begin{bmatrix} 1 & 0 & 0 \\ 2 & 1 & 0 \\ -3 & 4 & 1 \end{bmatrix} \quad \text{and} \quad U = \begin{bmatrix} 1 & -3 & 1 \\ 0 & -2 & -3 \\ 0 & 0 & 16 \end{bmatrix} . \]

Then

\[ L^{-1} = \begin{bmatrix} 1 & 0 & 0 \\ -2 & 1 & 0 \\ 3 & -4 & 1 \end{bmatrix} . \]

To find \( U^{-1} \), we now reduce

\[ \left[ \begin{array}{ccc|ccc} 1 & -3 & 1 & 1 & 0 & 0 \\ 0 & -2 & -3 & 0 & 1 & 0 \\ 0 & 0 & 16 & 0 & 0 & 1 \end{array} \right] , \text{ which reduces to } \left[ \begin{array}{ccc|ccc} 1 & 0 & 0 & 1 & -3/2 & -11/32 \\ 0 & 1 & 0 & 0 & -1/2 & -3/32 \\ 0 & 0 & 1 & 0 & 0 & 1/16 \end{array} \right] . \]

Therefore,

\[ A^{-1} = \begin{bmatrix} 1 & -3/2 & -11/32 \\ 0 & -1/2 & -3/32 \\ 0 & 0 & 1/16 \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\ -2 & 1 & 0 \\ 3 & -4 & 1 \end{bmatrix} = \begin{bmatrix} 7/32 & -1/8 & -11/32 \\ -1/32 & -1/8 & -3/32 \\ 11/16 & -1/4 & 1/16 \end{bmatrix} . \]

## EXERCISES

- 1. If possible, compute the LU factorization for each matrix.
  - a. \( A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} \)
  - b. \( B = \begin{bmatrix} 1 & -1 & 1 \\ 4 & 2 & 5 \\ 3 & 1 & 4 \end{bmatrix} \)
  - c. \( C = \begin{bmatrix} 2 & -4 & 0 \\ 1 & -2 & 1 \\ 1 & 0 & 2 \end{bmatrix} \)
  - d. \( D = \begin{bmatrix} 1 & 2 & 1 & -1 \\ 3 & 3 & 0 & 1 \\ 2 & 7 & -1 & 1 \\ -2 & 1 & 1 & 0 \end{bmatrix} \)
