Proof. To prove statement 1, suppose that $S = \{X_1, \dots, X_n\}$ spans $\mathcal{V}$. If $S$ is linearly dependent, then from Proposition 2.1 on page 103, some proper subset of $S$ still spans $\mathcal{V}$, making the dimension less than $n$, which is impossible. Statement (1) follows.

To prove statement 2, let $S = \{X_1, \dots, X_n\}$ be a set of $n$ linearly independent elements in $\mathcal{V}$. Let $W \in \mathcal{V}$. Then, from Theorem 2.6, $\{W, X_1, \dots, X_n\}$ is linearly dependent. Thus, there are scalars $c_i$, not all zero, such that

```
$c_0 W + c_1 X_1 + \dots + c_n X_n = \mathbf{0}$
```

If $c_0 = 0$, then

```
$c_1 X_1 + \dots + c_n X_n = \mathbf{0}$
```

which contradicts the linear independence of the $X_i$. Hence, $c_0 \neq 0$. We may therefore solve for $W$ in terms of the $X_i$:

```
$W = -\frac{c_1}{c_0} X_1 - \dots - \frac{c_n}{c_0} X_n$
```

Thus, the $X_i$ span $\mathcal{V}$.

Theorem 2.8 can, at times, save a considerable amount of work, as the following examples show.

# EXAMPLE 2.9

Show that the following vectors form a basis for $\mathbb{R}^4$:

```
$X_1 = \begin{bmatrix} 1 \ 2 \ 1 \ -1 \end{bmatrix}, X_2 = \begin{bmatrix} 2 \ 0 \ 2 \ 0 \end{bmatrix}, X_3 = \begin{bmatrix} 1 \ 1 \ 1 \ 1 \end{bmatrix}, X_4 = \begin{bmatrix} 0 \ 1 \ 1 \ 0 \end{bmatrix}$
```

Solution. $\mathbb{R}^4$ is four-dimensional and we are given four vectors. Hence, from Theorem 2.8, we need only show linear independence. For this, we proceed as usual, setting up the dependency equation and solving. We leave the details to the reader.

# EXAMPLE 2.10

Show that the following vectors do not span $\mathbb{R}^4$:

```
$X_1 = \begin{bmatrix} 1 \ 2 \ 1 \ -1 \end{bmatrix}, X_2 = \begin{bmatrix} 2 \ 0 \ 2 \ 0 \end{bmatrix}, X_3 = \begin{bmatrix} 1 \ 1 \ 1 \ 1 \end{bmatrix}, X_4 = \begin{bmatrix} 3 \ 2 \ 1 \ -1 \end{bmatrix}$
```