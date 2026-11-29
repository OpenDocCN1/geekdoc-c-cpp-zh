is a Lipschitz extension of \(f\) satisfying (i) and (ii). By inequalities (*),

$$
\|h\|_{BV(\mathbb R^n)} \le \|g_i\|_{L^1(V)} + \|D\varphi\|_{L^\infty(V)}\|g_i\|_{L^1(V)} + \|Dg_i\|_{L^1(V)}
$$
$$
\le \beta [1 + \|D\varphi\|_{L^\infty(V)}] \|g\|_{L^1(\Omega)} + \beta \|Dg\|_{L^1(\Omega)} \le \kappa \|g\|_{BV(\Omega)}
$$

where \(\kappa := \beta[1+\|D\varphi\|_{L^\infty(\mathbb R^n)}]\).

**Theorem 5.8.3.** Let \(U\subset \mathbb R^n\) be an open set, and let \(\Omega\subset U\) be convex. There is a constant \(\kappa>0\) such that each \(g\in BV(\Omega)\) has an extension \(h\in BV(\mathbb R^n)\) that satisfies \(\operatorname{spt} h \subset U\) and \(\|h\|_{BV(\mathbb R^n)} \le \kappa\|g\|_{BV(\Omega)}\).

**PROOF.** Select an open set \(V\) so that \(\Omega \Subset V \Subset U\). Combining Lemmas 5.8.1 and 5.8.2, find a sequence \(\{h_k\}\) in \(Lip(\mathbb R^n)\) such that

+   (i) \(\lim \|h_k - g\|_{L^1(\Omega)}=0\) and \(\lim \|Dh_k\|(\Omega)=\|Dg\|(\Omega)\),
+   (ii) \(\operatorname{spt} h_k \subset V\) and \(\|h_k\|_{BV(\mathbb R^n)} \le \kappa \|h_k\|_{BV(\Omega)}\) for \(k=1,2,\dots\).

It follows that \(\sup \|Dh_k\|(\mathbb R^n)<\infty\). By Theorem 5.5.12, the sequence \(\{h_k\}\) has a subsequence, still denoted by \(\{h_k\}\), which converges in \(L^1(\mathbb R^n)\) to a function \(h\in BV(\mathbb R^n)\). This and (i) imply that a subsequence of \(\{h_k\}\) converges to \(h\) almost everywhere in \(\mathbb R^n\), and to \(g\) almost everywhere in \(\Omega\). By redefining \(h\) on a negligible set, we obtain \(\operatorname{spt} h \subset U\) and \(h\lfloor \Omega = g\). Moreover,

$$
\|h\|_{BV(\mathbb R^n)} = \|h\|_{L^1(\mathbb R^n)} + \|Dh\|(\mathbb R^n)
$$
$$
\le \liminf \|h_k\|_{L^1(\mathbb R^n)} + \liminf \|Dh_k\|(\mathbb R^n)
$$
$$
\le \liminf \|h_k\|_{BV(\mathbb R^n)}
$$
$$
\le \kappa \lim \|h_k\|_{BV(\Omega)} = \kappa \|g\|_{BV(\Omega)}
$$

by Proposition 5.1.7. □

**Corollary 5.8.4.** Let \(\Omega\) be bounded and convex, and let \(\{f_k\}\) be a sequence in \(BV(\Omega)\) such that \(\sup_k \|f_k\|_{BV(\Omega)}<\infty\). There is a subsequence of \(\{f_k\}\) converging in \(L^1(\Omega)\) to a function \(f\in BV(\Omega)\).

**PROOF.** Choose an open set \(U\) with \(\Omega \Subset U \subset \mathbb R^n\). Using Theorem 5.8.3, find \(h_k\in BV(\mathbb R^n)\) so that \(h_k\lfloor \Omega = f_k\), \(\operatorname{spt} h_k \subset U\), and \(\sup \|Dh_k\|(\mathbb R^n)<\infty\).

By Theorem 5.5.12, there is a subsequence \(\{h_{k_j}\}\) and \(h\in BV(\mathbb R^n)\) such that \(\lim \|h - h_{k_j}\|_{L^1(\mathbb R^n)}=0\). Now it is clear that \(\{f_{k_j}\}\) and \(f:=h\lfloor \Omega\) satisfy the corollary's assertion. □

**Corollary 5.8.5.** Let \(\Omega\) be bounded. If \(f\in BV(\Omega)\) has an extension to a \(BV\) function in \(\mathbb R^n\), then it has an extension to a \(BV\) function in \(\mathbb R^n\) with compact support.

**PROOF.** Assume \(g\in BV(\mathbb R^n)\) extends \(f\), and select \(U(0,r)\) containing \(\operatorname{cl}\Omega\).

By Theorem 5.8.3, there is \(h\in BV(\mathbb R^n)\) such that \(h\lfloor U = g\lfloor U\) and \(\operatorname{spt} h \subset U(0,r+1)\). Clearly \(h\) is the desired extension of \(f\). □