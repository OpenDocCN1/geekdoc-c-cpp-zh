
the \(i\)th column of \([T]_{B_1}^{B_2}\), which by definition is \([T(u_i)]_{B_2} = R(u_i)\). Since \(R\) and \(S\) agree on a basis, by Lemma 4.3.i, \(R = S\). In other words \(R(u) = S(u)\) for all u \(\in U\). By how we defined \(R\) and \(S\), we have proved part i.

Part ii is easy and we leave it to the reader to prove. To prove part iii, we employ part i. For i = 1, ..., n,

$$
([S]_{B_1}^{B_2} + [T]_{B_1}^{B_2})\epsilon_i = ([S]_{B_1}^{B_2} + [T]_{B_1}^{B_2})[u_i]_{B_1} = [S]_{B_1}^{B_2}[u_i]_{B_1} + [T]_{B_1}^{B_2}[u_i]_{B_1}
= [S(u_i)]_{B_2} + [T(u_i)]_{B_2} = [S(u_i) + T(u_i)]_{B_2} = [(S + T)(u_i)]_{B_2}
= [S + T]_{B_1}^{B_2}[u_i]_{B_1} = [S + T]_{B_1}^{B_2}\epsilon_i.
$$

Hence, by Exercise 7 in Section 1.5, \([S + T]_{B_1}^{B_2} = [S]_{B_1}^{B_2} + [T]_{B_1}^{B_2}\). Parts iv and v are proved in a similar manner to iii.

We point out that part i of the lemma confirms an earlier remark concerning how linear transformations can be represented as multiplication on the left by a matrix (i.e. the matrix representation of the linear transformation). In fact, the following result follows immediately if we take the bases to be the standard ones:

### Corollary 4.3

Given any linear transformation \(T \in L(\mathbb{R}^n, \mathbb{R}^m)\) there exists a unique matrix \(A \in M_{mn}\) such that \(T(v) = Av\) for all \(v \in \mathbb{R}^n\).

### Example 4.19

We illustrate Lemma 4.4.i with an example. Consider the linear transformation \(T \in L(D_2, P_2)\) defined by

$$
T \begin{bmatrix} a & 0 \\ 0 & b \end{bmatrix} = a + bx + (a + b)x^2.
$$

Consider the following bases for \(D_{22}\) and \(P_2\), respectively:

$$
B_1 = \left( \begin{bmatrix} 2 & 0 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} -1 & 0 \\ 0 & 1 \end{bmatrix} \right) \text{ and } B_2 = (1 + x + x^2, 1 + x, x).
$$

One can compute

$$
[T]_{B_1}^{B_2} = \begin{bmatrix} 2 & 0 \\ 0 & -1 \\ -2 & 2 \end{bmatrix}.
$$

We illustrate how one can use Lemma 4.4.i to compute \(T(v)\) where

$$
v = \begin{bmatrix} 2 & 0 \\ 0 & -1 \end{bmatrix}.
$$

First, we compute \([v]_{B_1}\). Notice that

$$
\begin{bmatrix} 2 & 0 \\ 0 & -1 \end{bmatrix} = (1/2) \begin{bmatrix} 2 & 0 \\ 0 & 0 \end{bmatrix} + (-1) \begin{bmatrix} -1 & 0 \\ 0 & 1 \end{bmatrix}.
$$

Hence,

$$
\begin{bmatrix} 2 & 0 \\ 0 & -1 \end{bmatrix}_{B_1} = [1/2, -1].
$$

By Lemma 4.4.i,

$$
\left[ T \begin{bmatrix} 2 & 0 \\ 0 & -1 \end{bmatrix} \right]_{B_2} = \begin{bmatrix} 2 & 0 \\ 0 & -1 \\ -2 & 2 \end{bmatrix} \begin{bmatrix} 1/2 \\ -1 \end{bmatrix} = \begin{bmatrix} 1 \\ 1 \\ -3 \end{bmatrix}.
$$

This means that

$$
T \begin{bmatrix} 2 & 0 \\ 0 & -1 \end{bmatrix} = (1)(1+x+x^2) + (1)(1+x) + (-3)(x) = 2 - x + x^2.
$$

Of course, a much easier way to compute this result is to use the formula.

$$
T \begin{bmatrix} 2 & 0 \\ 0 & -1 \end{bmatrix} = 2 + (-1)x + (2 + (-1))x^2 = 2 - x + x^2.
$$

We point out, as the reader can probably tell, this is not a very practical method for computing the outputs of \(T\). We gave this example merely as a way to see Lemma 4.4.i in action. Indeed, as is often the case in this text we illustrate mathematical results by way of example. This is done to help the reader grasp abstract concepts by having a concrete example.

## EXERCISES

- 1. Consider the following ordered bases for \(\mathbb{R}^3\) and \(P_2\):

  $$B_1 = ([1, 0, 0], [1, 1, 0], [1, 1, 1]) \quad B_2 = (x^2, x + x^2, 1 + x + x^2),$$

  and the matrix

  $$A = \begin{bmatrix} 2 & 1 & 4 \\ 3 & 1 & 1 \\ 1 & 1 & 1 \end{bmatrix}.$$

  Find the formula for \(T \in L(\mathbb{R}^3, P_2)\) if \([T]_{B_1}^{B_2} = A\).

- 2. Consider the following ordered bases for \(D_{22}\) and \(P_2\):

  $$B_1 = \left( \begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}, \begin{bmatrix} -1 & 0 \\ 0 & 1 \end{bmatrix} \right), \quad B_2 = (x, -1-3x, 2-x^2),$$

  and the matrix

  $$A = \begin{bmatrix} 1 & 2 \\ -2 & 0 \\ 1 & -1 \end{bmatrix}.$$

  Find the formula for \(T \in L(D_{22}, P_2)\) if \([T]_{B_1}^{B_2} = A\).

- 3. Consider the linear transformation \(T \in L(\mathbb{R}^3, P_1)\) defined by \(T[a, b, c] = (a+b) + (b+c)x\) and ordered bases \(B_1 = ([1, 0, 2], [0, -1, 2], [1, 1, 1])\) and \(B_2 = (x, 2-x)\).

  - a. Compute \([T]_{B_1}^{B_2}\).

  - b. Use the fact that \([T]_{B_1}^{B_2}[v]_{B_1} = [T(v)]_{B_2}\) to compute \(T[1, 2, 0]\).

- 4. Consider the linear transformation \(T \in L(\mathbb{R}^2, P_1)\) defined by \(T[a, b] = (a+b)+bx\) and ordered bases \(B_1 = ([1, -1], [0, 2])\) and \(B_2 = (1+x, 1-x)\).

  - a. Compute \([T]_{B_1}^{B_2}\).

  - b. Use the fact that \([T]_{B_1}^{B_2}[v]_{B_1} = [T(v)]_{B_2}\) to compute \(T[1, -2]\).

  - c. Let \(S \in L(\mathbb{R}^2, P_1)\) and suppose \([S]_{B_1}^{B_2} = \begin{bmatrix} -1/2 & 2 \\ -1/2 & 0 \end{bmatrix}\). Find the formula which defines \(S\).

- 5. Consider the linear transformation \(T \in L(P_1, D_{22})\) defined by

  $$T(a+bx) = \begin{bmatrix} a+b & 0 \\ 0 & b-a \end{bmatrix}$$

  and ordered bases \(B_1 = (1+x, 1-x)\) and

  $$B_2 = \left( \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}, \begin{bmatrix} -1 & 0 \\ 0 & 1 \end{bmatrix} \right).$$

  - a. Compute \([T]_{B_1}^{B_2}\).

  - b. Use the fact that \([T]_{B_1}^{B_2}[v]_{B_1} = [T(v)]_{B_2}\) to compute \(T(2-x)\).

  - c. Let \( S \in L(P_1, D_{22}) \) and suppose \( [S]_{\mathcal{B}_1}^{\mathcal{B}_2} = \begin{bmatrix} 3/2 & 1/2 \\ 1/2 & -1/2 \end{bmatrix} \). Find the formula which defines \( S \).

- 6. Consider the following data:

  \( T \in L(U_{22}, P_1) \) defined by \( T \begin{bmatrix} a & b \\ c & 0 \end{bmatrix} = (a+b) + (b-c)x \).

  \( \mathcal{B}_1 = \left( \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}, \begin{bmatrix} 0 & 0 \\ 0 & -1 \end{bmatrix} \right) \) and \( \mathcal{B}_2 = (1+x, -x) \).

  - a. Compute \( [T]_{\mathcal{B}_1}^{\mathcal{B}_2} \)

  - b. Use Lemma 4.4.i to compute \( T \begin{bmatrix} 1 & 2 \\ 0 & 3 \end{bmatrix} \).

- 7. Consider \( T \in L(U_{22}, P_1) \) defined by

  \( T \begin{bmatrix} a & b \\ c & 0 \end{bmatrix} = (2a-b) + (c-a)x \).

  and the ordered bases for \( U_{22} \) and \( P_1 \), respectively,

  \( \mathcal{B}_1 = \left( \begin{bmatrix} 2 & 1 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} 0 & 1 \\ 0 & 1 \end{bmatrix}, \begin{bmatrix} -3 & 0 \\ 0 & 2 \end{bmatrix} \right) \quad \mathcal{B}_2 = (2+x, -5-2x) \).

  - a. Compute \( [T]_{\mathcal{B}_1}^{\mathcal{B}_2} \)

  - b. Find the formula for \( S \in L(U_{22}, P_1) \) if \( [S]_{\mathcal{B}_1}^{\mathcal{B}_2} = \begin{bmatrix} 3 & -1 & -2 \\ 1 & 0 & -1 \end{bmatrix} \).

- 8. Consider \( T \in L(P_1, \mathbb{R}^3) \) defined by

  \( T(a+bx) = [a+b, a-b, b-a] \).

  and the ordered bases for \( P_1 \) and \( \mathbb{R}^3 \), respectively,

  \( \mathcal{B}_1 = (2-x, -1+x) \quad \mathcal{B}_2 = ([1, 1, 1], [-1, 1, 0], [0, 1, 1]) \).

  - a. Compute \( [T]_{\mathcal{B}_1}^{\mathcal{B}_2} \)

  - b. Find the formula for \( S \in L(P_1, \mathbb{R}^3) \) if \( [S]_{\mathcal{B}_1}^{\mathcal{B}_2} = \begin{bmatrix} 1 & 1 \\ 1 & 0 \\ 0 & -1 \end{bmatrix} \).

- 9. Let \( V \) be the set of all symmetric \( 2 \times 2 \) matrices. Consider the following data:

  \( T \in L(V, P_1) \) defined by \( T \begin{bmatrix} a & b \\ b & c \end{bmatrix} = (a+b) + (a-c)x \).

  \( B_1 = \left( \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix} \right) \) and \( B_2 = (1, 1+x) \).

  - a. Compute \( [T]_{B_1}^{B_2} \)

  - b. Use Lemma 4.4.i to compute \( T \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix} \).

- 10. Consider the following data:

  \( T \in L(M_{22}, P_1) \) defined by \( T \begin{bmatrix} a & b \\ c & d \end{bmatrix} = (a+b) + (c+d)x \).

  \( B_1 = \left( \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix} \right) \) and \( B_2 = (1, 1+x) \).

  - a. Compute \( [T]_{B_1}^{B_2} \)

  - b. Use Lemma 4.4.i to compute \( T \begin{bmatrix} 2 & 1 \\ 0 & 0 \end{bmatrix} \).

- 11. Let \( T \in L(\mathbb{R}^3, D_{22}) \) by

  \( T[a, b, c] = \begin{bmatrix} a+2c & 0 \\ 0 & 2b-c \end{bmatrix} \)

  and consider bases \( B_1 = ((1, -1, 0), [2, 0, 1], [0, -3, -2]) \) and

  \( B_2 = \left( \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}, \begin{bmatrix} 2 & 0 \\ 0 & 0 \end{bmatrix} \right) \)

  for \( \mathbb{R}^3 \) and \( D_{22} \) respectively.

  - a. Compute \( [T]_{B_1}^{B_2} \)

  - b. Use the fact that \( [T(v)]_{B_2} = [T]_{B_1}^{B_2} [v]_{B_1} \) to compute \( T[0, 1, -2] \).
