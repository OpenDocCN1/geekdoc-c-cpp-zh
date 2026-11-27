It follows from formula (6.83) that

```
$(AX)' = MX' = \lambda X' = (\lambda X)'$
```

Hence, $AX = \lambda X$, proving our proposition.

To see that $\lambda$ is real, let $\lambda = c + id$ and let $X' \in \mathbb{C}^m$ be an eigenvector for $M$ corresponding to $\lambda$. We may write

```
$X' = U' + iV'$
```

where $U'$ and $V'$ both belong to $\mathbb{R}^m$. From Exercise 5.54 on page 305,

```
$MU' = cU' - dV'$
$MV' = dU' + cV'$
```

Let $U$ and $V$ be the unique elements of $\mathcal{W}$ having $B$ coordinates $U'$ and $V'$, respectively. It follows from equation (6.83) that

```
$AU = cU - dV$
$AV = dU + cV$
```

which, according to Exercise 5.54 on page 305, implies that $AX = \lambda X$ where $X = U + iV$. Thus, $\lambda$ is an eigenvalue for $A$. Since, by hypothesis, $A$ has only real eigenvalues, it follows that $\lambda$ is real, finishing our own proof.

We are now ready to prove the spectral theorem. It is somewhat easier to prove the following generalization of the spectral theorem. The spectral theorem is the case where $\mathcal{W} = \mathbb{R}^n$.

# Theorem 6.26 (Generalized Spectral Theorem).

Let $A$ be an $n \times n$, real symmetric matrix and let $\mathcal{W}$ be an $A$-invariant, $m$-dimensional subspace of $\mathbb{R}^n$. Then there is an orthonormal basis $\mathcal{B} = \{Q_1, Q_2, \dots, Q_m\}$ for $\mathcal{W}$ consisting of eigenvectors for $A$.

Proof. Suppose first that $m = 1$ so that $\mathcal{W}$ is one-dimensional. Let $Q$ be a nonzero element of $\mathcal{W}$. Then $Q$ spans $\mathcal{W}$. Since $AQ \in \mathcal{W}$, there is a $\lambda \in \mathbb{R}$ such that $AQ = \lambda Q$. Hence, $Q$ is an eigenvector for $A$. Our theorem follows by normalizing $Q$ to have length 1.

Now, assume by mathematical induction that our theorem has been proved for all $A$-invariant subspaces of $\mathbb{R}^n$ of dimension less than $m$. Let $\mathcal{W}$ be an $m$-dimensional, $A$-invariant subspace of $\mathbb{R}^n$.

From Proposition 6.8, $A$ has an eigenvector $Q_1 \in \mathcal{W}$ corresponding to an eigenvalue $\lambda_1$. We normalize $Q_1$ so that $|Q_1| = 1$. Let

```
$\mathcal{W}' = \{W \in \mathcal{W} \mid W \cdot Q_1 = 0\}$
```