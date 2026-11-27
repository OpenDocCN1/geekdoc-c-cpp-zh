**Theorem 6.25** Let $A$ be a real, symmetric, $n \times n$ matrix and let $p(x)$ be the characteristic polynomial for $A$. Then every root $\lambda$ of $p(x)$ is real and, hence, every eigenvalue of $A$ is real.

**Proof.** Suppose that $\lambda$ is a complex root of $p$. Then there is a complex eigenvector $X$ for $A$ corresponding to $\lambda$. Then $\overline{X}$ is also an eigenvector for $A$ corresponding to $\overline{\lambda}$. Assume that $\lambda$ is not real so that $\lambda \neq \overline{\lambda}$. 

In Theorem 6.22, we proved that for a symmetric matrix, if $X$ and $Y$ are eigenvectors corresponding to different eigenvalues, then $X \cdot Y = 0$. An inspection of the proof shows that the proof is valid for complex eigenvectors as well. It follows that $X \cdot \overline{X} = 0$. If $X = [z_1, z_2, \dots, z_n]^T$, then

```
0 = X \cdot \overline{X} = z_1\overline{z_1} + z_2\overline{z_2} + \dots + z_n\overline{z_n} \qquad (6.82)
```

If $z_k = x_k + iy_k$, then (as the reader may verify)

```
z_k\overline{z_k} = x_k^2 + y_k^2 \ge 0
```

Thus, the only way for equation (6.82) to hold is for all $x_k$ and $y_k$ to be zero, proving that $X = \mathbf{0}$. But, eigenvectors must be nonzero. Thus, $\lambda$ must be real. $\square$

Next, we prove the spectral theorem. First, however, we note the following definition and prove Proposition 6.8, which is needed for the proof of the spectral theorem.

**Definition 6.11** Let $A$ be an $n \times n$ matrix. We say that a subspace $\mathcal{W}$ of $\mathbb{R}^n$ is *invariant under multiplication by A* if, for all $X \in \mathcal{W}$, $AX \in \mathcal{W}$—that is, $A\mathcal{W} \subset \mathcal{W}$. We also say that $\mathcal{W}$ is “A-invariant.”

**Proposition 6.8** Let $A$ be an $n \times n$ matrix that has only real eigenvalues and let $\mathcal{W}$ be an $A$-invariant subspace of $\mathbb{R}^n$. Then there is a real eigenvector $X$ of $A$ such that $X \in \mathcal{W}$. 

**Proof.** Let $\mathcal{B} = \{X_1, X_2, \dots, X_m\}$ be an ordered basis for $\mathcal{W}$. Since multiplication by $A$ defines a linear transformation of $\mathcal{W}$ into itself, Theorem 3.14 on page 220 implies that there is an $m \times m$ matrix $M$ such that for all $X \in \mathcal{W}$

```
(AX)' = M(X') \qquad (6.83)
```

where $X'$ and $(AX)'$ are, respectively, the $\mathcal{B}$ coordinates of $X$ and $AX$. From Theorem 5.7 on page 302, $M$ has at least one (possibly complex) eigenvalue $\lambda$. We will prove that $\lambda$ is real. Granted this, there is then a nonzero vector $X \in \mathcal{W}$ such that

```
MX' = \lambda X'
```