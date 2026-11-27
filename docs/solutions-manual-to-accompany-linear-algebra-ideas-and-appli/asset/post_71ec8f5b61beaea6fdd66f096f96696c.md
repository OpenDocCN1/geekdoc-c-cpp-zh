
of negative numbers. It is one of the most surprising and useful facts of mathematics that once we are able to form square roots of negative numbers, we can (in principle) factor any polynomial. This result is called the fundamental theorem of algebra.

### Theorem 5.6 (Fundamental Theorem of Algebra). Every polynomial p(x) of degree n with complex coefficients has a unique factorization of the form

```
p(x) = a(x - r_1)^{n_1}(x - r_2)^{n_2} \dots (x - r_k)^{n_k}
```

where the n_i are natural numbers, a and r_i are complex numbers, and

```
n = n_1 + n_2 + \dots + n_k
```

A few comments are necessary. First, any real number, such as 2, is also a complex number: 2 = 2 + 0i. Hence, the theorem does not deny the possibility that all the roots are real. Similarly, the theorem is valid for polynomials with real coefficients as well.

The concepts of complex eigenvectors and complex eigenvalues are defined just as in the case of real numbers. We define C^n = M_n(n, 1).

### Definition 5.4 Let A be a complex n x n matrix. A nonzero element X in C^n such that

```
AX = \lambda X
```

for some scalar \lambda is called a *complex eigenvector* for A. The scalar \lambda is called the corresponding *complex eigenvalue*.

The complex eigenvalues are the complex roots of the characteristic polynomial p(\lambda) = det(A - \lambda I). One consequence of the fundamental theorem of algebra is that the characteristic polynomial of any n x n matrix A always has at least one complex root. It follows that A must therefore have at least one eigenvalue. Thus, we conclude:

### Theorem 5.7 Every n x n matrix A has at least one (possibly complex) eigenvalue.

Notice that the eigenvalues for the matrix A from Example 5.10 were 1 + \sqrt{3}i and 1 - \sqrt{3}i. Recall that for a complex number z = a + bi the *complex conjugate* is

```
\bar{z} = a - bi
```

Thus, the two eigenvalues are conjugate to each other. The corresponding eigenvectors are also conjugate:

```
\overline{\begin{bmatrix} \sqrt{3}i \\ 1 \end{bmatrix}} = \begin{bmatrix} -\sqrt{3}i \\ 1 \end{bmatrix}
```

(If A = [a_{ij}] is a matrix with complex entries, then we define \bar{A} = [\bar{a}_{ij}].)

The eigenvalues and eigenvectors for real matrices always occur in conjugate pairs. To prove this, let A be a real matrix and let \(\lambda\) be an eigenvalue for A. Then there is a complex vector X such that

```
\(\lambda X = AX\)
```

For all complex numbers z and w, \(\overline{z} \overline{w} = \overline{zw}\). This extends to matrices as

```
\(\overline{A} \overline{B} = \overline{AB}\) (5.24)
```

Hence,

```
\(\overline{\lambda} \overline{X} = \overline{AX} = A\overline{X} = \overline{A} \overline{X} = A\overline{X}\)
```

The last equality follows because A is real. This shows that \(\overline{X}\) is an eigenvector for A corresponding to the eigenvalue \(\overline{\lambda}\), as claimed.

Remark. Theorem 5.5 on page 289 holds for complex eigenvectors and eigenvalues with \(\mathbb{R}^n\) replaced with \(\mathbb{C}^n\).

## Complex Vector Spaces

We commented that the laws of matrix algebra are the same for real and complex matrices. It follows that all of the vector space properties (Theorem 1.1 on page 12) hold for \(\mathbb{C}^n\), where now “scalar” means “complex number.” Hence \(\mathbb{C}^n\) is a **complex vector space**, meaning that it satisfies the requirements of Definition 1.6 on page 14 where now “scalar” means “complex number.” \(\mathbb{C}^n\) is also a real vector space since we can in particular multiply elements of \(\mathbb{C}^n\) by real numbers.

In a complex vector space, the concepts of linear combination, linear independence, span, and basis are defined exactly as before (Definition 1.3 on page 8, Definition 1.4 on page 8, and Definition 2.2 on page 104), except that now the scalars can be complex. Thus, for example, in \(\mathbb{C}^2\), the set \(\{[1 + i, 2]', [2 - 2i]'\}\) is complex linearly dependent because

```
\([2, 2 - 2i]' = (1 - i)[1 + i, 2]'\)
```

This set is linearly independent in the sense of real vector spaces; there are no real numbers r such that

```
\([2, 2 - 2i]' = r[1 + i, 2]'\)
```

The set \(B = \{[1, 0]', [0, 1]'\}\) spans \(\mathbb{C}^2\) as a complex vector space since for all \(z, w \in \mathbb{C}\)

```
\([z, w]' = z[1, 0]' + w[0, 1]'\)
```

In fact $\mathcal{B}$ is a complex basis for $\mathbb{C}^2$ since it is clearly independent; hence the complex dimension of $\mathbb{C}^2$ is 2. $\mathcal{B}$ does not span $\mathbb{C}^2$ as a real vector space. For example, there are no real numbers $x$ and $y$ such that

$[i, 0]^t = x[1, 0]^t + y[0, 1]^t$

The set

$\mathcal{B}' = \{[1, 0]^t, [0, 1]^t, [i, 0]^t, [0, i]^t\}$ (5.25)

spans $\mathbb{C}^2$ as a real vector space. This set is in fact a real basis for $\mathbb{C}^2$. Hence, the dimension of $\mathbb{C}^2$ as a real vector space is 4. This illustrates a general theorem; the real dimension of a complex vector space is always twice its complex dimension.

A complex linear transformation $T$ between complex vector spaces $\mathcal{V}$ and $\mathcal{W}$ is a mapping $T : \mathcal{V} \to \mathcal{W}$ satisfying the requirements of Definition 3.3 on page 152 where "scalar" now means "complex number". Any $m \times n$ complex matrix $A$ gives rise to a complex linear transformation $T_A : \mathbb{C}^n \to \mathbb{C}^m$ defined by formula (3.2) on page 151.

## EXERCISES

- 5.44 Compute $AB$ and $BA$ for the matrices $A$ and $B$.

$A = \begin{bmatrix} 1+i & 2i \\ 2 & 3i \end{bmatrix}, \quad B = \begin{bmatrix} -i & 3 \\ 2+i & 4i \end{bmatrix}$

- 5.45 For the matrix $A$ below, find complex matrices $Q$ and $D$ where $D$ is diagonal such that $A = QDQ^{-1}$. Use your answer to find $A^{20}$. (Use a calculator to approximate the answer.)

$A = \begin{bmatrix} 1 & -4 \\ 1 & 1 \end{bmatrix}$

- 5.46 Find all eigenvalues for the following matrix $A$:

$A = \begin{bmatrix} 2 & 3 & 6 \\ 6 & 2 & -3 \\ 3 & -6 & -2 \end{bmatrix}$

It might help to know that $-7$ is one eigenvalue.

- 5.47 Consider the transformation $T : \mathbb{C} \to \mathbb{C}$ given by $T(z) = (2 + 3i)z$. We commented that we may interpret the complex numbers as being $\mathbb{R}^2$. Thus, we may think of $T$ as transforming $\mathbb{R}^2$ into $\mathbb{R}^2$. Explicitly, for example, $T$ transforms the point $[1, 2]^t$ into $[-4, 7]^t$ since $(2 + 3i)(1 + 2i) = -4 + 7i$. Show that as a transformation of $\mathbb{R}^2$ into $\mathbb{R}^2$, $T$ is linear. Find a real $2 \times 2$ matrix $A$ such that $T = T_A$. Find all eigenvalues of this matrix.

- 5.48 Repeat Exercise 5.47 with $a + bi$ in place of $2 + 3i$.

- 5.49 Compute the eigenvalues and eigenvectors for the rotation matrix

$$R_\theta = \begin{bmatrix} \cos \theta & \sin \theta \\ -\sin \theta & \cos \theta \end{bmatrix}$$

- 5.50 Prove that, for all complex numbers $z$ and $w$, $\overline{zw} = \overline{z} \cdot \overline{w}$. Use this to prove formula (5.24) on page 303 in the text.

- 5.51 Prove that the set $\mathcal{B}'$ in formula (5.25) on page 304 is a basis for $\mathbb{C}^2$ considered as a real vector space.

- 5.52 Prove that the dimension of $\mathbb{C}^n$ considered as a real vector space is $2n$.

- 5.53 Let $\mathcal{V}$ be a complex vector space which is $n$-dimensional as a complex vector space. Prove that the dimension of $\mathcal{V}$ considered as a real vector space is $2n$.

- 5.54 Let $A$ be a real $n \times n$ matrix and let $X \in \mathbb{C}^n$. Write $X = U + iV$, where $U$ and $V$ are elements of $\mathbb{R}^n$. Show that $X$ is an eigenvector for $A$ corresponding to the eigenvalue $\lambda = c + id$ if and only if both of the following equations hold:

$$AU = cU - dV$$
$$AV = dU + cV$$

- 5.55 Let $A$ be a complex $n \times n$ matrix and let $X \in \mathbb{C}^n$ be a complex eigenvector for $A$ with eigenvalue $\lambda$. Show that $\overline{X}$ is an eigenvector for $A$. What is the corresponding eigenvalue?

- 5.56 Let $p(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_0$, where the $a_i$ are real numbers. Show that if $\alpha$ is a complex root of $p(x)$, then so is $\overline{\alpha}$. Use this fact to prove that if $\lambda$ is an eigenvalue for a real $n \times n$ matrix $A$, then so is $\overline{\lambda}$. (Note: text says "if A is an eigenvalue" but context implies lambda)

- 5.57 Prove that a real $3 \times 3$ matrix must have at least one real eigenvalue.

- 5.58 Prove that an $n \times n$ matrix can have at most $n$ different complex eigenvalues. (There is a proof based on the linear independence of the eigenvectors. There is also a proof based on the characteristic polynomial.)

## 5.3.1 Computer Projects

### EXERCISES

- 1. Try the MATLAB command [B,D]=eig(A), where $A$ is as in Example 5.10 on page 298. This demonstrates that MATLAB knows about complex eigenvalues.

- 2. A complex matrix $A$ is Hermitian symmetric if $A^* = A$. Give an example of a $3 \times 3$ Hermitian matrix. Keep all entries nonzero and use as few real entries as possible. Enter your matrix into MATLAB. (Complex numbers such as $2 + 3i$
