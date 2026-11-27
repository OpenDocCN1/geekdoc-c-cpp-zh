
To explain this, suppose that

$$ A = \begin{bmatrix} 1 & 2 & 1 \\ 1 & 3 & 4 \\ 2 & 7 & 8 \end{bmatrix} \quad (3.24) $$

The general system we wish to solve is, then,

```
x_1 + 2x_2 + x_3 = y_1
x_1 + 3x_2 + 4x_3 = y_2
2x_1 + 7x_2 + 8x_3 = y_3
```

As in Section 3.3, we describe this system with the double matrix

$$ \begin{bmatrix} 1 & 2 & 1 \\ 1 & 3 & 4 \\ 2 & 7 & 8 \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \quad (3.25) $$

where the $3 \times 3$ matrix on the left is the matrix of coefficients for the $x_i$ and the one on the right is the matrix of coefficients for the $y_i$. We reduce this double matrix until the $3 \times 3$ matrix on the left is in echelon form:

$$ \begin{bmatrix} 1 & 2 & 1 \\ 0 & 1 & 3 \\ 0 & 3 & 6 \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\ -1 & 1 & 0 \\ -2 & 0 & 1 \end{bmatrix} \quad \begin{matrix} R_2 \rightarrow R_2 - R_1 \\ R_3 \rightarrow R_3 - 2R_1 \end{matrix} \quad (3.26) $$

$$ \begin{bmatrix} 1 & 2 & 1 \\ 0 & 1 & 3 \\ 0 & 0 & -3 \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\ -1 & 1 & 0 \\ 1 & -3 & 1 \end{bmatrix} \quad R_3 \rightarrow R_3 - 3R_2 \quad (3.27) $$

Let $U$ be the $3 \times 3$ matrix on the left of this double matrix and let $B$ be the one on the right. As explained in Section 3.3, the system $AX = Y$ is equivalent to the system $UX = BY$. Thus, for example, to solve

```
x_1 + 2x_2 + x_3 = 1
x_1 + 3x_2 + 4x_3 = 2
2x_1 + 7x_2 + 8x_3 = 3
```

we compute $B[1, 2, 3]^t = [1, 1, -2]^t$ and solve

```
x_1 + 2x_2 + x_3 = 1
x_2 + 3x_3 = 1
-3x_3 = -2
```

by back substitution, finding $x_3 = \frac{2}{3}, x_2 = -1, \text{and } x_1 = \frac{7}{3}$.

The idea just demonstrated, in principle, solves the problem with which we began this section. Every time the coefficient matrix \( A \) changes, we form the double matrix \( [A|I] \) and reduce until we have obtained a matrix of the form \( [U|B] \) where \( U \) is in echelon form. Then, \( X \) is found by solving the system

\( UX = BY \) (3.28)

There is, however, an additional improvement we can make to this procedure. Before describing it, however, we first note a few general features of the reduction process.

### Proposition 3.5

Let \( A \) be an \( m \times n \) matrix and let \( I \) be the \( m \times m \) identity matrix. Suppose that the double matrix \( [A|I] \) is row equivalent to the double matrix \( [U|B] \), where \( U \) is \( m \times n \) and \( B \) is \( m \times m \). Then \( B \) is invertible and \( A = B^{-1}U \).

*Proof.* Let \( X \in \mathbb{R}^n \) and let \( Y = AX \). From the preceding discussion, \( AX = Y \) implies \( UX = BY \)—that is, \( UX = BAX \). Since this holds for all \( X \in \mathbb{R}^n \), it follows (from the uniqueness of the matrix of a linear transformation that

\( U = BA \)

Furthermore, \( B \) is row equivalent to \( I \) and, hence, invertible. Our theorem follows by multiplying both sides of the above equation by \( B^{-1} \).

In Theorem 1.4 on page 49, we proved that an \( m \times n \) matrix \( A \) may be reduced to echelon form using a sequence of elementary row operations of the following form:

- Interchange two rows.
- Add a multiple of one row to a lower row—that is, transform the row \( R_i \) into \( R_i + cR_j \), where \( j < i \).
- Multiply one row by a nonzero constant.

We say that an \( m \times n \) matrix \( A \) is **type-2** if \( A \) may be brought into echelon using a sequence of operations of only type-2 above. The number \( c \) in 2 is referred to as the **multiplier**. A matrix will be type-2 if, in the reduction process, we never are forced to exchange two rows. The only situation in the Gaussian reduction process where we are *forced* to exchange rows is if we need to produce a nonzero entry in a pivot position. Thus, for example, the following matrix is not type-2:

$$ \begin{bmatrix} 1 & 0 & 2 & 3 \\ 0 & 0 & 1 & 2 \\ 0 & 0 & 1 & 2 \\ 0 & 1 & 2 & 4 \end{bmatrix} $$

Notice that applying a type-2 row operation to the identity matrix produces a lower triangular matrix with 1's on the main diagonal—that is, a **unipotent matrix**. More generally, applying operations of type-2 to lower triangular unipotent matrices produces lower triangular unipotent matrices. These comments lead to the following important theorem. The decomposition in Theorem 3.12 is referred to as the **LU decomposition** of A.

## Theorem 3.12 (LU Decomposition Theorem)

Let $A$ be an $m \times n$ type-2 matrix. Then there is an $m \times m$ lower triangular unipotent matrix $L$ and an $m \times n$ echelon matrix $U$ such that

$A = LU$

Proof. Let $U$ be an echelon form for $A$ obtained by applying a sequence of type-2 row operations to $A$. Then, from the preceding comments, the matrix $B$ in Proposition 3.5 is unipotent and invertible. Our theorem follows from Proposition 3.5 together with the observation that the inverse of a unipotent matrix is unipotent. (See Exercise 3.73 on page 192).

What makes the $LU$ decomposition so useful is that there is a way of computing $L$ as we reduce $A$ that does not require any more computations than just computing $U$ itself. To explain this, notice that from the proof of Theorem 3.12, $L = B^{-1}$, where $[U|B]$ is obtained by applying type-2 row operations to $[A|I]$. Elementary row operations are reversible. We could, if we wish, transform $[U|B]$ back into $[A|I]$ by applying the inverse row operations in reverse order. If we apply the same operations to the *triple* matrix $[U|B|L]$, we obtain $[A|I|L]$, where $L = B^{-1}$.

Specifically, for the matrix (3.24), $[U|I|L]$ is (from (3.27):

$$ \begin{bmatrix} 1 & 2 & 1 \\ 0 & 1 & 3 \\ 0 & 0 & -3 \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\ -1 & 1 & 0 \\ 1 & -3 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \quad (3.29) $$

which we transform to $[A|I|L]$ by doing the inverse operations to those indicated in (3.27) followed by those in (3.26). Note that the inverse of an operation of the form \(R_i \rightarrow R_i + cR_j\) is \(R_i \rightarrow R_i - cR_j\).

$$ \begin{bmatrix} 1 & 2 & 1 \\ 0 & 1 & 3 \\ 0 & 3 & 6 \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\ -1 & 1 & 0 \\ -2 & 0 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 3 & 1 \end{bmatrix} R_3 \rightarrow R_3 + 3R_2 $$

$$ \begin{bmatrix} 1 & 2 & 1 \\ 1 & 3 & 4 \\ 2 & 7 & 8 \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 0 \\ 2 & 3 & 1 \end{bmatrix} R_2 \rightarrow R_2 + 1R_1 \\ R_3 \rightarrow R_3 + 2R_1 $$

L is the matrix on the right—that is,

$$ L = \begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 0 \\ 2 & 3 & 1 \end{bmatrix} $$

Notice that each entry of L is one of the multipliers used in transforming [U|B|] into [A|L|], as indicated in bold in (3.4) and (3.5). Furthermore, the multiplier for the transformation \(R_3 \to R_3 + cR_j\) becomes the \((i, j)\) entry of L. Thus, for example, the transformation \(R_3 \to R_3 + 3R_2\) in (3.4) tells us that \(L_{32} = 3\). Similarly, the transformations \(R_2 \to R_2 + 1R_1\) and \(R_3 \to R_3 + 2R_1\) used in (3.4) tell us that \(L_{21} = 1\) and \(L_{31} = 2\), respectively. Finally, notice that the multipliers in (3.5) and (3.4) are just the negatives of those in (3.2) and (3.26). Hence, the nonzero, nondiagonal, entries of L are just the negatives of the multipliers used in reducing A to echelon form, provided that the echelon form was obtained using only type-2 row operations. Specifically, if the transformation \(R_i \to R_i + c_j R_j\) is one of the transformations used in reducing A, then \(L_{ij} = -c_j\). We will prove that these comments are valid in general shortly. However, we first consider another example.

## EXAMPLE 3.11

Compute the LU factorization for the matrix

$$ A = \begin{bmatrix} 1 & 2 & 1 \\ 2 & 1 & 1 \\ 1 & 3 & 2 \end{bmatrix} $$

Solution. We reduce A using only type-2 row operations, recording the negatives of the multipliers in the appropriate positions in L at each step:

$$ \begin{bmatrix} 1 & 2 & 1 \\ 0 & -3 & -1 \\ 0 & 1 & 1 \end{bmatrix} \quad R_2 \to R_2 - 2R_1, \quad L = \begin{bmatrix} 1 & 0 & 0 \\ 2 & 1 & 0 \\ 1 & 0 & 1 \end{bmatrix} $$

Now we are tempted to exchange rows 2 and 3. Row exchanges, however, are not type-2 operations. For similar reasons, we cannot divide row 2 by -3. Instead, we continue as follows:

$$ \begin{bmatrix} 1 & 2 & 1 \\ 0 & -3 & -1 \\ 0 & 0 & 2/3 \end{bmatrix} \quad R_3 \to R_3 + (1/3)R_2, \quad L = \begin{bmatrix} 1 & 0 & 0 \\ 2 & 1 & 0 \\ 1 & -1/3 & 1 \end{bmatrix} \quad (3.30) $$

The matrix on the left is U.
