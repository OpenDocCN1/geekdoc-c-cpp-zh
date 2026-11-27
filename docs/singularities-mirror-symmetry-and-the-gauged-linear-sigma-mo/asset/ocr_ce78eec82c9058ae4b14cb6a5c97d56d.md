Commutativity of the lower triangle is a result of (3.12). Commutativity of the upper trapezoid follows from the commutativity of the diagram below together with adjunction and the projection formula.

![](bbox=[0.14, 0.16, 0.89, 0.36])

**DEFINITION 3.8.** [5, Definition 3.3] Let $\mathcal{F}$ be a coherent sheaf on a stack $S$. A *cosetion* of $\mathcal{F}$ is a homomorphism of $\mathcal{O}_S$-modules

\(\sigma: \mathcal{F} \to \mathcal{O}_S.\)

Given a cosetion \(\sigma: \mathcal{F} \to \mathcal{O}_S\), we denote by \(\{\sigma \equiv 0\}\) the locus

\(\{\sigma \equiv 0\} = \{ s \in S \mid \sigma|_s : \mathcal{F} \otimes_{\mathcal{O}_S} k(s) \to k(s) \text{ vanishes} \}.\)

The map of vector bundles \(\bar{\alpha}: \text{Sym}^k(A) \otimes B \to \mathcal{O}_S\) defines a cosetion

\(\alpha: E = \tau^*(B) \to \mathcal{O}_{\text{tot}(A)}\)

as follows. Given a local section $b$ of $E$, define

\(\alpha(b) := \tau^*(a) \left( \frac{a^k}{k!} \otimes b \right) \in \mathcal{O}_{\text{tot}(A)},\)

where \(a \in \Gamma(\text{tot}(A), \tau^*(A))\) is the tautological section. Here we view \(\frac{a^k}{k!}\) as the tautological section of \(\text{Sym}^k \tau^*(A)\). Over $U$ we now have the following maps of $\mathcal{O}_U$-modules,

![](bbox=[0.38, 0.68, 0.62, 0.75])

The map \(\widetilde{dw}\) defines a cosetion of \(\tau^*(\mathbb{R}^1\pi_*\mathcal{V})\) over \(\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)_S^p\) which, by abuse of notation, we also denote by $dw$:

(3.15) \(dw: \tau^*(\mathbb{R}^1\pi_*\mathcal{V}) \to \mathcal{O}_{\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)_S^p}\)

The cosetion $dw$ can be written in coordinates as:

\((s, p) \mapsto \frac{1}{k+1} \left( \frac{1}{k!} \sum_{l=0}^r \frac{\partial \hat{w}}{\partial x_l}(s_0, \dots, s_r, p)\hat{s}_l + \frac{1}{k!} w(s_0, \dots, s_r)p \right).\)