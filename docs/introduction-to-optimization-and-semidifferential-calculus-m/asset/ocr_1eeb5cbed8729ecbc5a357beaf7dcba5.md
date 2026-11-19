Consider the function

```
$$f(p) \stackrel{\text{def}}{=} \int_0^1 \left(p(x) - (2x - 1)^2\right)^2 \, dx.$$
```

Characterize and find the polynomials that minimize \(f\) with respect to the set

```
$$U \stackrel{\text{def}}{=} \{p \in P^1[0, 1] : \forall x \in [0, 1], p(x) \ge 0\}.$$
```

Hint: prove that \(b_0(x) = 1 - x\) and \(b_1(x) = x\) are basis functions for \(P^1[0, 1]\) and that

```
$$U = \{p_0 b_0 + p_1 b_1 : \forall p_0 \ge 0 \text{ and } \forall p_1 \ge 0\}.$$
```

Then prove that \(U\) is a convex cone in 0.

# Exercise 9.5.

Compute the dual cones for the following subsets of \(\mathbb{R}^2\).

+   (i) \(U_1 = \{(x, y) \in \mathbb{R}^2 : x = 0 \text{ and } y \ge 0\}\)
+   (ii) \(U_2 = \{(x, y) \in \mathbb{R}^2 : x + 5y \ge 0 \text{ and } 2x + 3y \le 0\}\)
+   (iii) \(U_3 = \{(x, y) \in \mathbb{R}^2 : 2x + y \ge 0 \text{ and } 10x + 5y \le 0\}\)
+   (iv) \(U_4 = \{(x, y) \in \mathbb{R}^2 : x + y = 0 \text{ and } 2x + 3y \ge 0\}\)
+   (v) \(U_5 = \{(1, 2), (3, 1)\}.\)

# Exercise 9.6.

Prove the equivalence of the standard, canonical, and inequality forms of a linear program in Definition 7.1 by using slack and/or extra variables and by transforming inequalities into equalities and vice versa.

# Exercise 9.7.

Let \(Q\) be an \(n \times n\) symmetric matrix and \(B\) an \(m \times n (m \le n)\) matrix. Let \(a \in \mathbb{R}^n\) and \(b \in \mathbb{R}^m\) be two vectors. Consider the function

```
$$f(x) = \frac{1}{2} Qx \cdot x - a \cdot x, \quad (9.3)$$
```

the set of constraints

```
$$U = \{x \in \mathbb{R}^n : Bx = b\}, \quad (9.4)$$
```

and the minimization problem

```
$$\inf \{f(x) : x \in U\}. \quad (9.5)$$
```

(i) Prove that the vector \(\hat{x}\) in \(\mathbb{R}^n\) is the unique solution of problem (9.5) if and only if there exists a vector \(\hat{\lambda}\) in \(\mathbb{R}^m\) such that

```
$$\begin{cases} Q\hat{x} + B^\top \hat{\lambda} = a \\ B\hat{x} = b \end{cases} \quad (9.6)$$
```

```
$$\forall x \in \text{Ker } B, h \neq 0, \quad Qh \cdot h \ge 0. \quad (9.7)$$
```