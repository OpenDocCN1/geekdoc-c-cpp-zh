# A. Nested limit existence rules

Every fragment in the Appendix is an extension of Elementary Recursive Arithmetic EA.

In [2], Beklemishev and Visser gave an elegant axiomatization of \(\Sigma^0_2\)-consequences of \(I\Sigma^0_1\) in terms of the inference rule \((LimR)\) for limit existence principle:

\(\frac{\exists m \forall n \ge m h(n+1) \le h(n)}{\exists m \forall n \ge m h(n) = h(m)} (LimR)\)

Moreover unnested applications of \((LimR)\) is shown to be equivalent to \(II\Pi_1\) (over EA).

This reminds us another axiomatization of \(\Sigma^0_2\)-consequences of \(I\Sigma^0_0\) in [5]. Namely \(I\Sigma^0_1\) is a \(\Sigma^0_1\) conservative extension of \(L\Sigma^{1}_{(-\infty)} = \bigcup_k L\Sigma^{(-k)}_1\), where \(L\Sigma^{(k)}_1\) denotes the schema

\(\exists x_1 \dots \exists x_k \theta(x_1, \dots, x_k) \rightarrow\)
\(\exists x_1 \dots \exists x_k \wedge_{i=1}^k [\exists \vec{y} \theta(x_1, \dots, x_i, \vec{y}) \wedge \forall z < x_i \forall \vec{y} \neg \theta(x_1, \dots, x_{i-1}, z, \vec{y})]\)

for \(\theta \in \Sigma^0_0\) without parameters.

For example \(L\Sigma^{(-1)}_1 = \text{EA}\) and \(L\Sigma^{(-1)}_1 = L\Sigma^{(-1)}_1 = \Pi\Pi_1\).

In this Appendix we show that \(L\Sigma^{(k)}_1\) is equivalent to the \(k\)-nested applications of \((LimR)\). To be precise, let \((LimR)^{(k)} \vdash\) denote the derivability in the \(k\)-nested applications of \((LimR)\): \((LimR)^{(0)} \vdash\) is nothing but EA \(\vdash\), and if \((LimR)^{(k)} \vdash \exists m \forall n \ge m h(n+1) \le h(n)\), then \((LimR)^{(k+1)} \vdash \exists m \forall n \ge m h(n) = h(m)\).

# Theorem 16 \((LimR)^{(k)} \vdash \varphi \Leftrightarrow L\Sigma^{(k)}_1 \vdash \varphi\) for any \(\varphi\).

This is shown by induction on \(k\). The proof is obtained by a slight modification of proofs in [2].

First consider

\((LimR)^{(k)} \vdash L\Sigma^{(-k)}_1\).

Let \(<^{(k)}\) (\(k \ge 1\)) denote the lexicographic order on \(k\)-tuples of natural numbers. Also \((x_1, \dots, x_k)\) denotes a(n elementary recursive) bijective coding of \(k\)-tuples with its inverses \((n)_i\) (\(1 \le i \le k\)). In what follows the super scripts \((k)\) are omitted.

Then \(L\Sigma^{(-k)}_1\) says that if there exists an \(x\) satisfying \(\varphi(x) \equiv \theta((x)_1, \dots, (x)_k)\), then there exists a minimal such \(x\) with respect to \(<^{(k)}\).