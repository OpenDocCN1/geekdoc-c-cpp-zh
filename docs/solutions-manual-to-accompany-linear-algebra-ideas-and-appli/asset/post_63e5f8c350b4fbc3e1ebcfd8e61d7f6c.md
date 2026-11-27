
where each $J_j^i$ is a Jordan block having $\lambda_i$ as its diagonal entry. The size of $J_j^i$ is the length of the jth chain in the chain basis for $\mathbb{K}^{n_i}(A, \lambda_i)$ and $k_i$ is the number of distinct chains occurring in this chain basis. In particular, the sizes of the $J_j^i$ are nondecreasing as j increases.

Proof. Let

$X_i^k = (A - \lambda_i I)^{n_i - k} Y_i, \quad 1 \le k \le n_i$

Then, as an ordered basis,

$B = \{ X_1^1, \dots, X_1^{n_1}, X_2^1, \dots, X_2^{n_2}, \dots, X_k^1, \dots, X_k^{n_k} \}$

Let $Q_i$ be the $n \times n_i$ matrix $Q_i = [X_i^1, \dots, X_i^{n_i}]$ so that, as a partitioned matrix,

$Q = [Q_1, \dots, Q_k]$

For $M$ as above,

$QM = [Q_1 J_1, \dots, Q_k J_k]$

From (7.24),

$Q_i J_{ii} = [X_i^1, X_i^2, \dots, X_i^{n_i}] J_{ii}
= [\lambda_i X_i^1, \lambda_i X_i^2 + X_i^1, \dots, \lambda_i X_i^{n_i} + X_i^{n_i-1}]$

On the other hand $AQ = [AQ_1, \dots AQ_k]$ and

$AQ_i = [AX_i^1, AX_i^2, \dots, AX_i^{n_i}]
= [\lambda_i X_i^1, \lambda_i X_i^2 + X_i^1, \dots, \lambda_i X_i^{n_i} + X_i^{n_i-1}]$

Comparing (7.25) and (7.26) proves $AQ = QM$, proving our theorem.

Remark. From Theorem 7.2, changing the order of the $\lambda_i$, will permute the $M_i$. The canonical form is otherwise unique; for a given ordering of the eigenvalues, any two chain bases, when ordered as stated, will yield the same canonical form. We will not prove this fact.

Once we know the eigenvalues of $A$ and the degrees of the generators of the chain basis, we can write down the Jordan form with essentially no work.

## EXAMPLE 7.7

The matrix A has the following properties:

- 1. The characteristic polynomial of A is \(p_A(x) = (x - 2)^3(x + 1)^4(x - 5)\).
- 2. The dimensions of the \(\lambda = 2, -1, 5\) eigenspaces are, respectively, 1, 2, and 1.
- 3. All elements of \(\mathbb{K}^8(A, -1)\) have degree at most 2.

Find the Jordan form M of A where the eigenvalues are listed in the order 2, -1, 5.

### Solution.

Note that the degree of \(P_A\) is \(3 + 1 + 4 = 8\), implying that A has size \(8 \times 8\). To find M, we consider each eigenvalue separately:

$\lambda = 2$: From Theorem 7.1 on page 431, $\dim \mathbb{K}^8(A, 2) = 3$. Since every chain ends in an eigenvector, and the dimension of the eigenspace is given as 1, there is only one chain, and hence the first Jordan block is

![](img/424a3dbd3bb34a79d970369378aa2955_463_0.png)

From Theorem 7.1 on page 431, $\dim \mathbb{K}^8(A, -1) = 4$. Since every chain ends in an eigenvector, and the dimension of the eigenspace is given as 2, there are two chains in the basis each of which has length at most 2. (The maximum degree is 2.) Hence, we have two chains of length 2, implying that we have two Jordan blocks of size \(2 \times 2\):

![](img/424a3dbd3bb34a79d970369378aa2955_463_1.png)

$\lambda = 5$: The eigenspace is one-dimensional and the multiplicity is 1. Hence there is one chain of length 1 and $J_{44} = [5]$.

Our final answer is

![](img/424a3dbd3bb34a79d970369378aa2955_463_2.png)

We require two additional results to finish this section, both of which are left as exercises.

Proposition 7.4 Let the assumptions be as in Theorem 7.1 on page 431. Suppose $X_i \in \mathbb{K}^n(A, \lambda_i), 1 \le i \le m$, where the $\lambda_i$ are distinct—i.e., $\lambda_i \neq \lambda_j$ if $i \neq j$. Then $X_1 + \cdots + X_m = 0$ (7.27) implies that $X_i = 0$ for all $i$.

Corollary 7.1 The set $B$ from (7.22) on page 438 is a basis for $\mathbb{K}^n$.

## True-False Questions: Justify your answers.

- 7.1 A has characteristic polynomial $p_A = (\lambda - 1)(\lambda - 2)^3$. If $A$ is not diagonalizable, then $A$ has an order 3 generalized eigenvector.
- 7.2 A has characteristic polynomial $p_A = -(\lambda - 1)^3(\lambda - 2)^3$. If $A$ has no order 3 generalized eigenvectors, then $A$ has at least three linearly independent eigenvectors.
- 7.3 A has characteristic polynomial $p_A = \lambda^6(\lambda - 1)(\lambda - 2)^3$. Then the dimension of the nullspace of $A^6$ can be at most 3.
- 7.4 A has characteristic polynomial $p_A = \lambda^6(\lambda - 1)(\lambda - 2)^3$. Then the rank of $A^6$ is 4.
- 7.5 A has characteristic polynomial $p_A = \lambda^2(\lambda - 1)(\lambda - 2)$. Then $A^2$ is diagonalizable.
- 7.6 A has characteristic polynomial $p_A = (\lambda - 2)^2$. Then $A^2$ is diagonalizable.
- 7.7 A has characteristic polynomial $p_A = -\lambda^2(\lambda - 1)^3(\lambda - 2)^2$. If $A$ has an order 3 generalized eigenvector, then the $\lambda = 1$ eigenspace is one-dimensional.

## EXERCISES

- 7.12 For each of the matrices $A$ in Exercise 7.1 on page 429 find a Jordan canonical form $J$ and a matrix $Q$ such that $A = QJQ^{-1}$. $\checkmark$ ((a), (e), (g))
- 7.13 Find a Jordan canonical form $M$ and a matrix $Q$ such that $Q^{-1}AQ = M$ for the matrix $A$ in Example 7.1 on page 421.
- 7.14 Let $A$ be an $8 \times 8$ matrix with $p_A(x) = (x - 3)^3(x - 4)(x - 6)^4$. Below, we provide the orders $n_i$ for the generators of the chain bases for the $\lambda = 3$ and $\lambda = 6$ eigenspaces. Use this data to find a Jordan canonical form for $A$.
  - (a) $\checkmark \lambda = 3$: orders $n_1 = 3, \lambda = 6$: orders $n_1 = 3, n_2 = 1$.
  - (b) $\lambda = 3$: orders $n_1 = 1, n_2 = 2, \lambda = 6$: orders $n_1 = 2, n_2 = 1, n_3 = 1$.
  - (c) $\lambda = 3$: orders $n_1 = 2, n_2 = 1, \lambda = 6$: order $n_1 = 4$.
  - (d) $\lambda = 3$: orders $n_1 = n_2 = n_3 = 1, \lambda = 6$: orders $n_1 = 3, n_2 = 1$.
- 7.15 Let $A$ be a matrix with $p_A(x) = -(-x - 2)^5$. Write all possible Jordan canonical forms for $A$.
- 7.16 Let A be a 5 x 5 matrix such that $A^3 = 0$ but $A^2 \neq 0$. Write all possible Jordan canonical forms for A.
- 7.17 Let A be a matrix with $p_A(x) = (x-2)^2(x-4)^2$. Write all possible Jordan canonical forms for A where the eigenvalues are ordered 2, 4.
- 7.18 $\checkmark$ Prove Proposition 7.4 on page 443.
- 7.19 $\checkmark$ Use Proposition 7.4 on page 443 to prove Corollary 7.1 on page 443.
- 7.20 The purpose of the following exercise is to demonstrate that computing powers of matrices in Jordan form is relatively simple. Let

$$A = \begin{bmatrix} 0 & 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 \end{bmatrix}, B = \begin{bmatrix} 0 & 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 & 0 \end{bmatrix}$$

  - (a) Compute $A^n$ for $n = 2, 3, 4, 5$.
  - (b) Use formula (7.7) on page 423 to derive the following equality:

$$\begin{bmatrix} \lambda & 1 & 0 & 0 & 0 \\ 0 & \lambda & 1 & 0 & 0 \\ 0 & 0 & \lambda & 1 & 0 \\ 0 & 0 & 0 & \lambda & 1 \\ 0 & 0 & 0 & 0 & \lambda \end{bmatrix}^5 = \begin{bmatrix} \lambda^5 & 5\lambda^4 & 10\lambda^3 \\ 0 & \lambda^5 & 5\lambda^4 \\ 0 & 0 & \lambda^5 \end{bmatrix}$$

  - (c) Compute $B^n$ for $n = 2, 3, 4, 5, 6$.
  - (d) Use formula (7.7) on page 423 to derive the following equality:

$$\begin{bmatrix} \lambda & 1 & 0 & 0 & 0 \\ 0 & \lambda & 1 & 0 & 0 \\ 0 & 0 & \lambda & 1 & 0 \\ 0 & 0 & 0 & \lambda & 1 \\ 0 & 0 & 0 & 0 & \lambda \end{bmatrix}^5 = \begin{bmatrix} \lambda^5 & 5\lambda^4 & 10\lambda^3 & 10\lambda^2 & 5\lambda \\ 0 & \lambda^5 & 5\lambda^4 & 10\lambda^3 & 10\lambda^2 \\ 0 & 0 & \lambda^5 & 5\lambda^4 & 10\lambda^3 \\ 0 & 0 & 0 & \lambda^5 & 5\lambda^4 \\ 0 & 0 & 0 & 0 & \lambda^5 \end{bmatrix}$$

  - (e) $\checkmark$ Use the answers to parts (a) and (b) to compute $C^5$ where $C$ is as below.

$$C = \begin{bmatrix} 2 & 1 & 0 & 0 & 0 & 0 & 0 & 0 \\ 0 & 2 & 1 & 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 2 & 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 2 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & -1 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 & -1 & 1 & 0 \\ 0 & 0 & 0 & 0 & 0 & 0 & -1 & 1 \\ 0 & 0 & 0 & 0 & 0 & 0 & 0 & -1 \end{bmatrix}$$

## The Cayley-Hamilton Theorem

- 7.21 Suppose that the characteristic polynomial of A is \( P_A(\lambda) = \lambda^3(\lambda - 1)^5 \).
  - (a) Prove that \( A(A - I) = (A - I)A \).
  - (b) Prove that \( A^3(A - I)^5 X = \mathbf{0} \) for all \( X \in \mathbb{K}^8(A, 0) \).
  - (c) Prove that \( A^3(A - I)^5 X = \mathbf{0} \) for all \( X \in \mathbb{K}^8(A, 1) \).
  - (d) Prove that \( A^3(A - I)^5 = \mathbf{0} \).

- 7.22 Suppose that A is an \( n \times n \) matrix and \( P_A(\lambda) = \pm(\lambda - \lambda_1)^{y_1}(\lambda - \lambda_2)^{y_2} ... (\lambda - \lambda_k)^{y_k} \). Prove that

\(\pm(A - \lambda_1 I)^{y_1}(A - \lambda_2 I)^{y_2} ... (A - \lambda_k I)^{y_k} = \mathbf{0}\)

Remark. The result just proved is the Cayley-Hamilton theorem, which states that \( P_A(A) = \mathbf{0} \).

## CHAPTER SUMMARY

In this chapter we completed, and extended, the discussions of eigenvectors and diagonalization begun in Chapter 5. Let A be an \( n \times n \) matrix and \( \lambda \in \mathbb{K} \) where \( \mathbb{K} \) can be either \( \mathbb{R} \) or \( \mathbb{C} \). A \( \lambda \)-eigenvector X for A is an element of \( \mathbb{K}^n \) such that \( (A - \lambda I)X = \mathbf{0} \); X is a \( \lambda \) generalized eigenvector if there is an n such that \( (A - \lambda I)^n X = \mathbf{0} \). For A generalized eigenvectors to exist, \( \lambda \) must be an eigenvalue of A.

The main result of this chapter is Theorem 7.1 on page 431 which asserts, among other things, that if all of the eigenvalues of A belong to \( \mathbb{K} \), then there is a basis of \( \mathbb{K}^n \) with each basis element being a generalized eigenvector for A. One important consequence is that we can use such a basis to compute \( A^k \). This computation is particularly simple if we use a *chain basis*. [See formula (7.9) on page 423 and the supporting work.]

In the diagonalizable case, there exists \( n \times n \) matrices Q and J,Q invertible and J diagonal, such that \( A = QJQ^{-1} \). In the general case, according to Theorem 7.2 on page 440, the same is true except that now J is upper triangular, bidiagonal, with the second diagonal entries equal to 0 or 1. In either case, the diagonal entries of D are the eigenvalues of A. The matrix Q is just the matrix whose columns are the elements of some chain basis for A. The matrix J is the **Jordan canonical form** for A.
