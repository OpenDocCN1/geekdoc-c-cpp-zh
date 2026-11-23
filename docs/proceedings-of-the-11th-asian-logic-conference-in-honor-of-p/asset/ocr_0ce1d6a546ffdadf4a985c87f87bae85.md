3.
PRA \vdash \lim_{w \to \infty} f(c, w) = 0 \to \text{Prov}_{I\Sigma_n^0}(c, [\exists z \forall y u B_c(z, u)]) \to \exists z \forall y u B_c(z, u)
Therefore
PRA \vdash \forall c [\exists y \forall u \ge w \{h(c, u) = h(c, w)\} \to \exists \ell \{ \lim_{w \to \infty} f(c, w) = \ell \}]
and
PRA \vdash \forall c \exists \ell [\lim_{w \to \infty} f(c, w) = \ell \to \text{RFN}_{I\Sigma_n^0}(I\Sigma_n^0)].

# 3. Provably $\Delta^0_2$ in EA

In this section we consider the $\Delta^0_2$-sets provably in EA.

The following Theorem 11 states that for a set is provably $\Delta^0_2$ in EA iff it is EA-provably in the class $D_n$ of a finite level in the Ershov hierarchy. The finite levels $\{D_n : n < \omega\}$ are called the difference (or Boolean) hierarchy, and by a result due to H. Putnam(Theorem 2 in [7]) we see that a set is provably $\Delta^0_2$ in EA iff it is equivalent to a Boolean combination of $\Sigma^0_1$-formulas, provably in EA. This answers to a problem of L. Beklemishev.

Theorem 11. The following are equivalent for quantifier-free A, B and a free variable c.

+   1. EA proves
+   \(\forall x \exists y A(x, y, c) \leftrightarrow \exists z \forall u B(z, u, c)\) (4)

+   2. There exists a binary elementary recursive predicate $f$, a natural number $K < \omega$ and an elementary recursive function $h : \omega \times \omega \to K$ such that

+   (a) (weakly descending)
+   EA \(\vdash K > h(c, w) \ge h(c, w + 1)\)

+   (b) (lowering)
+   EA \(\vdash f(c, w) \neq f(c, w + 1) \to h(c, w) > h(c, w + 1)\)

+   (c) (reduction)
+   EA \(\vdash \lim_{w \to \infty} f(c, w) = 0 \to \exists z \forall u B(z, u, c)\)
+   EA \(\vdash \lim_{w \to \infty} f(c, w) = 1 \to \exists z \forall y \neg A(x, y, c)\)
+   EA \(\vdash \exists z \forall u B(z, u, c) \to \forall x \exists y A(x, y, c)\)
+   for the usual ordering $<$ on $\omega$.