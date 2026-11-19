+   (iii) If there exists \(\tilde{x} \in \mathbb{R}^n\) such that \(f(\tilde{x}) = -\infty\) or if for every \(\ell \in \mathcal{A}\), there exists \(\tilde{x} \in \mathbb{R}^n\) such that \(\ell(\tilde{x}) > f(\tilde{x})\), then \(f^*(p) = +\infty\) for all \(p \in \mathbb{R}^n\) *and*

\(\forall x \in \mathbb{R}^n, \quad f^{**}(x) = -\infty = \overline{\text{co}} f(x).\) (9.28)

+   (iv) If \(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) is convex and lsc, then

\(\forall x \in \mathbb{R}^n, \quad f(x) = \overline{\text{co}} f(x) = \sup_{\substack{\ell \in \mathcal{A} \\ \ell \le f \text{ on } \mathbb{R}^n}} \ell(x) = f^{**}(x).\) (9.29)

# Corollary 1.

+   (i) For any function\(^{21} f : \mathbb{R}^n \to \overline{\mathbb{R}}\), we have

\(\overline{\text{co}} f = f^{**} \quad \text{and} \quad f^* = (\overline{\text{co}} f)^*.\) (9.30)

+   (ii) \(f : \mathbb{R}^n \to \overline{\mathbb{R}}\) is lsc convexifiable if and only if there exists \(\ell \in \mathcal{A}\) such that \(\ell(x) \le f(x)\) for all \(x \in \mathbb{R}^n\). In that case \(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) and

\(\overline{\text{co}} f(x) = \sup_{\substack{\ell \in \mathcal{A} \\ \ell \le f \text{ on } \mathbb{R}^n}} \ell(x) = f^{**}(x).\) (9.31)

The Fenchel-Legendre bitransform effectively constructs the lsc convexification of a function \(f\). In particular, all functions \(f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}\) that are bounded below are lsc convexifiable. However, the Fenchel-Legendre transform does not distinguish between the function \(f\) and its lsc convexification \(\overline{\text{co}} f\).

Proof of Theorem 9.5. (i) If \(f\) is identically equal to \(+\infty\), then \(f^*\) is identically equal to \(-\infty\) and \(f^{**}\) to \(+\infty\). Moreover,

\(\overline{\text{co}} f(x) = \sup_{\substack{g: \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \\ g \text{ convex and lsc on } \mathbb{R}^n \\ g \le f \text{ on } \mathbb{R}^n}} g(x) \ge \sup_{\substack{\ell \in \mathcal{A} \\ \ell \le f \text{ on } \mathbb{R}^n}} \ell(x) = f^{**}(x) = +\infty,\)

which yields the identity.

(ii) By Theorem 9.4(i). It remains to prove the identity. By definition of \(\overline{\text{co}} \overline{\text{co}} f(x)\) and from part (ii) of Theorem 9.5, we know that

\(\overline{\text{co}} f(x) = \sup_{\substack{g: \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \\ g \text{ convex and lsc on } \mathbb{R}^n \\ g \le f \text{ on } \mathbb{R}^n}} g(x) \ge \sup_{\substack{\ell \in \mathcal{A} \\ \ell \le f \text{ on } \mathbb{R}^n}} \ell(x) = f^{**}(x)\)

since \(\ell \in \mathcal{A}\) is convex lsc. Conversely, from Theorem 9.2, we know that for all convex lsc function \(g\), we have

\(\forall x \in \mathbb{R}^n, \quad g(x) = \overline{\text{co}} g(x) = \sup_{\substack{\ell \in \mathcal{A} \\ \ell \le g \text{ on } \mathbb{R}^n}} \ell(x)\) (9.32)

\(\Rightarrow \overline{\text{co}} f(x) = \sup_{\substack{g: \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \\ g \text{ convex and lsc on } \mathbb{R}^n \\ g \le f \text{ on } \mathbb{R}^n}} \sup_{\substack{\ell \in \mathcal{A} \\ \ell \le g \text{ on } \mathbb{R}^n}} \ell(x) = \sup_{\substack{\ell \in \mathcal{A} \\ \ell \le f \text{ on } \mathbb{R}^n}} \ell(x)\) (9.33)