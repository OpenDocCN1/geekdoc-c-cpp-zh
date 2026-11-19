
A(\text{adj}(A)) = [a_{ij}][c_{ij}] = \sum_{k=1}^n a_{ik}c_{kj} = \sum_{k=1}^n a_{ik}a'_{jk} =

\begin{bmatrix} |A| & 0 & \cdots & 0 \\ 0 & |A| & \cdots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \cdots & |A| \end{bmatrix} = |A|I.

## Corollary 2.6 If A is invertible, then A^{-1} = (1/|A|)adj(A).

Proof 2.29 This follows quite quickly from Theorem 2.24. Since A is assumed invertible, by Theorem 2.21, |A| \neq 0. Therefore, we can multiply the equation in Theorem 2.24 by 1/|A| to obtain

\frac{1}{|A|}\text{adj}(A) \cdot A = I = A \cdot \frac{1}{|A|}\text{adj}(A).

Therefore, by definition, \frac{1}{|A|}\text{adj}(A) is the inverse of A.

## Example 2.45 Refer to the previous example. One can compute that |A| = 12 and so by Corollary 2.6,

A^{-1} = \begin{bmatrix} 1/12 & 5/12 & -4/12 \\ -5/12 & -1/12 & 8/12 \\ 7/12 & -1/12 & -4/12 \end{bmatrix}.

One final comment before leaving the notion of the adjoint of a matrix. Corollary 2.6 yields a nice and easily remembered formula for computing the inverse of a 2 x 2 matrix: If A = \begin{bmatrix} a & b \\ c & d \end{bmatrix} then

A^{-1} = \begin{bmatrix} \frac{d}{|A|} & -\frac{b}{|A|} \\ -\frac{c}{|A|} & \frac{a}{|A|} \end{bmatrix}.

In other words, reverse the entries on the diagonal, negate the entries off the diagonal and divide all entries by |A|.

## Example 2.46 For A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}, |A| = -2 and

A^{-1} = \begin{bmatrix} \frac{4}{-2} & \frac{-2}{-2} \\ \frac{-3}{-2} & \frac{1}{-2} \end{bmatrix} = \begin{bmatrix} -2 & 1 \\ 3/2 & -1/2 \end{bmatrix}.

The last topic of this section is a new operation for elements of $\mathbb{R}^n$ (only for $n = 2$ or $3$) called the cross (or outer, or wedge, or vector) product.

## Definition 2.19 Let $u = [d, e, f]$ and $v = [g, h, i]$ be two vectors in $\mathbb{R}^3$. The cross product of $u$ and $v$, written $u \times v$ equals

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_122_0.png)

A simple mnemonic for remembering this formula is

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_122_1.png)

## Example 2.47 Let $u = [1, 2, 3]$ and $v = [-1, 0, 2]$. Then

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_122_2.png)

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_122_3.png)

The cross product can also be performed on vector in $\mathbb{R}^2$ by viewing these vectors as lying in the $xy$-plane of $\mathbb{R}^3$. i.e. for $u = [a, b]$ and $[c, d]$, $u \times v = [a, b, 0] \times [c, d, 0]$.

Below are some basic properties of cross product, the proofs of which we leave as exercises.

## Theorem 2.25 Let $u, v, w \in \mathbb{R}^3$ and $a \in \mathbb{R}$. Then

- i. $v \times u = -(u \times v)$.
- ii. $a(u \times v) = (au) \times v = u \times (av)$.
- iii. $u \times (v + w) = (u \times v) + (u \times w)$.
- iv. $(u + v) \times w = (u \times w) + (v \times w)$.
- v. $u \cdot (v \times w) = (u \times v) \cdot w$.
- vi. $u \times (v \times w) = (u \cdot w)v - (u \cdot v)w$.
- vii. $|u \times v| = |u||v| \sin \theta$ where $\theta$ is as it was defined in relation to the dot product.

There is a geometric interpretation of the cross product. One can show that $u \times v$ is a vector perpendicular to the plane containing the vectors $u$ and $v$ (see Figure 2.1). Using Theorem 2.25.vii, one can prove two additional geometric interpretations of the cross product.

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_123_0.png)

Figure 2.1 Geometric interpretation of cross product.

## Corollary 2.7 If \(u, v \in \mathbb{R}^3\), then

- i. \(|u \times v|\) represents the area of the parallelogram with sides \(u\) and \(v\).
- ii. \(u\) and \(v\) are parallel iff \(u \times v = 0\).

## EXERCISES

### 1. Consider the following linear system:

```
\begin{cases} 3x - y = -5 \\ 2x + 3y = 4 \end{cases}.
```

- a. Solve the system using Cramer's Rule.
- b. Solve the system using the inverse of the coefficient matrix.

### 2. Use Cramer's Rule to find the equation of the parabola \(y = x^2 + ax + b\) containing the points \((1, 2)\) and \((-1, 4)\).

### 3. Consider the following matrix:

```
A = \begin{bmatrix} -7 & 5 & 3 \\ 3 & -2 & -2 \\ 3 & -2 & -1 \end{bmatrix}.
```

- a. Find the \(A^{-1}\) using the Gaussian Elimination method.
- b. Find the $A^{-1}$ using the adjoint matrix given that the cofactor matrix is

$A' = \begin{bmatrix} -2 & -3 & 0 \\ -1 & & 1 \\ -4 & & -1 \end{bmatrix}$

### 4. Consider the following matrices:

$A = \begin{bmatrix} 1 & 2 & -1 \\ 3 & -1 & 2 \\ 1 & -2 & 0 \end{bmatrix} \qquad A' = \begin{bmatrix} 4 & 2 & -5 \\ 2 & 1 & \\ -5 & -7 & \end{bmatrix}$

Complete the entries of $A'$ and use it to find $A^{-1}$.

### 5. Consider the following matrix:

$A = \begin{bmatrix} 2 & 1 & 4 \\ 3 & 2 & 5 \\ 0 & -1 & 1 \end{bmatrix}$

- a. Calculate $|A|$ by expanding on a row or column.
- b. Use part a. to describe the solution set of the following linear system:

$\begin{cases} 2x + y + 4z = 3 \\ 3x + 2y + 5z = 4 \\ -y + z = 1 \end{cases}$

- c. Use Cramer's Rule to solve the system in part b.
- d. Use part a. to explain why $A^{-1}$ exists.
- e. Find $A^{-1}$ using the adjoint matrix.
- f. Use part e. to solve the system in part b.

### 6. Consider the following matrices:

$A = \begin{bmatrix} 2 & 1 \\ -3 & -2 \end{bmatrix} \qquad B = \begin{bmatrix} 1 \\ 0 \end{bmatrix}$

- a. Calculate $|A|$ and explain why $AX = B$ has a unique solution.
- b. Use Cramer's Rule to find the solution to $AX = B$.
- c. Explain why $A^{-1}$ exists and find $A^{-1}$ using the $2 \times 2$ formula given after Corollary 2.6.
- d. Use part c. to find the solution to $AX = B$.

### 7. Apply Cramer's Rule to find the equation of a parabola of the form \(y = x^2 + ax + b\) passing through the points \((2, 11/4)\) and \((-1, 7/4)\).

### 8. Repeat the previous exercise for the points \((-3, 47/6)\) and \((1, 7/6)\).

### 9. Consider the equation of the circle \(x^2 + y^2 + ay + b = 0\) where \(a\) and \(b\) are real numbers. We wish to find the equation of such a circle passing through the points \((-2, 3)\) and \((4, -1)\).

- a. Set up the system of equations for finding the circle.
- b. Solve the system in part a. using the inverse of the coefficient matrix.
- c. Solve the system in part a. using Cramer's Rule.

### 10. Consider the following matrices:

\(A = \begin{bmatrix} -4 & 7 & 6 \\ 3 & -5 & -4 \\ -2 & 4 & 3 \end{bmatrix} \qquad B = \begin{bmatrix} -2 \\ 0 \\ 1 \end{bmatrix}.\)

- a. Compute \(rk(A)\).
- b. Use part a. to decide whether or not \(A\) is invertible.
- c. What is the 1st row, 3rd column entry of \(\text{adj}(A)\)?
- d. Express \(A\) as a product of elementary matrices.
- e. Compute \(|A|\) by expanding on column 2.
- f. Compute \(|A|\) by row-reducing to an upper-triangular matrix.
- g. From any previous part, what can be said about the solution set of \(AX = B\)?
- h. Solve \(AX = B\) using the inverse of \(A\).

### 11. Repeat the previous exercise for the following matrices:

\(A = \begin{bmatrix} -7 & 5 & 3 \\ 3 & -2 & -2 \\ 3 & -2 & -1 \end{bmatrix} \qquad B = \begin{bmatrix} -2 \\ 0 \\ 1 \end{bmatrix}.\)

### 12. Consider the following matrix:

\(A = \begin{bmatrix} -1 & 2 & 2 \\ -2 & 4 & 2 \\ 4 & -9 & -6 \end{bmatrix}.\)

- a. Calculate \(|A|\) by expanding on a row or column.
- b. Use part a. to decide whether or not $A$ is invertible.
- c. Complete the adjoint matrix below:

\(\text{adj}(A) = \begin{bmatrix} -6 & -6 & * \\ -4 & -2 & -2 \\ 2 & * & 0 \end{bmatrix}\)

- d. Use parts a. and c. to find $A^{-1}$.
- e. Now find $A^{-1}$ using Gaussian Elimination.
- f. Use part d. to solve the following linear system:

\(\begin{cases} -x + 2y + 2z &= 1 \\ -2x + 4y + 2z &= -2 \\ 4x - 9y - 6z &= 1 \end{cases}\)

- g. Now use Cramer's Rule to solve the system in part f.

### 13. Consider the following matrix:

\(A = \begin{bmatrix} -3 & 6 & 4 \\ -2 & 4 & 2 \\ 4 & -7 & -8 \end{bmatrix}\)

- a. Find $rk(A)$.
- b. Use part a. to decide whether or not $A$ is invertible.
- c. Express $A$ as a product of elementary matrices.
- d. What is the 3rd row, 2nd column entry of adj($A$).
- e. Compute $|A|$ by expanding on column 2.
- f. Compute $|A|$ using elementary row operations.

### 14. Consider the following system of linear equations:

\(\begin{cases} 2x + y - z &= 3 \\ x - 2y + z &= -6 \\ -x + 2y - 2z &= 11 \end{cases}\)

- a. Compute the determinant of the coefficient matrix.
- b. From part a, what can be said about the solution set of the system? (explain)
- c. Use Cramer's Rule to solve the system.
- d. Use Gaussian Elimination to find $A^{-1}$.
