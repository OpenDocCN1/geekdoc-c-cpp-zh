The dual problem is feasible if there exists $(x, \lambda, \mu) \in \mathbb{R}^n \times \mathbb{R}_+^m \times \mathbb{R}^k$ such that $A^\top \lambda + B^\top \mu + Qx = -q$; otherwise, it is infeasible. Finally, as $U$ is closed and convex and $f$ is continuous of domain $\text{dom } f = \mathbb{R}^n$, $I_U$ is convex lsc and $f$ and $I_U$ are convex lsc. From the Fenchel duality theorem (Theorem 9.8 of Chapter 2) we have strong duality if either $U \neq \emptyset$ or $V \neq \emptyset$.

As in LP, the QP problem can be put in several equivalent forms.

# Definition 7.3.

Let $x, b \in \mathbb{R}^n$, $c \in \mathbb{R}^m$, $Q \succeq 0$ be an $n \times n$ symmetrical matrix, and $A$ be an $m \times n$ matrix.

+   (i) The QP problem in standard form (SQP) is given as

```
minimize $-b \cdot x + \frac{1}{2} Qx \cdot x$
subject to $Ax \le c$ and $x \ge 0$.
(7.95)
```

+   (ii) The QP problem in canonical form (CQP) is given as

```
minimize $-b \cdot x + \frac{1}{2} Qx \cdot x$
subject to $Ax = c$ and $x \ge 0$.
(7.96)
```

+   (iii) The QP problem in inequality form (IQP) is given as

```
minimize $-b \cdot x + \frac{1}{2} Qx \cdot x$
subject to $Ax \le c$.
(7.97)
```

# Theorem 7.12.

Let $U$ and $f$ be as specified by (7.85) with $q \in \mathbb{R}^n$ and $Q \succeq 0$.

+   (i) The necessary and sufficient condition for the existence of a minimizer on $U$ to problem (7.85) is

```
\(\exists x \in U \text{ such that } Qx + q \in T_U(x)^*,\) (7.98)

\(T_U(x)^* = \left\{ - \sum_{i \in I(x)} \lambda_i a_i - \sum_{j=1}^k \mu_j b_j : \forall \lambda_i \ge 0, i \in I(x) \forall \mu_j \in \mathbb{R}, 1 \le j \le k \right\}.\) (7.99)
```

+   (ii) The necessary and sufficient condition (7.98) is equivalent to the existence of $\hat{x} \in \mathbb{R}^n$, $\hat{\lambda} = (\hat{\lambda}_1, \dots, \hat{\lambda}_m) \in \mathbb{R}^m$, and $\hat{\mu} = (\hat{\mu}_1, \dots, \hat{\mu}_k) \in \mathbb{R}^k$ such that

```
\(\hat{\lambda}_i \ge 0, \quad a_i \cdot \hat{x} - a_i \le 0, \quad \hat{\lambda}_i (a_i \cdot \hat{x} - a_i) = 0, \quad 1 \le i \le m,\)
\(b_j \cdot \hat{x} = b_j, \quad 1 \le j \le k,\)
\(Q\hat{x} + q + \sum_{i=1}^m \hat{\lambda}_i a_i + \sum_{j=1}^k \hat{\mu}_j b_j = 0.\) (7.100)
```