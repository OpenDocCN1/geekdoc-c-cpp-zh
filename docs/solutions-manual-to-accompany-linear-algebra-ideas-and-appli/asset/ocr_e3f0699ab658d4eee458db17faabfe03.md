Since \(AX = 2X\) and \(AY = 4Y\), we see that

\(AB = -\frac{1}{2}AX + \frac{3}{2}AY = -\frac{1}{2}(2X) + \frac{3}{2}(4Y)\)

Multiplying both sides of this equation by \(A\) again produces

\(A^2B = -\frac{1}{2}(2AX) + \frac{3}{2}(4AY) = -\frac{1}{2}(2^2X) + \frac{3}{2}(4^2Y)\)

Repeating the same argument 10 times, we see that

\(A^{10}B = -\frac{1}{2}(2^{10}X) + \frac{3}{2}(4^{10}Y) = [1572352, 1573376]^t\) (5.5)

Thus, we have multiplied \(B\) by \(A\) 10 times without computing a single matrix product! We could just as easily multiply \(B\) by \(A\) 100 times.

A few general comments about the procedure just illustrated are in order. Notice that the matrix \(C\) from Example 5.2 may be written as

\(\begin{bmatrix} 3 - \lambda & 1 \\ 1 & 3 - \lambda \end{bmatrix} = \begin{bmatrix} 3 & 1 \\ 1 & 3 \end{bmatrix} - \begin{bmatrix} \lambda & 0 \\ 0 & \lambda \end{bmatrix} = A - \lambda I\)

For a general \(n \times n\) matrix \(A\), the equation \(AX = \lambda X\) may be written as \(AX = \lambda IX\), which is equivalent to

\((A - \lambda I)X = \mathbf{0}\) (5.6)

Thus, the \(\lambda\)-eigenspace is the nullspace of \(A - \lambda I\). In particular, eigenspaces of \(n \times n\) matrices are subspaces of \(\mathbb{R}^n\).

Just as in Example 5.2, we use determinants to determine the eigenvalues.

**Theorem 5.1** Let \(A\) be an \(n \times n\) matrix. Then \(\lambda\) is an eigenvalue for \(A\) if and only if \(p(\lambda) = 0\), where

\(p(\lambda) = \det(A - \lambda I)\)

The function \(p(\lambda)\) is a polynomial of degree \(n\) with lead coefficient \((-1)^n\) that is called the **characteristic polynomial** for \(A\).

**Proof.** Equation (5.6) has a nonzero solution \(X\) if and only if the nullspace of \(A - \lambda I\) is nonzero which, according to Theorem 2.20 on page 140, is equivalent to the noninvertibility of \(A - \lambda I\) which, in turn, is equivalent to \(\det(A - \lambda I) = 0\) (Theorem 4.8, page 255). That \(p(\lambda)\) is a polynomial of degree at most \(n\) with lead coefficient \((-1)^n\) follows from Exercise 4.11 on page 251. Our theorem follows. \(\square\)