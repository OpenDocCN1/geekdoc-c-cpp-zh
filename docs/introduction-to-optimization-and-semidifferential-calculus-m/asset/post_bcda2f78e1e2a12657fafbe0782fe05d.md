
When \( U \) is a nonempty compact subset of \( \mathbb{R}^n \) (that is, bounded and closed), any function \( f \) proper for the infimum has a bounded lower section in \( U \).

## Theorem 5.3

Let \( U, \emptyset \neq U \subset \mathbb{R}^n \), be closed.

- (i) If \( f : U \to \mathbb{R} \cup \{+\infty\} \) is lsc on \( U \) with a bounded lower section in \( U \), then

  \(\exists a \in U \text{ such that } f(a) = \inf_{x \in U} f(x) \in \mathbb{R}.\) (5.5)

- (ii) If \( f : U \to \mathbb{R} \cup \{-\infty\} \) is usc on \( U \) with a bounded upper section in \( U \), then

  \(\exists b \in U \text{ such that } f(b) = \sup_{x \in U} f(x) \in \mathbb{R}.\) (5.6)

## Example 5.2 (distance function)

Let \( U, \emptyset \neq U \subset \mathbb{R}^n \), be closed. Given \( x \in \mathbb{R}^n \), there exists \( \hat{x} \in U \) such that

\( d_U(x) \stackrel{\text{def}}{=} \inf_{y \in U} \|x - y\| = \|x - \hat{x}\| \) (5.7)

and

\(\forall x_1, x_2 \in \mathbb{R}^n, \quad |d_U(x_2) - d_U(x_1)| \le \|x_2 - x_1\|.\) (5.8)

To show this, consider the infimum

\(\inf_{y \in U} f(y), \quad f(y) \stackrel{\text{def}}{=} \|y - x\|^2.\)

The function \( f \) is continuous and hence lsc on \( \mathbb{R}^n \). For any \( y_0 \in U \) and \( k = \|y_0 - x\|^2 \), the lower section

\( F_k \stackrel{\text{def}}{=} \left\{ y \in U : \|y - x\|^2 \le \|y_0 - x\|^2 \right\} \)

is not empty, since \( y_0 \in F_k \), and bounded since

\(\forall y \in F_k, \quad \|y\| \le \|x\| + \|y - x\| \le \|x\| + \|y_0 - x\| \le \|x\| + \sqrt{k}.\)

\( f \) has a bounded lower section in \( U \). By Theorem 5.3(i), there exists a minimizer \( \hat{x} \in U \). For all \( y \in U \),

\(\begin{aligned} \|x_2 - y\| \le \|x_1 - y\| + \|x_2 - x_1\| \Rightarrow \inf_{y \in U} \|x_2 - y\| \le \inf_{y \in U} \|x_1 - y\| + \|x_2 - x_1\| \\ \Rightarrow \forall x_1, x_2 \in \mathbb{R}^n, \quad d_U(x_2) - d_U(x_1) \le \|x_2 - x_1\|. \end{aligned}\)

By interchanging the roles of \( x_1 \) and \( x_2 \), we get \( |d_U(x_2) - d_U(x_1)| \le \|x_2 - x_1\| \).

## Example 5.3 (distance function)

Let \( U, \emptyset \neq U \subset \mathbb{R}^n \) (not necessarily closed) and \( x \in \mathbb{R}^n \). As in the previous example, define

\( d_U(x) \stackrel{\text{def}}{=} \inf_{y \in U} \|x - y\| \) (5.9)

As \( U \subset \overline{U} \), then \( d_U(x) \ge d_{\overline{U}}(x) \). However, since the function \( y \mapsto \|y - x\| \) is continuous, it is usc and by Theorem 5.2, \( d_U(x) = d_{\overline{U}}(x) \).

## 5.3 Growth Property at Infinity

A simple condition to ensure that a function has a bounded lower section in an unbounded \( U \) is that the function goes to \( +\infty \) as the norm of \( \|x\| \) tends to infinity.

### Definition 5.2

Let \( U, \varnothing \neq U \subset \mathbb{R}^n \), be unbounded in \( \mathbb{R}^n \). The function \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) has the *growth property* in \( U \) if

\(\lim_{x \in U, \|x\| \to \infty} f(x) = +\infty.\)

### Theorem 5.4

Let \( U, \varnothing \neq U \subset \mathbb{R}^n \), be unbounded. If \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) has *the growth property* in \( U \), then it has a nonempty lower section in \( U \).

Proof. We show that there exists a \( k \in \mathbb{R} \) such that the lower section \( F_k = \{x \in U : f(x) \le k\} \) is nonempty and bounded. By definition, \( U = \cup_{k \in \mathbb{R}} F_k \) and as \( U \neq \varnothing \), \( \exists k \in \mathbb{R} \) such that \( F_k \neq \varnothing \). By the growth property,

\(\exists R(k) > 0 \text{ such that } \forall x \in U \text{ and } \|x\| > R(k), \quad f(x) > k.\)

As a result,

\(F_k = \{x \in U : f(x) \le k\} \subset \{x \in U : \|x\| \le R(k)\}\)

and \( F_k \) is nonempty and bounded.

Consider a few generic examples.

### Example 5.4

The functions \( f(x) = |x| \) and \( f(x) = x^2 \) have the growth property in \( \mathbb{R} \).

### Example 5.5

The function \( f(x) = x - b \) does not have the growth property in \( \mathbb{R} \). Pick a sequence \( x_n = -n \) of positive integers \( n \) going to infinity.

### Example 5.6

The function \( f(x) = \sin x + (1+x)^2 \) has the growth property in \( \mathbb{R} \). Indeed

\( f(x) \ge -1 + (1+x)^2 = x^2 - 2x \to +\infty \)

as \( |x| \to \infty \).

### Example 5.7

Consider the function

\( f(x_1, x_2) = (x_1 + x_2)^2. \)

\( f \) does not have the growth property in \( \mathbb{R}^2 \): pick the sequence \( ((n, -n)), n \ge 1 \),

\( f(n, -n) = (n - n)^2 = 0 \neq +\infty. \)

However, \( f \) has the growth property in

\( U = \{(x_1, 0) : x_1 \in \mathbb{R}\} \)

since

\( f(x) = x_1^2 \to +\infty \)

as \( |x_1| \) goes to \( +\infty \) in \( U \).

## Theorem 5.5

Given \( a \in \mathbb{R}^n \), the functions \( x \mapsto f(x) = \|x - a\|^p, p \ge 1 \), have the growth property in \( \mathbb{R}^n \).

### Proof

For all \( x \neq 0 \),

\( f(x) = \|x\|^p \left\| \frac{x}{\|x\|} - \frac{a}{\|x\|} \right\|^p. \)

As \( \|x\| \to \infty \), the term

\( \left\| \frac{x}{\|x\|} - \frac{a}{\|x\|} \right\| \)

converges to 1 and its \( p \)th power also converges to 1. For \( p \ge 1, \|x\|^p \to +\infty \) as \( \|x\| \) goes to \( +\infty \). The limit of \( f(x) \) is the product of the two limits.

In the next example we use the following technical results. Recall that an \( n \times n \) matrix is symmetric if \( A^T = A \), where \( A^T \) denotes the matrix transpose of a matrix \( A \).

### Definition 5.3

A symmetric matrix \( A \) is positive definite (resp., positive semidefinite) if

\( \forall x \in \mathbb{R}^n, x \neq 0, (Ax) \cdot x > 0 \text{ (resp., } \forall x \in \mathbb{R}^n, (Ax) \cdot x \ge 0). \)

This property will be denoted \( A > 0 \) (resp., \( A \ge 0 \)).

### Lemma 5.1

A symmetric matrix \( A \) is positive definite if and only if

\( \exists \alpha > 0, \forall x \in \mathbb{R}^n, (Ax) \cdot x \ge \alpha \|x\|^2. \)

If \( A > 0 \), the inverse \( A^{-1} \) exists.

### Proof

(<=>) If there exists \( \alpha > 0 \) such that \( (Ax) \cdot x \ge \alpha \|x\|^2 \) for all \( x \in \mathbb{R}^n \), then

\( \forall x \in \mathbb{R}^n, x \neq 0, (Ax) \cdot x \ge \alpha \|x\|^2 > 0 \)

and \( A > 0 \).

(=>) Conversely, if \( A > 0 \), then

\( \forall x \in \mathbb{R}^n, (Ax) \cdot x \ge 0. \)

Assume that there exists no \( \alpha > 0 \) such that

\( \forall x \in \mathbb{R}^n, (Ax) \cdot x \ge \alpha \|x\|^2. \)

So for each integer \( k > 0 \), there exists \( x_k \) such that

\( 0 \le Ax_k \cdot x_k < \frac{1}{k} \|x_k\|^2 \Rightarrow x_k \neq 0. \)

The notation \( A \) will be used for both the linear map \( A : \mathbb{R}^m \to \mathbb{R}^m \) and its associated \( m \times n \) matrix. Similarly, the notation \( A^T \) will be used for both the linear map \( A^T : \mathbb{R}^m \to \mathbb{R}^n \) and its associated \( n \times m \) matrix.

By dividing by \( \|x_k\|^2 \) we get

\[ 0 \le A \frac{x_k}{\|x_k\|} \cdot \frac{x_k}{\|x_k\|} < \frac{1}{k} \Rightarrow \lim_{k \to \infty} A \frac{x_k}{\|x_k\|} \cdot \frac{x_k}{\|x_k\|} = 0. \]

The points \( s_k = x_k / \|x_k\| \) belong to the sphere \( S = \{x \in \mathbb{R}^n : \|x\| = 1\} \) which is compact in \( \mathbb{R}^n \). By the theorem of Bolzano-Weierstrass (see Chapter 1, Theorem 4.4), there exists a subsequence \( \{s_{k_l}\} \) of \( \{s_k\} \) that converges to a point \( s \) of \( S \):

\[ \exists s, \|s\| = 1 \text{ such that } 0 = \lim_{l \to \infty} A s_{k_l} \cdot s_{k_l} = A s \cdot s. \]

Therefore,

\[ \exists s \ne 0 \text{ such that } As \cdot s = 0 \Longrightarrow A \not> 0. \]

This contradicts the assumption that \( A > 0 \) and proves the result. To show that \( A \) is invertible, it is sufficient to check that under the assumption \( A > 0 \), the linear map \( A : \mathbb{R}^n \to \mathbb{R}^n \) is injective, that is, \( Ax = 0 \) implies \( x = 0 \). From the previous result, it is readily seen that

\[ Ax = 0 \Rightarrow 0 = Ax \cdot x \ge \alpha \|x\|^2 \Rightarrow x = 0. \quad \square \]

## Example 5.8

Let \( A > 0 \) be an \( n \times n \) symmetric matrix. Associate with \( A \) and \( b \in \mathbb{R}^n \) the following real-valued function:

\[ f(x) = \frac{1}{2}(Ax) \cdot x + b \cdot x, \quad x \in \mathbb{R}^n. \]

By Lemma 5.1 applied to \( A \), there exists \( \alpha > 0 \) such that

\[ \forall x \in \mathbb{R}^n, \quad Ax \cdot x \ge \alpha \|x\|^2 \]

and

\[ f(x) = \frac{1}{2}(Ax) \cdot x + b \cdot x \quad \Longrightarrow \quad f(x) \ge \frac{1}{2}\alpha \|x\|^2 - \|b\| \|x\|. \]

The function \( f \) has the growth property in \( \mathbb{R}^n \). Since \( f \) is polynomial, it is continuous and as \( U = \mathbb{R}^n \) is closed, there exists a minimizer. \(\square\)

## 5.4 Some Properties of the Set of Minimizers

Recall that, in the proof of Theorem 5.1 for the infimum of a function \( f \) with respect to \( U \), the set of minimizers \( \text{argmin } f(U) \) is given by

\[ \text{argmin } f(U) = \bigcap_{k > m} F_k, \text{ where } m = \inf f(U) \text{ and } F_k = \{x \in U : f(x) \le k\}. \]

So a number of properties of \( \text{argmin } f(U) \) can be obtained from those of the \( F_k \)'s.

If a vector \( v \in \mathbb{R}^n \) is considered as an \( n \times 1 \) matrix, the product \( (Ax) \cdot x \) can be rewritten as the product of three matrices \( x^t Ax \) and \( b \cdot x \) can be written as the product of two matrices \( b^t x \).
