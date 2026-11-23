
Proof. Argue in EA. (weakly descending) is obvious.

Suppose

$$ \lim_{w \to u} f(c, w) = \ell $$

for an \(\ell = 0, 1\).

By (4) we have either \(\exists z \forall u B(z, u, c)\) or \(\exists x \forall y \neg A(x, y, c)\). First consider the case when \(\exists z \forall u B(z, u, c)\). Then \(\forall z \exists y \neg A(x, y, c)\). Hence by (7) either \(\forall b_0 B(s_0, b_0, c)\) or \(\forall b_1 B(s_1(a_0, b_0), b_1, c)\) for some \(a_0, b_0\) with \(A(t_0, a_0, c) \wedge \neg B(s_0, b_0, c)\).

If \(\forall b_0 B(s_0, b_0, c)\), then \(f(c, w) = 0\) for any \(w \ge \max\{t_0, s_0, y_0\}\), where \(y_0 = \mu y . A(t_0, y, c)\). Therefore \(\ell = 0\). Moreover \(f(c, w) = 1\) for \(w < \max\{t_0, s_0, y_0\}\).

Next assume \(\forall b_1 B(s_1(a_0, b_0), b_1, c)\) for the minimal \(a_0, b_0\) such that \(A(t_0, a_0, c) \wedge \neg B(s_0, b_0, c)\). Then let \(a_1\) denote the minimal \(a_1\) such that \(A(t_1(a_0, b_0), a_1, c)\). We have \(f(c, w) = 0\) for any \(w \ge \max\{a_0, b_0, a_1\}\), and hence \(\ell = 0\).

Now consider \(w < \max\{a_0, b_0, a_1\}\). Then \(f(c, w) = 0\) iff \(\max\{t_0, s_0, a_0\} \le w < b_0\). Therefore \(\lambda w . f(c, w)\) changes its values at most three times (when \(\max\{t_0, s_0, a_0\} < b_0 < a_1\)).

Next consider the case when \(\exists y \forall x \neg A(x, y, c)\). We have \(\forall z \exists u \neg B(z, u, c)\). Then \(f(c, w) = 1\) for any \(w\) if \(\forall a_0 \neg A(t_0, a_0, c)\), and \(f(c, w) = 1\) for any \(w \ge \max\{b_0, b_1\}\) if \(\forall a_1 \neg A(t_1(a_0, b_0), a_1, c)\) for the minimal \(a_0, b_0, b_1\) such that \(A(t_0, a_0, c) \wedge \neg B(s_0, b_0, c)\) and \(\neg B(s_1(a_0, b_0), b_1, c)\). Therefore \(\ell = 1\).

Finally assume \(\forall a_1 \neg A(t_1(a_0, b_0), a_1, c)\), and consider \(w < \max\{b_0, b_1\}\). Then \(f(c, w) = 0\) iff \(\max\{t_0, s_0, a_0\} \le w < b_0\). Therefore \(\lambda w . f(c, w)\) changes its values at most two times in this case.

In any case, (reduction) was shown, and \(\lambda w . f(c, w)\) changes its values at most \(1 + 2r = 3\) if \(r = 1\) times for any \(c\), i.e.,

$$ \forall (w_0 < w_1 < \cdots < w_{1+2r}) \exists i \le 1 + 2r [f(c, w_i) = f(c, w_i + 1)]. $$

Hence (lowering) follows.

Lemma 12 with a result due to H. Putnam (Theorem 2 in [7]) yields the

## Theorem 13 Suppose that EA proves

$$ \forall x \exists y A(x, y, c) \leftrightarrow \exists z \forall u B(z, u, c) $$

for quantifier-free \(A, B\).

Then over EA \(\exists z \forall u B(z, u, c)\) is equivalent to a Boolean combination of \(\Sigma^0_1\)-formulas.

Proof. (cf. [7]). Let \( r \) be as in (6). Define \( \Sigma_1^0 Y_k(c) (k \le 1+2r) \) and \( N_k(c) \) by

\( Y_k(c) : \Leftrightarrow \exists w (w_0 < w_1 < \dots < w_{k-1}) \forall i < k [f(c, w_i) \neq f(c, w_i + 1) \wedge f(c, w_{k-1}) = 0] \)
\( N_k(c) : \Leftrightarrow \exists w (w_0 < w_1 < \dots < w_{k-1}) \forall i < k [f(c, w_i) \neq f(c, w_i + 1) \wedge f(c, w_{k-1}) = 1] \)

for \( k > 0 \), and \( Y_0(c) : \Leftrightarrow f(c, 0) = 0, N_0(c) : \Leftrightarrow f(c, 0) = 1 \). Also put \( N_{2r+2}(c) : \Leftrightarrow 0 = 1 \).

Then EA proves that

\( \exists z \forall u B(z, u, c) \leftrightarrow \bigvee \{ Y_k(c) \wedge \neg N_{k+1}(c) : k \le 1 + 2r \} \).

As in Theorems 9, 10 we see the following theorems.

## Theorem 14 Suppose EA \( \vdash \exists z \forall u B(z, u, c) \) for quantifier-free \( B \). Then there exist elementary recursive functions \( f, h \) and a natural number \( K < \omega \) such that

- (weakly descending) EA \( \vdash K > h(c, w) \ge h(c, w + 1) \)
- (lowering) EA \( \vdash f(c, w) \neq f(c, w + 1) \rightarrow h(c, w) > h(c, w + 1) \)
- EA \( \vdash \lim_{w \to \infty} f(c, w) = z \rightarrow \forall u B(z, u, c) \)

## Theorem 15 The 2-consistency RFN\(_{\Pi_2^0}\)(EA) is equivalent over PRA to the fact that every primitive recursive weakly descending chain of natural number < \omega has a limit, or equivalently to the fact that for any primitive recursive sequence \( \{h(c, w)\}_w \) of natural number < \omega the least number \( \min_w \{h(c, w) < w : w \in \omega \} \) exists.

## Remark.

Obviously Theorems 11, 13 and 14 hold for any purely universal extension of EA, eg., EA+CON(EA), PRA.

## A. Nested limit existence rules

Every fragment in the Appendix is an extension of Elementary Recursive Arithmetic EA.

In [2], Beklemishev and Visser gave an elegant axiomatization of \(\Sigma^0_2\)-consequences of \(I\Sigma^0_1\) in terms of the inference rule \((LimR)\) for limit existence principle:

\(\frac{\exists m \forall n \ge m h(n+1) \le h(n)}{\exists m \forall n \ge m h(n) = h(m)} (LimR)\)

Moreover unnested applications of \((LimR)\) is shown to be equivalent to \(I\Pi_1\) (over EA).

This reminds us another axiomatization of \(\Sigma^0_2\)-consequences of \(I\Sigma^0_0\) in [5]. Namely \(I\Sigma^0_1\) is a \(\Sigma^0_1\) conservative extension of \(L\Sigma^{1}_{(-\infty)} = \bigcup_k L\Sigma^{(-k)}_1\), where \(L\Sigma^{(k)}_1\) denotes the schema

\(\exists x_1 \dots \exists x_k \theta(x_1, \dots, x_k) \rightarrow\)
\(\exists x_1 \dots \exists x_k \wedge_{i=1}^k [\exists \vec{y} \theta(x_1, \dots, x_i, \vec{y}) \wedge \forall z < x_i \forall \vec{y} \neg \theta(x_1, \dots, x_{i-1}, z, \vec{y})]\)

for \(\theta \in \Sigma^0_0\) without parameters.

For example \(L\Sigma^{(-1)}_1 = \text{EA}\) and \(L\Sigma^{(-1)}_1 = L\Sigma^{(-1)}_1 = \Pi\Pi_1\).

In this Appendix we show that \(L\Sigma^{(k)}_1\) is equivalent to the \(k\)-nested applications of \((LimR)\). To be precise, let \((LimR)^{(k)} \vdash\) denote the derivability in the \(k\)-nested applications of \((LimR)\): \((LimR)^{(0)} \vdash\) is nothing but EA \(\vdash\), and if \((LimR)^{(k)} \vdash \exists m \forall n \ge m h(n+1) \le h(n)\), then \((LimR)^{(k+1)} \vdash \exists m \forall n \ge m h(n) = h(m)\).

## Theorem 16 \((LimR)^{(k)} \vdash \varphi \Leftrightarrow L\Sigma^{(k)}_1 \vdash \varphi\) for any \(\varphi\).

This is shown by induction on \(k\). The proof is obtained by a slight modification of proofs in [2].

First consider

\((LimR)^{(k)} \vdash L\Sigma^{(-k)}_1\).

Let \(<^{(k)}\) (\(k \ge 1\)) denote the lexicographic order on \(k\)-tuples of natural numbers. Also \((x_1, \dots, x_k)\) denotes an elementary recursive bijective coding of \(k\)-tuples with its inverses \((n)_i\) (\(1 \le i \le k\)). In what follows the superscripts \((k)\) are omitted.

Then \(L\Sigma^{(-k)}_1\) says that if there exists an \(x\) satisfying \(\varphi(x) \equiv \theta((x)_1, \dots, (x)_k)\), then there exists a minimal such \(x\) with respect to \(<^{(k)}\).

We can assume that EA proves

\(\exists i [\forall j \neq i (x_j = y_j) \wedge x_i < y_i] \to \langle x_1, \dots, x_k \rangle < \langle y_1, \dots, y_k \rangle\) (8)

Now given a \(\Delta^0_1\)-formula \(\varphi(x_1, \dots, x_k, x_{k+1})\) without parameters, we want to show \(LS_1^{(k)}\) with \(\theta \equiv \exists x_{k+1} \varphi\).

As in [2] some elementary functions \(g_1, g, h, h'\) are defined successively as follows.

\(g_1(n) = \begin{cases} n & \text{if } \forall y \le n \neg \varphi((y)_1, \dots, (y)_k, (y)_{k+1}) \\ \langle (y)_1, \dots, (y)_k \rangle \text{ otherwise with } y = \mu y \le n \varphi((y)_1, \dots, (y)_k, (y)_{k+1}) \end{cases}\)

\(g(n) = \begin{cases} \langle (n)_1, \dots, (n)_k \rangle & \text{if } \exists u \le (n)_{k+1} \varphi((n)_1, \dots, (n)_k, u) \\ g_1(n) & \text{otherwise} \end{cases}\)

\(h(0) = g(0)\) and

\(h(n+1) = \begin{cases} g(n+1) & \text{if } \forall m, k \le n (k \neq m \to g(k) \neq g(m)) \\ g(n+1) & \text{if } \exists m \le n (g(n+1) = g(m)) \text{ and } g(n+1) <^{(k)} h(n) \\ h(n) & \text{otherwise} \end{cases}\)

Observe that \(h(n) \le \max\{g(m) : m \le n\}\), and hence \(h\) is elementary.

\(h'(x) = \begin{cases} h(x) & \text{if } \exists m \le x \varphi((n)_1, \dots, (n)_k, (n)_{k+1}) \\ 0 & \text{otherwise} \end{cases}\)

Then EA proves that \(h'\) is eventually decreasing with respect to \(<^{(k)}\): \(\exists m \forall n \ge m h'(n+1) <^{(k)} h'(n)\). Therefore \(h'_1(n) = (h'(n))_1\) is eventually decreasing. Hence \(\exists y_1 [y_1 = \lim_{x \to \infty} h'_1(x)]\) in (LimR^{(1)}).

This in turn implies that \(\langle (h'(n))_2, \dots, (h'(n))_k \rangle\) is eventually decreasing with respect to \(<^{(k-1)}\). Therefore \(h'_2(n) = (h'(n))_2\) is eventually decreasing demonstrably in (LimR^{(1)}). Hence \(\exists y_2 [y_2 = \lim_{x \to \infty} h'_2(x)]\) in (LimR^{(2)}), and so on. Therefore \(\exists y [y = \lim_{x \to \infty} h'(x)]\) in (LimR^{(k)}).

Now assuming \(\exists x_1 \dots \exists x_{k+1} \theta(x_1, \dots, x_k, x_{k+1})\), we see as in [2] that \(y = \lim_{x \to \infty} h'(x) = \lim_{x \to \infty} h(x)\), and the limit \(y\) is the minimum of \(\{(x_1, \dots, x_k) : \exists x_{k+1} \theta(x_1, \dots, x_k, x_{k+1})\}\) with respect to the lexicographic order \(<^{(k)}\) as desired.

Next assume by IH that

\(LS_1^{(k)} \vdash \exists m \forall n \ge m h(n+1) \le h(n)\).

We need to show

\(LS_1^{(k+1)} \vdash \exists m \forall n \ge m h(n) = h(m)\).
