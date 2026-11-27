The presence of three spanning elements suggests that \(\mathcal{W}\) could be three-dimensional. However, our spanning set is linearly dependent since, as the reader may check,

```
\( C = A + 2B \)
```

Hence, from Proposition 2.1 on page 103, A and B span \(\mathcal{W}\) by themselves.
Thus, the dimension is at most 2. In fact, the dimension must be 2, since A and B are linearly independent (neither is a multiple of the other) and (from Theorem 2.6) a set having two linearly independent elements cannot exist in a one-dimensional space.

The argument of Example 2.5 is used in the proof of the following result. (Recall that according to Definition 2.2 on page 104, a basis for a vector space \(\mathcal{V}\) is a linearly independent subset B of \(\mathcal{V}\) that spans \(\mathcal{V}\).)

# **Theorem 2.7** (Dimension Theorem). If \(\mathcal{V}\) is an n-dimensional vector space, then all bases of \(\mathcal{V}\) have exactly n elements. In particular, the dimension of \(\mathcal{V}\) is the number of elements in any basis of \(\mathcal{V}\).

Proof. Assume that \(\mathcal{V}\) has a basis with m elements. Then \(n \le m\) since the dimension is the smallest number of elements necessary to span \(\mathcal{V}\). It is impossible that \(m > n\) since, from Theorem 2.6, a set having m linearly independent elements cannot exist in \(\mathcal{V}\). Hence, \(m = n\) as claimed.

# **EXAMPLE 2.6**
Show that \(\mathbb{R}^n\) is n-dimensional.

Solution. We begin by finding a spanning set for \(\mathbb{R}^n\). Let \(X = [x_1, x_2, \dots, x_n]^t\) be in \(\mathbb{R}^n\). Then

```
\(\begin{bmatrix} x_1 \\ x_2 \\ x_3 \\ \vdots \\ x_n \end{bmatrix} = x_1 \begin{bmatrix} 1 \\ 0 \\ 0 \\ \vdots \\ 0 \end{bmatrix} + x_2 \begin{bmatrix} 0 \\ 1 \\ 0 \\ \vdots \\ 0 \end{bmatrix} + x_3 \begin{bmatrix} 0 \\ 0 \\ 1 \\ \vdots \\ 0 \end{bmatrix} + \cdots + x_n \begin{bmatrix} 0 \\ 0 \\ 0 \\ \vdots \\ 1 \end{bmatrix}\)
(2.12)
```

The jth column vector on the right is usually denoted. Our formula says that

```
\(X = x_1 I_1 + x_2 I_2 + x_3 I_3 + \cdots + x_n I_n\)
(2.13)
```

Hence, the \(I_j\) span \(\mathbb{R}^n\).
These vectors are linearly independent since the jth entry of \(I_j\) is 1 while all the other \(I_k\) are 0 in this position (Proposition 1.1 on page 9). The n-dimensionality follows from Theorem 2.7.