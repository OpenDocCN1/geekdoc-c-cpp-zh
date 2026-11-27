Lemma 8.1 Let $D$ be an $n \times n$ diagonal matrix whose diagonal entries $\lambda_i$ satisfy $\lambda_1 > \lambda_2 > \cdots > \lambda_m > 0$ and let $L$ be an $n \times n$ lower triangular unipotent matrix. Set $L_k = D^k L D^{-k}$. Then

```
$$\lim_{k \to \infty} L_k = I$$
```

Proof. Write $L = I + N$ where $N$ is nilpotent. Then

```
$$D^k L D^{-k} = I + D^k N D^{-k}$$
```

The reader can check that

```
$$(D^k N D^{-k})_{ij} = \left( \frac{\lambda_i}{\lambda_j} \right)^k n_{ij}$$
```

Since $N$ is lower triangular and nilpotent, this is nonzero only for $j > i$, in which case $\lambda_i / \lambda_j < 1$. Hence, $\lim_{k \to \infty} D^k N D^{-k} = 0$, proving our lemma.

We also need the following "continuity" theorem for the $QR$ factorization, which follows from the proof of the existence of the $QR$ factorization (Theorem 6.10 on page 326).

Theorem 8.5 Suppose that $X_k$ is a sequence of invertible $n \times n$ matrices such that $X = \lim_{k \to \infty} X_k$ exists and is invertible. Let $X_k = Q_k R_k$ and $X = QR$ be, respectively, the $QR$ factorizations of $X_k$ and $X$. Then

```
$$\lim_{k \to \infty} Q_k = Q, \quad \lim_{k \to \infty} R_k = R$$
```

Theorem 8.3 follows, we claim, from the convergence of the $P_k$. In fact

```
$$A = A^* (A^{-1})^{-1} = P_k S_k (S_{k-1})^{-1} (P_{k-1})^{-1}$$
```

Hence, from the orthogonality of the $P_k$,

```
$$P_k^* A P_{k-1} = S_k (S_{k-1})^{-1}$$
```

Given the convergence of the $P_k$, and taking limits, we see that $R_\infty$ exists and

```
$$P_\infty^* A P_\infty = R_\infty$$
```

The upper triangularity of $R_\infty$ follows from the upper triangularity of $S_k (S_{k-1})^{-1}$. The orthogonality of $P_\infty$ is clear, since, for all $X \in \mathbb{R}^n$, $\|X\| = \|P_k X\| = \lim_{k \to \infty} \|P_k X\| = \|P_\infty X\|$. (See Definition 6.10 on page 356.)