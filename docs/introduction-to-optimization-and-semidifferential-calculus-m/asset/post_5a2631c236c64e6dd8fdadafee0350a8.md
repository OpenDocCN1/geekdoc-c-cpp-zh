
Proof. (i) (a) For all $x \in \mathbb{R}^n$ and $y \in \mathbb{R}^m$,

$Ax \cdot y = x \cdot A^\top y = (A^\top)^\top x \cdot y.$

Therefore,

\(\forall y \in \mathbb{R}^m, \ Ax \cdot y = (A^\top)^\top x \cdot y, \ \Rightarrow \forall x \in \mathbb{R}^n, \ Ax = (A^\top)^\top x, \ \Rightarrow A = (A^\top)^\top.\)

(b) By definition,

$[Im A]^\perp = \{ y \in \mathbb{R}^m : Ax \cdot y = 0, \ \forall x \in \mathbb{R}^n \}.$

But

$0 = Ax \cdot y = x \cdot A^\top y, \ \forall x \in \mathbb{R}^n \ \Rightarrow A^\top y = 0 \ \Rightarrow y \in \text{Ker } A^\top.$

Conversely,

$y \in \text{Ker } A^\top \ \Rightarrow A^\top y = 0 \ \Rightarrow \forall x \in \mathbb{R}^n, \ x \cdot A^\top y = 0$

and

$0 = x \cdot A^\top y = Ax \cdot y, \ \forall x \in \mathbb{R}^n \ \Rightarrow y \in [Im A]^\perp.$

(c) From (5.6) by replacing $A$ by $A^\top$ and by using identity (5.5),

$[Im A^\top]^\perp = \text{Ker } (A^\top)^\top = \text{Ker } A \ \Rightarrow ([Im A^\top]^\perp)^\perp = (\text{Ker } A)^\perp.$

Finally, by Theorem 5.1, since $Im A^\top$ is a linear subspace $(Im A^\top)^{\perp \perp} = Im A^\top.$

(ii) The image of a convex (cone) is a convex (cone) by linearity. For the closure, introduce the *quotient space* $\mathbb{R}^n / \text{Ker } A$ of *equivalence classes* $[x] = x + \text{Ker } A$ for each $x \in \mathbb{R}^n$. Since $A$ is linear, $A[x] = A(x + \text{Ker } A) = \{Ax\}$ and the map

$[x] \mapsto \tilde{A}[x] \stackrel{\text{def}}{=} Ax : \mathbb{R}^n / \text{Ker } A \to \text{Im } A$

is well defined, linear, and bijective. Therefore, $\tilde{A}$ and $\tilde{A}^{-1}$ are continuous and the image of any closed set $[U]$ is closed. Since $AU = \tilde{A}[U]$, $AU$ is closed. $\square$

## 5.2 Dual Cones

We now weaken the notion of orthogonality by requiring only the positivity instead of the equality to zero.

### Definition 5.1.

Let $U \subset \mathbb{R}^n$.

- (i) Associate with $U$ the set

$U^* \stackrel{\text{def}}{=} \{ y \in \mathbb{R}^n : y \cdot x \ge 0, \ \forall x \in U \}.$ (5.8)

If $U = \varnothing$, then $U^* = \mathbb{R}^n$. The set $U^*$ will be called the dual of $U$. $\square$

- (ii) Define the *bidual* $U^{**}$ of $U$ as $(U^*)^*$. $\square$

The set \( U^* \) turns out to be a closed convex cone in $\mathbb{R}^n$. For this reason, we shall refer to \( U^* \) as the dual cone of \( U \) even if \( U \) is not a cone in $\mathbb{R}^n$. The dual \( U^{**} \) of \( U^* \) will be called the bidual cone of \( U \).

### Theorem 5.3.

Given \( U \subseteq \mathbb{R}^n \), the set \( U^* \) is a closed convex cone in $\mathbb{R}^n$.

**Proof.** We first show that for all \( \lambda > 0 \) and \( h \in U^* \), \( \lambda h \in U^* \). Indeed, by definition,
\( h \cdot x \ge 0, \forall x \in U \text{ and } \lambda > 0 \Rightarrow (\lambda h) \cdot x = \lambda h \cdot x \ge 0. \)
Therefore, \( U^* \) is a cone in $\mathbb{R}^n$. To prove the convexity, use Theorem 3.1. It is sufficient to check that (3.3) is verified. For all \( h_1 \) and \( h_2 \) in \( U^* \),
\( (h_1 + h_2) \cdot x = h_1 \cdot x + h_2 \cdot x \ge 0, \forall x \in U \)
since each term is positive for all \( x \in U \). Finally, to prove that \( U^* \) is closed, we show that all limit points \( h \) of \( U^* \) belong to \( U^* \). Indeed, if
\( \exists \{h_n\} \subset U^* \text{ such that } h_n \to h, \)
then, by continuity of the inner product, for all x in \( U \),
\( 0 \le h_n \cdot x \to h \cdot x \Rightarrow \forall x \in U, \ h \cdot x \ge 0. \)
This proves that \( U^* \) is closed and completes the proof.

### Example 5.1.

Let \( U = \mathbb{R}^n \). By definition, \( h \in (\mathbb{R}^n)^* \) if
\( \forall x \in \mathbb{R}^n, \ h \cdot x \ge 0 \Rightarrow h \cdot (\pm x) \ge 0 \Rightarrow \pm h \cdot x \ge 0 \Rightarrow h \cdot x = 0. \)
Since this is verified for all \( x \in \mathbb{R}^n \), \( h = 0 \) and \( (\mathbb{R}^n)^* = \{0\} \).

### Example 5.2.

Let \( U = B_r(0) \) for \( r > 0 \). By definition, \( h \in B_r(0)^* \) if
\( \forall x \in B_r(0), \ h \cdot x \ge 0 \Rightarrow h \cdot (\pm x) \ge 0 \Rightarrow \pm h \cdot x \ge 0 \Rightarrow h \cdot x = 0. \)
Moreover, for all \( 0 \neq x \in \mathbb{R}^n \),
\( \frac{r}{2\|x\|}x \in B_r(0) \text{ and } h \cdot \left( \frac{r}{2\|x\|}x \right) = 0 \Rightarrow \forall x \in \mathbb{R}^n, \ h \cdot x = 0 \)
and necessarily \( h = 0 \) and \( B_r(0)^* = \{0\} \).

### Example 5.3.

Let \( U = \{(x,y) : y \ge 0\} \). By definition, \( h = (x^*, y^*) \in U^* \) if
\( \forall x \in \mathbb{R}, \forall y \ge 0, \ x^*x + y^*y \ge 0 \)
\( \Rightarrow \forall x \in \mathbb{R}, \ x^*x \ge 0 \text{ and } \forall y \ge 0, \ y^*y \ge 0 \Rightarrow x^* = 0 \text{ and } y^* \ge 0. \)
Conversely, if \( x^* = 0 \) and \( y^* \ge 0 \), then for all \( x \in \mathbb{R} \) and all \( y \ge 0 \),
\( x^*x + y^*y = y^*y \ge 0 \Rightarrow (x^*, y^*) \in U^* \)
and \( U^* = \{(x^*, y^*) : y^* \ge 0 \text{ and } x^* = 0\} \).

### Example 5.4.

Let $U = \{(x, y) : x \ge 0 \text{ and } y \ge 0\}$. By definition, $(x^*, y^*) \in U^*$ if

$\forall x \ge 0, \forall y \ge 0, \quad x^* x + y^* y \ge 0$

$\Rightarrow \forall x \ge 0, \quad x^* x \ge 0 \text{ and } \forall y \ge 0, \quad y^* y \ge 0 \Rightarrow x^* \ge 0 \text{ and } y^* \ge 0.$

Conversely, if $x^* \ge 0$ and $y^* \ge 0$, then for all $x \ge 0$ and all $y \ge 0$,

$x^* x + y^* y \ge 0 \Rightarrow (x^*, y^*) \in U^*$

and $U^* = \{(x^*, y^*) : y^* \ge 0 \text{ and } x^* \ge 0\} = U.$

We shall need the following properties.

### Theorem 5.4.

(i) For any subsets $U_1$ and $U_2$ of $\mathbb{R}^n$,

$U_1 \subset U_2 \Rightarrow U_2^* \subset U_1^*.$ (5.9)

(ii) Given $U \subset \mathbb{R}^n$,

$(\overline{U})^* = U^*, \quad (\mathbb{R}^+ U)^* = U^*, \quad (\text{co } U)^* = U^*, \quad (\overline{\mathbb{R}^+ \text{co } U})^* = U^*,$ (5.10)

where co $U$ is the convex hull of $U$:

$\text{co } U \stackrel{\text{def}}{=} \{ \lambda x + (1 - \lambda) y : \forall x, y \in U, \lambda \in [0, 1] \}.$ (5.11)

### Remark 5.1.

Given $U \subset \mathbb{R}^n$ such that $0 \in \text{int } U$, then $U^* = \{0\}$. Indeed, there exists a ball $B_r(0) \subset U$. Hence, $U^* \subset B_r(0)^* = \{0\}$ by Example 5.2.

### Proof of Theorem 5.4.

(i) For all $h \in U_2^*$,

$h \cdot x \ge 0, \quad \forall x \in U_2$

and since $U_1 \subset U_2$,

$h \cdot x \ge 0, \quad \forall x \in U_1 \quad \Rightarrow \quad h \in U_1^*.$

(ii) (a) $((\overline{U})^* = U^*)$ From part (i), $U \subset \overline{U}$ implies $(\overline{U})^* \subset U^*$. If $h \in U^*$ and $x \in \overline{U}$, then there exists a sequence $\{x_n\} \subset U$ such that $x_n \to x$. Since $h \in U^*$, then

$h \cdot x_n \ge 0, \quad \forall n,$

and, by continuity of the scalar product, by going to the limit,

$h \cdot x \ge 0 \quad \Rightarrow \forall h \in U^*, \quad h \cdot x \ge 0, \quad \forall x \in \overline{U} \quad \Rightarrow h \in \overline{U}^*.$

(b) ($U^* = (\mathbb{R}^+ U)^*$) From part (i), $U \subset \mathbb{R}^+ U$ implies $(\mathbb{R}^+ U)^* \subset U^*$. Given $h \in U^*$, for all $x \in U$ and $\lambda > 0$,

$h \cdot (\lambda x) = \lambda h \cdot x \ge 0 \quad \Rightarrow h \in (\mathbb{R}^+ U)^*.$

(c) ($U^* = (co U)^*$) From part (i), $U \subset co U$ implies $(co U)^* \subset U^*$. Given $x^* \in U^*$, for all $x$ and $y$ in $U$ and $\lambda \in [0, 1],$

$x^* \cdot (\lambda x + (1 - \lambda)y) = \lambda x^* \cdot x + (1 - \lambda)x^* \cdot y \ge 0 \Rightarrow x^* \in (co U)^*.$

From the first three identities, we get the fourth one

$(\overline{\mathbb{R}^+ co U})^* = (\mathbb{R}^+ co U)^* = (co U)^* = U^*.$

The duality does not distinguish the subset $U$ of $\mathbb{R}^n$ from the closed convex cone in $\mathbb{R}^n$ generated by $U$.

### Theorem 5.5.

(i) For any $U \subset \mathbb{R}^n$, $U \subset (U^*)^*$ and if $U = C$, a nonempty closed convex cone in $\mathbb{R}^n$, then

$C = (C^*)^*.$ (5.12)

For all $U \subset \mathbb{R}^n$,

$(U^*)^* = \overline{\mathbb{R}^+ co U}.$ (5.13)

(ii) Let $U_1 \subset \mathbb{R}^n$ and let $U_2$ be a closed convex cone in $\mathbb{R}^n$. Then

$U_1 \subset U_2 \Longleftrightarrow U_2^* \subset U_1^*.$ (5.14)

Proof. (i) If $x \in U$, then by definition of $U^*$,

$\forall x^* \in U^*, x^* \cdot x \ge 0 \Rightarrow x \in (U^*)^* \Rightarrow U \subset (U^*)^*.$

Now assume that $U = C$, a closed convex cone in $\mathbb{R}^n$. Given $z \in (C^*)^*$, consider the following minimization problem:

$\inf_{x \in C} f(x), f(x) \stackrel{\text{def}}{=} \frac{1}{2} \| x - z \|^2.$

This problem has a unique solution $x_0 \in C$. Indeed, $f$ is continuous and $C$ is closed and convex. Moreover, $f$ has the growth property at infinity (Theorem 5.5, Chapter 2). So it has a bounded lower section in $C$ (Theorem 5.4, Chapter 2). Then by Theorem 5.3 of Chapter 2, we have the existence of a minimizer $x_0 \in C$. Since $f$ is of class $C^2$ on $\mathbb{R}^n$ and its Hessian matrix is the identity matrix, $f$ is strictly convex and $x_0 \in C$ is unique. Moreover, since $C$ is a closed convex cone in $\mathbb{R}^n$, the minimizer $x_0 \in C$ is completely characterized by (3.10) of Corollary 1(iii) to Theorem 3.2:

$\nabla f(x_0) \cdot x_0 = (x_0 - z) \cdot x_0 = 0 \text{ and } \forall x \in C, \nabla f(x_0) \cdot x - (x_0 - z) \cdot x \ge 0.$ (5.15)

We now show that $x_0 = z$. By definition of $C^*$, the second inequality in (5.15) implies that

$(x_0 - z) \in C^*.$ (5.16)

On the other hand, from the first equality in (5.15),

$\| x_0 - z \|^2 = (x_0 - z) \cdot x_0 - (x_0 - z) \cdot z = -(x_0 - z) \cdot z$ (5.17)
