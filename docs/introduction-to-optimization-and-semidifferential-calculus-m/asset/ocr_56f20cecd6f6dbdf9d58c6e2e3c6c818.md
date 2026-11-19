In a normed vector space \( E \), a compact subset \( U \) of \( E \) is closed and bounded, but the converse is generally not true except in finite-dimensional normed vector spaces.

**Theorem 4.3** (Bolzano–Weierstrass). If \( U \) is an infinite subset of a compact set \( K \) in a metric space, then \( U \) has a limit point in \( K \).\(^{18}\) \(^{19}\)

As a consequence of this theorem, we have the following useful result.

**Theorem 4.4.** Let \( K, \emptyset \neq K \subset \mathbb{R}^n \), be compact. Any sequence \(\{x_n\}\) in \( K \) has a convergent subsequence \(\{x_{n_k}\}\) to a point \( x \) of \( K \):

\(\exists \{x_{n_k}\} \text{ and } \exists x \in K \text{ such that } x_{n_k} \to x \in K.\)

# ## 4.3 Functions

# ### 4.3.1 Definitions and Convention

Let \( n \ge 1 \) and \( m \ge 1 \) be two integers and \( f : D_f \to \mathbb{R}^m \) be a function defined on a domain \( D_f \) in \( \mathbb{R}^n \). Since it is always possible to arbitrarily extend the definition of a function from its initial domain of definition \( D_f \) to all of \( \mathbb{R}^n \), we adopt the following convention.

**Convention 4.1.** All functions \( f : D_f \subset \mathbb{R}^n \to \mathbb{R}^m \) in this book have domain \( D_f = \mathbb{R}^n \).

**Definition 4.9.** (i) A real-valued function of a real variable is a function \( f : \mathbb{R} \to \mathbb{R} \), and a real-valued function of several real variables is a function \( f : \mathbb{R}^n \to \mathbb{R}, n \ge 2 \).
(ii) A vector function is a function \( f : \mathbb{R}^n \to \mathbb{R}^m \) for some \( m \ge 2 \).

**Definition 4.10.** Let \( n \ge 1 \) and \( m \ge 1 \) be two integers. Denote by

\(\{e_j^m \in \mathbb{R}^m : 1 \le j \le m\} \text{ and } \{e_i^n \in \mathbb{R}^n : 1 \le i \le n\}\)

the respective canonical orthonormal bases associated with \( \mathbb{R}^m \) and \( \mathbb{R}^n \), respectively.

(i) A function \( A : \mathbb{R}^n \to \mathbb{R}^m \) is linear if

\(\forall x, y \in \mathbb{R}^n, \forall \alpha, \beta \in \mathbb{R}, \quad A(\alpha x + \beta y) = \alpha A(x) + \beta A(y). \quad (4.3)\)

(ii) By convention, the \( m \times n \) matrix \(\{A_{ij}\}\) associated with \( A \) will also be denoted \( A \):

\(A_{ij} \stackrel{\text{def}}{=} e_i^m \cdot A e_j^n, \quad Ax \cdot y = \sum_{i=1}^m \sum_{j=1}^n A_{ij} x_j y_i. \quad (4.4)\)