
$L^k_{j,n-k} = c_{j,n-k}$ for $n - k < j \le n$. This is due to the fact that the only nonzero entry in both the $(n-k)$th column and the $(n-k)$th row of $L^{k-1}$ is $L^{k-1}_{n-k,n-k} = 1$. The final result is as claimed in the proposition.

## EXERCISES

- 3.100 For the following matrices $L, U,$ and $Y$, solve the system $AX = Y$ for $X$ where $A = LU$ by first finding a $Z$ such that $LZ = Y$ and then finding an $X$ such that $UX = Z$. (Note: It is not necessary to compute $A$.)
  - (a) ✓ $L = \begin{bmatrix} 1 & 0 & 0 & 0 \\ 1 & 1 & 0 & 0 \\ 2 & 0 & 1 & 0 \\ 1 & 1 & 1 & 1 \end{bmatrix}, U = \begin{bmatrix} 3 & 2 & 0 & 4 \\ 0 & 2 & 1 & 0 \\ 0 & 0 & 2 & 1 \\ 0 & 0 & 0 & 1 \end{bmatrix}, Y = \begin{bmatrix} 6 \\ 5 \\ 4 \\ 3 \end{bmatrix}$
  - (b) ✓ $L = \begin{bmatrix} 1 & 0 & 0 \\ 2 & 1 & 0 \\ 2 & 2 & 1 \end{bmatrix}, U = \begin{bmatrix} 2 & 1 & 0 & 1 \\ 0 & 1 & 1 & 2 \\ 0 & 0 & 1 & 1 \end{bmatrix}, Y = \begin{bmatrix} 3 \\ 2 \\ 1 \end{bmatrix}$
  - (c) $L = \begin{bmatrix} 1 & 0 & 0 \\ -1 & 1 & 0 \\ 2 & 0 & 1 \end{bmatrix}, U = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 2 & 1 \\ 0 & 0 & 1 \end{bmatrix}, Y = \begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix}$

- 3.101 Compute the $LU$ factorization for the following matrices.
  - (a) ✓ $\begin{bmatrix} 1 & 4 & -1 \\ 2 & 10 & 2 \\ 1 & 5 & 2 \end{bmatrix}$
  - (b) $\begin{bmatrix} 1 & 2 & 0 & 1 \\ 2 & 3 & 4 & 1 \\ 1 & 0 & 0 & 4 \\ 3 & 7 & 3 & 4 \end{bmatrix}$
  - (c) $\begin{bmatrix} 2 & 4 & 3 \\ 1 & 3 & 3 \\ 1 & 2 & 1 \end{bmatrix}$
  - (d) ✓ $\begin{bmatrix} 4 & 2 & 2 \\ 2 & 2 & 2 \\ 2 & 1 & 1 \end{bmatrix}$

- 3.102 Let $[U|B]$ be the second double matrix in Example 3.8 on page 185. Compute $A, B$. You should get $U$. Why? (See the proof of Theorem 3.12 on page 206.)

- 3.103 What would be the result if you were to repeat Exercise 3.102 for the fifth double matrix? Why? Can you state a theorem about the double matrices one gets in computing inverses?

- 3.104 A lower (or upper) triangular matrix is called unipotent if it has only 1's on the main diagonal. In Example 3.11 on page 207 in the text, find a diagonal matrix $D$, a lower triangular, unipotent matrix $L$, and an upper triangular, unipotent matrix $U$ such that $A = LDU$. This is called the $LDU$ factorization of $A$.

- 3.105 Prove that the $LDU$ factorization of an $n \times n$ invertible matrix $A$ is unique when it exists—that is, suppose that $A = LDU = L'D'U'$, where $L$ and $L'$ are lower triangular unipotent matrices, $U$ and $U'$ are upper triangular unipotent matrices, and $D$ and $D'$ are diagonal matrices. Prove that then $L = L'$, $U = U'$, and $D = D'$. [Hint: Note that $(L')^{-1}L = D'U'D^{-1}U^{-1}$. Explain why the matrix on the left is lower triangular unipotent and the matrix on the right is upper triangular. How can this be?]

- 3.106 Find a $3 \times 3$ permutation matrix $P$ such that for all $3 \times m$ matrices $A$ the matrix $PA$ is $A$ with its last two rows exchanged. Verify your answer by computing $PX$, where $X = [x_1, x_2, x_3]^t$.

- 3.107 Find a $3 \times 3$ permutation matrix $P$ such that for all $3 \times m$ matrices $A$ the matrix $PA$ is $A$ with its rows permuted according to the rule $R_1 \rightarrow R_2$, $R_2 \rightarrow R_3$, $R_3 \rightarrow R_1$. Verify your answer by computing $PX$, where $X = [x_1, x_2, x_3]^t$.

- 3.108 Redo Exercise 3.106 in the $4 \times 4$ case, suitably adapting the instructions.

- 3.109 Find a $4 \times 4$ permutation matrix $P$ such that for all $4 \times m$ matrices $A$ the matrix $PA$ is $A$ with $R_1$ and $R_3$ exchanged and $R_2$ and $R_4$ exchanged. Verify your answer by computing $PX$, where $X = [x_1, x_2, x_3, x_4]^t$.

- 3.110 Attempt to compute the $LU$ factorization for the matrix $A$:

$$A = \begin{bmatrix} 1 & 1 & 3 \\ 2 & 2 & 5 \\ 2 & 1 & 4 \end{bmatrix}$$

Compute the $LU$ factorization for $A'$, where $A'$ is $A$ with its last two rows exchanged. Finally, compute the $PLU$ factorization of $A$.

- 3.111 Write all $2 \times 2$ permutation matrices. (Note: $I$ is considered to be a permutation matrix.)

- 3.112 Write all six $3 \times 3$ permutation matrices. (Note: $I$ is considered to be a permutation matrix.)

- 3.113 These exercises refer to the permutation transformation $T : \mathbb{R}^5 \rightarrow \mathbb{R}^5$ defined by

$$T([x_1, x_2, x_3, x_4, x_5]^t) = [x_5, x_1, x_4, x_2, x_3]^t$$

  (a) Find a $5 \times 5$ permutation matrix $P$ such that, for all $X \in \mathbb{R}^5$, $T(X) = PX$.

  (b) The inverse transformation $T^{-1}$ satisfies

$$T^{-1}([x_5, x_1, x_4, x_2, x_3]^t) = [x_1, x_2, x_3, x_4, x_5]^t$$

Give a formula for

\( T^{-1}([y_1, y_2, y_3, y_4, y_5]^t) \)

Then find the \( 5 \times 5 \) matrix \( Q \) such that, for all \( Y \in \mathbb{R}^5 \), \( QY = T^{-1}(Y) \). Check that $QP = I$.

**Remark.** The preceding exercise demonstrates the general fact that the inverse of a permutation matrix is a permutation matrix. Roughly, this is true because the operation of rearranging the rows of a matrix can always be undone by putting the rows back into their original order. The permutation that puts them back into the original order is the **inverse permutation**. We will not describe this concept in detail.

## 3.4.1 Computer Projects

### EXERCISES

- 1. Would the designers of MATLAB have omitted the \( LU \) decomposition? Certainly not! Enter the matrix \( A \) from Example 1 in the text and give the command [L,U]=lu(A). MATLAB should respond almost immediately with the \( LU \) factorization.

- 2. We commented earlier that the \( LU \) factorization exists only if the matrix can be reduced without row interchanges. What would the lu command in MATLAB do if it came across a matrix that required row interchanges? To investigate this, enter a 3 x 3 upper triangular matrix into MATLAB. (Recall that a matrix is upper triangular if all the entries below the main diagonal are zero.) In order to avoid trivialities, make all the entries on or above the main diagonal nonzero. Call your matrix A. Let

| 0 | 1 | 0 |
|---|---|---|
| 1 | 0 | 0 |
| 0 | 0 | 1 |

In MATLAB, compute B=E*A. How are B and A related? The matrix \( E \) is called a permutation matrix. (See Exercise 3.113 on page 213.)

- 3. The matrix B computed in Exercise 2 cannot be row reduced without interchanging rows. Ask MATLAB to compute [L,U]=B. Note that the \( L \) you get is just the permutation matrix \( E \). Use this to explain why \( LU = B \).

- 4. Enter a 3 x 3 lower triangular, unipotent matrix into MATLAB. (Recall that a triangular matrix is unipotent if all the entries on the main diagonal are 1.) To avoid trivialities, make all the entries below the main diagonal nonzero. Call your matrix V. Let C=V*B, where B is as in Exercise 2 and then ask MATLAB to compute [L,U]=lu(C). Show that EL is lower triangular, where E is as above.

**Remark.** In general, in the MATLAB command [L,U]=lu(A), the L at least has the property that it becomes unipotent after interchanging a few rows. The U will always be upper triangular. It is a theorem that such a decomposition always exists.

- 5. Enter a new upper triangular matrix A and again let B = EA, where E is as in Exercise 2. Then, using the same V as in Exercise 4, compute [L,U]=lu(V*B). You should get the same L as before. Why? [Hint: Compute the LU decomposition for VE.]

## 3.5 THE MATRIX OF A LINEAR TRANSFORMATION

### Coordinates

When introducing Cartesian coordinates in the plane, we begin by choosing a point 0 to serve as the origin. We then put a horizontal and a vertical axis through 0 and choose a unit of measure on each axis. We plot points as indicated in Figure 3.11, left. In mathematics, one generally uses the same unit of measure on both axes, although in science it is often necessary to use different units.

As Figure 3.11 shows, we can also define coordinates using non perpendicular axes. Let X1 be the vector of unit length (measured in the units of measure on the A axis) pointing in the positive direction of the A axis and let X2 be similarly defined with respect to the B axis. According to Figure 3.11, if X has coordinate vector [x', y']' with respect to the A-B coordinate system, then

X = x'X1 + y'X2 (3.33)

Conversely, since X1 and X2 are noncollinear, they are linearly independent, and hence, they form a basis of R^2. Thus, every X in R^2 can be written as in equation (3.33). We can therefore define the coordinate vector of X to be that vector X' = [x', y']' for which equation (3.33) holds.

![](img/424a3dbd3bb34a79d970369378aa2955_236_0.png)
