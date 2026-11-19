
We can use this result to derive further useful results.

### Theorem 4.19
Let $V, W$ be vector spaces and $T \in L(V, W)$. Then

- 1. $\dim T(V) = \dim T^*(W^*)$
- 2. $T$ maps onto $W$ iff $T^*$ is one-to-one
- 3. $T$ is one-to-one iff $T^*$ maps onto $V^*$

### Proof 4.31
To prove the first item, using earlier results on dimension,

$$\dim T^*(W^*) = \dim W^* - \dim(\ker T^*) = \dim W - \dim T(V)^\circ = \dim W - (\dim W - \dim T(V)) = \dim T(V).$$

The second and third item follow from the first and are left as exercises.

There is nothing to stop us from taking the dual of the dual and this is what we do now. We shall see that in a sense, i.e. in the sense of isomorphism, this returns us back to the original vector space.

### Definition 4.25
For vector spaces $V, W$ and $T \in L(V, W)$

- 1. the bidual of $V$, written
  $$V^{**} = (V^*)^* = L(V^*, \mathbb{R}) = L(L(V, \mathbb{R}), \mathbb{R}).$$
- 2. the bitranspose of $T$, written
  $$T^{**} = (T^*)^* \in L(V^{**}, W^{**}) \text{ and is defined by } T^{**}(v^{**}) = v^{**} \circ T^*.$$
- 3. For $v \in V$, the notation $v^{**} \in V^{**}$ will be given more meaning, namely for a fixed $v \in V$ and any $\phi \in V^*$, we define $v^{**}(\phi) = \phi(v)$.
- 4. We then define the map $\Phi: V \to V^{**}$ by $\Phi(v) = v^{**}$ called the canonical map.

Note that for $0 \in V$ the element $0^{**} \in V^{**}$ is the zero map from $V^*$ to $\mathbb{R}$ (this short proof is left as an exercise).

From our earlier work we already know that when the dimension of $V$ is finite, then $\dim V^{**} = \dim V^* = \dim V$, but we can say more about the relation between $V$ and $V^{**}$,

### Theorem 4.20
If $\dim(V)$ is finite, then the canonical map $\Phi$ is a vector space isomorphism thus making $V^{**} \simeq V$.

### Proof 4.32
First we show that $\Phi$ is a linear transformation.

- 1. For \(v_1, v_2 \in V\), \(\Phi(v_1 + v_2) = \Phi(v_1) + \Phi(v_2)\).

This is equivalent to showing \((v_1 + v_2)^{**} = v_1^{**} + v_2^{**}\) and to see this, for any \(\phi \in V^*\),

\((v_1 + v_2)^{**}(\phi) = \phi(v_1 + v_2) = \phi(v_1) + \phi(v_2) = v_1^{**}(\phi) + v_2^{**}(\phi)\).

- 2. For \(v \in V\) and \(a \in \mathbb{R}\), \(\Phi(av) = a\Phi(v)\).

This is equivalent to showing \((av)^{**} = av^{**}\) and to see this, for any \(\phi \in V^*\),

\((av)^{**}(\phi) = \phi(av) = a\phi(v) = av^{**}(\phi)\).

Thus, \(\Phi\) is a linear transformation. Since \(\dim V = \dim V^{**}\) it's enough to show that \(\Phi\) is one-to-one by showing that the kernel of \(\Phi\) is trivial. To show this we will rely on a result which we leave as an exercise, namely \(v \in V\) and \(\phi(v) = 0\) for all \(\phi \in V^*\) iff \(v = 0\). Assuming this result

\(v \in \ker \Phi \text{ iff } \Phi(v) = 0 \text{ iff } v^{**} = 0^{**} \text{ iff } v^{**}(\phi) = 0, \forall \phi \in V^*\)

\(\text{iff } \phi(v) = 0, \forall \phi \in V^* \text{ iff } v = 0\).

### EXERCISES

- 1. Verify that the coordinate functional is indeed a linear functional.
- 2. Verify that the characteristic functional is indeed a linear functional.
- 3. For each of the following vector spaces and bases compute the corresponding dual basis:
  - a. \(V = \mathbb{R}^3\) with basis \(B = ([1, 1, 0], [1, 0, 1], [0, 1, 1])\).
  - b. \(V = P_3\) with basis \(B = (1-x, x-x^2, 1+x+x^2)\).
  - c. \(V = M_{22}\) with basis
    \(B = \left( \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix} \right)\)
- 4. For each of the following vector spaces, bases and linear transformations, illustrate Theorem 4.17. Note that often the solutions to Exercise 3 can assist.
  - a. \(V = \mathbb{R}^3\) with basis \(B_1 = ([1, 1, 0], [1, 0, 1], [0, 1, 1])\) and \(W = P_3\) with basis \(B_2 = (1-x, x-x^2, 1+x+x^2)\).
  - b. $V = D_{22}$ with basis $B_1 = (E_{11}, E_{11} + E_{22})$ and $W = M_{22}$ with basis $B_2 = \left( \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix} \right)$
- 5. Compute the annihilator of a subspace of a vector space in each of the following settings:
  - a. $U = \text{span} \left( \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix} \right)$ in $V = D_{22}$.
  - b. $U = \text{span} \left( \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix} \right)$ in $V = U_{22}$.
  - c. $U = \text{span} \left( \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix} \right)$ in $V = M_{22}$.
- 6. When we use standard bases for $\mathbb{R}^n$, $P_n$ and $M_{mn}$, what is another name for the characteristic functionals? Justify your answer.
- 7. Prove for a given subspace $U$ of a vector space $V$ that $U^\circ$ is a subspace of $V^*$.
- 8. Prove that if $U \subseteq W$ are subspaces of a vector space $V$, then $W^\circ \subseteq U^\circ$.
- 9. Prove that if $U$ is a subspace of a finite dimensional vector space $V$ and $v \in V - U$, then there exists a $\phi \in U^\circ$ such that $\phi(v) \neq 0$.
- 10. Let $U, W$ be subspaces of a vector space $V$. Prove that $U = W$ iff $U^\circ = W^\circ$.
- 11. For $0 \in V$ prove that the element $0^{**} \in V^{**}$ is the zero map from $V^*$ to $\mathbb{R}$.
- 12. Given a finite dimensional vector space $V$, if $v \in V$ and $\phi(v) = 0$ for all $\phi \in V^*$, then $v = 0$. (hint: for the non-trivial direction make use of a basis for $V$ and the corresponding dual basis for $V^*$)
- 13. Prove the last two parts of Theorem 4.19.

## Inner Product Spaces

IN THIS CHAPTER, real inner product space are covered which generalizes dot product. Orthogonality, the Gram-Schmidt Process, and best approximation are introduced. In Section 5.1, a real inner product space is defined and examples are given. In Section 5.2, perpendicular vectors are defined and a method for producing an orthonormal basis from any given basis is given. The annihilator of a set is given which will be used in later sections of the chapter. In Section 5.3, orthogonal matrices are defined and all 2 x 2 orthogonal matrices are classified as rotations or reflections of two dimensional space. Section 5.4, is another numerical methods application called the QR factorization. In Section 5.5, it is shown how any square matrix is similar to a triangular matrix over the complex numbers. In Section 5.6, the notions of component and projection are reintroduced as well as the orthogonal projection of a vector onto a subspace. These play a crucial role in best approximation. In Section 5.7, it is shown that any symmetric matrix can be diagonalized by eigenvectors. In Section 5.8, the singular value decomposition is presented. In Section 5.9, the technique of best approximation is applied to overdetermined systems of linear equations, a best fitting polynomial, a best fitting hyperplane, underdetermined systems of linear equations and to continuous functions.

### 5.1 DEFINITION, EXAMPLES, AND PROPERTIES

A (Real) Inner Product Space is simply a generalization of the vector space $\mathbb{R}^n$ together with its dot product. Our goal is to generalize the definition of dot product and associate it with the other classic examples of a vector space. First, we begin with the definition:

### Definition 5.1
A (real) inner product space is a vector space $V$ together with a binary map (called the inner product) from $V \times V$ to $\mathbb{R}$ sending $(v, w)$ to $\langle v|w \rangle$ satisfying the following properties:

- i. $\langle v|v \rangle > 0$, for $0 \neq v \in V$.
- ii. $\langle v|w \rangle = \langle w|v \rangle$, for all $v, w \in V$.
- iii. $\langle u + v|w \rangle = \langle u|w \rangle + \langle v|w \rangle$, for all $u, v, w \in V$.
- iv. $\langle av|w \rangle = a\langle v|w \rangle$, for all $v, w \in V$ and $a \in \mathbb{R}$.

If $\dim(V) < \infty$, then $V$ is called a Euclidean space.

There are names for these properties. Property i says that $(*|*)$ is positive definite, ii is the symmetric property, while iii and iv combined say that $(*|*)$ is bilinear. An inner product is called non-degenerate if $\langle v|w \rangle = 0$ for all $w \in V$, then $v = 0$. It is left as an exercise to show that an inner product is necessarily non-degenerate.

### Example 5.1
Listed below are some standard examples of real inner product spaces.

- 1. Let $V = \mathbb{R}^n$ and define
  $\langle a_1, \dots, a_n | [b_1, \dots, b_n] \rangle = a_1 b_1 + \dots + a_n b_n.$
  This is the standard dot product we have seen in Section 1.2. In that section we proved that the dot product satisfied properties i-iv.

- 2. Let $V = \mathcal{C}[a, b]$ (continuous real-valued functions on the interval $[a, b]$) and define $\langle f|g \rangle = \int_a^b f(x)g(x) \, dx$. One can easily check that properties i-iv are satisfied here.

- 3. Let $V = M_n$ and define $\langle A|B \rangle = tr(B^T A)$. Again, one can check that properties i-iv are satisfied.

### Example 5.2
Let $V = \mathbb{R}^2$ and define
$\langle a_1, a_2 | [b_1, b_2] \rangle = a_1 b_1 - a_1 b_2 - a_2 b_1 + 4a_2 b_2.$

With a little patience, one can easily verify properties ii-iv, however it is not an inner product, since it does not satisfy property i.

### Example 5.3
Let $V = \{0\}$, the trivial vector space, with $\langle 0|0 \rangle = 0$. This is aptly called the trivial inner product space. It is easy to check that properties i-iv are satisfied in this case.

### Example 5.4
Let $W$ be an inner product space with inner product $(*|*)$ and suppose $T \in L(V, W)$ for another vector space $V$. Define the binary map $\langle u|v \rangle_V = (T(u)|T(v))$ for $u, v \in V$. One can verify that this maps makes $V$ into an inner product space.

Listed below are some properties of an inner product space $V$ as a consequence of its definition.

- iii'. $\langle w|u+v \rangle = \langle w|u \rangle + \langle w|v \rangle$, for all $u, v, w \in V$.
- iv'. $\langle w|av \rangle = a\langle w|v \rangle$, for all $v, w \in V$ and $a \in \mathbb{R}$.
