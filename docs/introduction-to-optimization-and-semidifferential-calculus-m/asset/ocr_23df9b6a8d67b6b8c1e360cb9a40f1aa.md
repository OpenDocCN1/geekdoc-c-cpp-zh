since

```
$f(x) = x_1^2 \to +\infty$
```

as $|x_1|$ goes to $+\infty$ in $U$.

**Theorem 5.5.** Given $a \in \mathbb{R}^n$, the functions $x \mapsto f(x) = \|x - a\|^p, p \ge 1$, have the growth property in $\mathbb{R}^n$.

**Proof.** For all $x \neq 0$,

```
$f(x) = \|x\|^p \left\| \frac{x}{\|x\|} - \frac{a}{\|x\|} \right\|^p.$
```

As $\|x\| \to \infty$, the term

```
$\left\| \frac{x}{\|x\|} - \frac{a}{\|x\|} \right\|$
```

converges to 1 and its $p$th power also converges to 1. For $p \ge 1, \|x\|^p \to +\infty$ as $\|x\|$ goes to $+\infty$. The limit of $f(x)$ is the product of the two limits.

In the next example we use the following technical results. Recall that an $n \times n$ matrix is symmetric if $A^T = A$, where $A^T$ denotes the matrix transpose of a matrix $A$.

**Definition 5.3.** A symmetric matrix $A$ is positive definite (resp., positive semidefinite) if

```
$\forall x \in \mathbb{R}^n, x \neq 0, (Ax) \cdot x > 0 \text{ (resp., } \forall x \in \mathbb{R}^n, (Ax) \cdot x \ge 0).$
```

This property will be denoted $A > 0$ (resp., $A \ge 0$).

**Lemma 5.1.** A symmetric matrix $A$ is positive definite if and only if

```
$\exists \alpha > 0, \forall x \in \mathbb{R}^n, (Ax) \cdot x \ge \alpha \|x\|^2.$
```

If $A > 0$, the inverse $A^{-1}$ exists.

**Proof.** (<=>) If there exists $\alpha > 0$ such that $(Ax) \cdot x \ge \alpha \|x\|^2$ for all $x \in \mathbb{R}^n$, then

```
$\forall x \in \mathbb{R}^n, x \neq 0, (Ax) \cdot x \ge \alpha \|x\|^2 > 0$
```

and $A > 0$.

(=>) Conversely, if $A > 0$, then

```
$\forall x \in \mathbb{R}^n, (Ax) \cdot x \ge 0.$
```

Assume that there exists no $\alpha > 0$ such that

```
$\forall x \in \mathbb{R}^n, (Ax) \cdot x \ge \alpha \|x\|^2.$
```

So for each integer $k > 0$, there exists $x_k$ such that

```
$0 \le Ax_k \cdot x_k < \frac{1}{k} \|x_k\|^2 \Rightarrow x_k \neq 0.$
```

6The notation A will be used for both the linear map $A : \mathbb{R}^m \to \mathbb{R}^m$ and its associated $m \times n$ matrix. Similarly, the notation $A^T$ will be used for both the linear map $A^T : \mathbb{R}^m \to \mathbb{R}^n$ and its associated $n \times m$ matrix.