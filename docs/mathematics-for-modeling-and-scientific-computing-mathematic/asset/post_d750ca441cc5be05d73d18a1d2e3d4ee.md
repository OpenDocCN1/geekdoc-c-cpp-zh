
## A Peetre–Tartar Equivalence Theorem

The purpose of this appendix is to study the following lemma and some of its applications.

LEMMA A3.1.– Let $E$ be a Banach space and let $F, G$ be normed spaces. Let $A \in \mathscr{L}(E, F)$ and $B \in \mathscr{L}(E, G)$. We assume that:

- i) B is compact;
- ii) There exist $\mu, \nu > 0$, such that for all $x \in E$, we have

$\nu(\|Ax\|_F + \|Bx\|_G) \leqslant \|x\|_E \leqslant \mu(\|Ax\|_F + \|Bx\|_G)$.

Thus, Ker(A) is of finite dimension and Ran(A) is closed.

PROOF.– The inequality on the left-hand side in ii) simply expresses the continuity of the operators A and B. The inequality on the right-hand side proves that $x \mapsto \|Ax\|_F + \|Bx\|_G$ is a norm over E, equivalent to the norm $\|\cdot\|_E$.

We first note that Ker(A) is a subspace of E, closed because A is continuous. Over Ker(A), relation ii) becomes $\nu\|Bx\|_G \leqslant \|x\|_E \leqslant \mu\|Bx\|_G$. We deduce from this that $B|_{\text{Ker}(A)}$ is injective and thus 0 is not an eigenvalue of $B|_{\text{Ker}(A)}$. Let $(u_n)_{n \in \mathbb{N}}$ be a normed sequence of elements of Ker(A): for all $n \in \mathbb{N}$, we have $Au_n = 0$ and $\|u_n\|_E = 1$. As B is compact, we can extract from it a subsequence, such that $Bu_{n_k}$ has a limit in G as $k \to \infty$. However, $\|u_{n_k} - u_{n_l}\|_E \leqslant \mu\|Bu_{n_k} - Bu_{n_l}\|_G$ proves that $(u_{n_k})_{k \in \mathbb{N}}$ is a Cauchy sequence in the complete space E, thus it converges in E. We have thus shown that the unit sphere of Ker(A) is compact, which implies, according to Riesz’s lemma (see [GOU 11, Theorem 5.13]), that Ker(A) is of finite dimension.

We then set \( T : u \in E \mapsto (Au, Bu) \in F \times G \). Thus, \( T \) is continuously linear and \( \|Tu\| = \|Au\|_F + \|Bu\|_G \) satisfies \( \nu \|Tu\| \le \|u\|_E \le \mu \|Tu\| \). This proves that:

- \( T \) is injective;
- Ran(\( T \)) is closed. Indeed, if \( (T(u_n)) \) converges towards \( t = (t_1, t_2) \in F \times G \), then \( \|u\|_E \le \mu \|Tu\| \) implies that \( (u_n)_{n \in \mathbb{N}} \) is Cauchy in \( E \), and thus has a limit \( u \) there. By continuity of \( A \) and \( B \), it follows that \( Tu_n \) converges towards \( Tu = (Au, Bu) = (t_1, t_2) \in \text{Ran}(T) \). As a consequence, we find that \( T \) is invertible from \( E \) over \( \text{Ran}(T) \), with continuous \( T^{-1} \) of norm \( \le 1/\nu \).

Let \( (u_n)_{n \in \mathbb{N}} \) be a sequence in \( E \), such that \( \lim_{n \to \infty} Au_n = a \in F \); we seek to show that $a \in \text{Ran}(A)$, i.e. that there exists $u \in E$, such that $a = Au$. We set

$d_n = \text{dist}(u_n, \text{Ker}(A)) = \inf\{\|u_n - w\|_E, w \in \text{Ker}(A)\}$.

We have seen that Ker(\( A \)) is of finite dimension, thus there exists \( w_n \in \text{Ker}(A) \), such that

$d_n = \|u_n - w_n\|_E$

(we can return to a continuous function over a compact set). We have \( Au_n = A(u_n - w_n) \), which tends towards $a$ in $E$. We shall show that $v_n = (u_n - w_n)$ is bounded. Let us assume that $\lim_{n \to \infty} \|v_n\|_E = \infty$. Thus, $V_n = \frac{v_n}{\|v_n\|_E}$ is of norm 1 and such that $\lim_{n \to \infty} AV_n = 0$. Furthermore, $B$ being compact, $BV_n$ has a subsequence, which we continue to label by the index $n$, which converges towards an element $b$ of $G$. We thus have $\lim_{n \to \infty} Tv_n = (AV_n, BV_n) = (0, b)$. However, we have seen that $T$ is of closed image, thus there exists $V \in E$, such that $b = BV$ and $0 = AV$. We thus obtain

$V_n = T^{-1}TV_n \xrightarrow[n \to \infty]{} T^{-1}(0, b) = T^{-1}(0, BV) = V \in \text{Ker}(A)$.

Now, we remark that

\(\begin{aligned} \text{dist}(V_n, \text{Ker}(A)) &= \inf \left\{ \left\| \frac{u_n - w_n}{\|v_n\|_E} - w \right\|_E, w \in \text{Ker}(A) \right\} \\ &= \frac{1}{\|v_n\|_E} \inf \{ \|u_n - z\|_E, z \in \text{Ker}(A) \} = \frac{d_n}{\|v_n\|_E} \\ &= \frac{1}{\|v_n\|_E} \|u_n - w_n\|_E = 1. \end{aligned}\)

By taking $n$ tending towards $+\infty$, we arrive at $\text{dist}(V, \text{Ker}(A)) = 1$, which contradicts the fact that $V \in \text{Ker}(A)$. We deduce from this that $v_n = (u_n - w_n)$ is bounded. As $B$ is compact, we can assume (even if it means extracting a subsequence) that $Bv_n$ converges towards $b$ in $G$. It follows that $Tv_n = (Av_n, Bv_n) = (Au_n, Bv_n)$ converges towards $(a, b) \in \text{Ran}(T)$, since $\text{Ran}(T)$ is closed. Thus, there exists $u \in E$, such that $a = Au$ and $b = Bu$. We conclude from this that $\text{Ran}(A)$ is closed.

By making use of this statement with $E = L^2([0, L])$, $F = G = H^{-1}([0, L])$, $A = \frac{d}{dx}$ and $B = 1$, the canonical embedding, we demonstrate lemma 2.13, useful for the analysis of the Stokes problem. Property ii) results from the demonstration of lemma 2.12. The compactness of the injection operator $B$ is a consequence of the Rellich-Kondrazhov theorem (GOU 11, Corollary 7.58) and the Schauder theorem, which ensures that if $T \in \mathcal{L}(X, Y)$ is compact, then the adjoint $T^* \in \mathcal{L}(Y^*, X^*)$ is also compact [BRÉ 05, Theorem VI.14].

As is demonstrated in [TAR 87], this statement allows us to establish reasonably directly a number of useful results for the analysis of partial differential equations or for the analysis of numerical methods.

LEMMA A3.2.– In addition to the assumptions of lemma A3.1, we assume that there exists $L \in \mathcal{L}(E, H)$, where $H$ is a normed space, such that iii) $\text{Ker}(A) \subset \text{Ker}(L)$.

Thus, there exists $C > 0$, such that

$||Lu||_H \leqslant C ||L|| ||Au||_F$

for all $u \in E$.

PROOF.– As $\text{Ker}(A)$ is of finite dimension, it has a topological supplement$^1$, see [BRÉ 05, Section II.4], which we signify with $Z$. This results from the preceding argument that $A$ is bijective from $Z$ in $\text{Ran}(A)$. We use $D$ to represent the reciprocal bijection. By returning to the arguments used to prove lemma A3.1, we can show that there exists $C > 0$, such that for all $u \in Z$, we have$^2 ||u||_E \leqslant C ||Au||_F$, i.e. $||Dy||_E \leqslant C ||y||_F$ for all $y \in \text{Ran}(A)$. Assumption iii) allows us to write $Lu = LDAu$ for all $u \in E$, since $(I - D)Au \in \text{Ker}(A)$. We deduce from this $||Lu||_H \leqslant C ||L|| ||Au||_F$.

Here are a few examples of applications of this Lemma:

1 This signifies that $Z$ is closed and that all elements $x \in E$ decompose uniquely into the form $x = y + z$, with $y \in \text{Ker}(A)$ and $z \in Z$.

2 We use *reductio ad absurdum* by taking a sequence of elements of $Z$, such that $||u_n||_E = 1$ and $\lim_{n \to \infty} Au_n = 0$. Thus, we can assume that $Bu_n$ tends towards $b \in G$, i.e. that $Tu_n \to (0, b)$. However, according to ii), $(u_n)_{n \in \mathbb{N}}$ is Cauchy in the complete space $E$ and thus converges towards $u \in Z$, as $Z$ is closed. It follows that $Au = 0$, while $u \in Z$, a topological supplement of $\text{Ker}(A)$, and $||u||_E = 1$, a contradiction.

### Numerical integration:

We use an approximate integration formula [A2.3] over $[0, 1]$, written as $I_M$, which we assume to be $\mathbb{P}_r$-exact. We represent with $L$ the operator

$L : u \in C^{r+1}([0, 1]) \longrightarrow \int_0^1 u(y) dy - I_M[u] \in \mathbb{R}.$

We set $A : u \longmapsto \frac{d^{r+1}u}{dx^{r+1}} \in \mathscr{L}(C^{r+1}([0, 1]), C^0([0, 1]))$. Assumption iii) is satisfied: $\text{Ker}(A) = \mathbb{P}_r \subset \text{Ker}(L)$. Finally, we use $B$ to represent the canonical embedding of $C^{r+1}([0, 1])$ in $C^0([0, 1])$. The Arzela-Ascoli theorem (see [GOU 11, Theorem 7.49]) ensures that $B$ is a compact operator: i) is satisfied. Evidently, we have

$\|u\|_{C^{r+1}} = \max \left\{ \left| \frac{d^k u}{dx^k}(x) \right|, x \in [0, 1], k \in \{0, ..., r+1\} \right\} \geqslant \|u\|_{C^0} + \left\| \frac{d^{r+1}u}{dx^{r+1}} \right\|_{C^0}.$

To obtain ii), the existence of a constant $C > 0$ remains yet to be demonstrated, such that for all $u \in C^{r+1}([0, 1])$, we have

$\|u\|_{C^{r+1}} \leqslant C \left( \|u\|_{C^0} + \left\| \frac{d^{r+1}u}{dx^{r+1}} \right\|_{C^0} \right).$

We use *reductio ad absurdum* by assuming that we can present a sequence of functions of class $C^{r+1}$, such that

$\|u_n\|_{C^{r+1}} = 1 \quad \text{and} \quad \lim_{n \to \infty} \left( \|u_n\|_{C^0} + \left\| \frac{d^{r+1}u_n}{dx^{r+1}} \right\|_{C^0} \right) = 0. \quad [\text{A3.1}]$

By again evoking the Arzela-Ascoli theorem, we can assume (potentially at the cost of extracting subsequences) that all the sequences $(\frac{d^k u_n}{dx^k})_{n \in \mathbb{N}^*}$ for $k \in \{0, ..., r\}$, converge uniformly over $[0, 1]$ and we write their respective limits as $\ell_k \in C^0([0, 1])$. However, we have

$\frac{d^k u_n}{dx^k}(x) = \frac{d^k u_n}{dx^k}(0) + \int_0^x \frac{d^{r+1}u_n}{dx^{r+1}}(y) dy.$

As $n \to \infty$, we deduce from this that

$\ell_r(x) = \ell_r(0) + 0$

is constant. We apply the same reasoning by reducing the order of differentiation to show that the functions $\ell_k$ are polynomials of degree $r-k$ and in particular $\ell_0 \in \mathbb{P}_r$
