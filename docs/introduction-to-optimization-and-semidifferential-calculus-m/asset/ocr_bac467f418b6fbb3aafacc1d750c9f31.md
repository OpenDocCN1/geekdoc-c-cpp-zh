on the dual cones (Theorem 5.4). Moreover, we know that if \( C_f(x) \) is a closed convex cone in 0, the necessary condition (6.10) is equivalent to the dual condition (6.11) (Theorem 5.5(ii)). So, in general, the dual condition will be weaker than the *primal* condition (6.10) since it is equivalent to the weaker condition

\( T_U(x) \subset T_U(x)^{**} \subset C_f(x)^{**} = \overline{\text{co}} C_f(x). \) (6.12)

Unfortunately, \( C_f(x) \) is not always a closed convex cone.

# **Lemma 6.1.**

+   (i) \( C_f(x) \) is a cone in 0.

+   (ii) If for each \( v \in \mathbb{R}^n \) the semidifferential \( d_H f(x; v) \) exists, then the mapping \( v \mapsto d_H f(x; v) \) is continuous and \( C_f(x) \) is a closed cone in 0.

**Proof.** (i) Since

\( \forall \alpha > 0, \quad \overline{d}_H f(x; \alpha v) = \alpha \overline{d}_H f(x; v) \ge 0, \)

\( C_f(x) \) is a cone in 0.

(ii) To prove that \( C_f(x) \) is closed, it is sufficient to prove that all Cauchy sequences \( \{v_n\} \subset C_f(x) \) converge in \( C_f(x) \). Let \( v \) be the limit of the sequence \( \{v_n\} \) in \( \mathbb{R}^n \). Since, by assumption, \( d_H f(x; v) \) exists, we get by definition,

\( d_H f(x; v) = \lim_{\substack{t \searrow 0 \\ v_n \to v}} \frac{f(x + tv_n) - f(x)}{t} = \lim_{\substack{t \searrow 0 \\ v_n \to v, n \to \infty}} \frac{f(x + tv_n) - f(x)}{t} = \lim_{v_n \to v} d_H f(x; v_n). \)

Hence, the map \( v \mapsto d_H f(x; v) \) is continuous. But, since for all \( n, d_H f(x; v_n) \ge 0 \), by going to the limit, we get \( d_H f(x; v) \ge 0 \) and \( v \in C_f(x) \). So, the cone \( C_f(x) \) is closed.

We summarize our observations.

# **Theorem 6.3.** Let \( U \subset \mathbb{R}^n \), \( x \in U \), and \( f : \mathbb{R}^n \to \mathbb{R} \).

+   (i) \( T_U(x) \subset C_f(x) \Rightarrow C_f(x)^* \subset T_U(x)^* \Rightarrow T_U(x) \subset C_f(x)^{**} = \overline{\text{co}} C_f(x). \)

+   (ii) If \( C_f(x) \) is a closed convex cone in 0 (in particular, this is true when \( f \) is Fréchet differentiable in \( x \) or when \( f \) is concave on a neighborhood of \( x \)), then

\( T_U(x) \subset C_f(x) \iff C_f(x)^* \subset T_U(x)^*. \)

+   (iii) When \( f \) is Fréchet differentiable at \( x \), then \( C_f(x) \) is a closed convex cone in 0 (in fact a closed half-space) and

\( C_f(x)^* = \{ \lambda \nabla f(x) : \forall \lambda \ge 0 \}. \)

The necessary optimality condition (6.10) is equivalent to

\( \{ \lambda \nabla f(x) : \forall \lambda \ge 0 \} \subset T_U(x)^* \) (6.13)

or simply

\( \nabla f(x) \in T_U(x)^*. \) (6.14)

If \( x \in \text{int } U \), then condition (6.14) implies that \( \forall \nabla f(x) = 0 \).