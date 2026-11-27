Let
$$
\begin{aligned}
\mathcal{V}_1 &:= \mathcal{L}^{\oplus r+1}, \\
\mathcal{V}_2 &:= \mathcal{L}^{\oplus -k} \otimes \omega_\pi, \\
\mathcal{V} &:= \mathcal{V}_1 \oplus \mathcal{V}_2.
\end{aligned}
$$

Choose \(\pi\)-acyclic vector bundles \(\mathcal{A}_1\) and \(\mathcal{A}_2\) together with embeddings of \(\mathcal{V}_1\) and \(\mathcal{V}_2\) to obtain short exact sequences
$$
\begin{aligned}
0 \to \mathcal{V}_1 &\to \mathcal{A}_1 \to \mathcal{B}_1 \to 0 \\
0 \to \mathcal{V}_2 &\to \mathcal{A}_2 \to \mathcal{B}_2 \to 0
\end{aligned}
$$

where \(\mathcal{B}_1\) and \(\mathcal{B}_2\) are the respective cokernels. Define
$$
\begin{aligned}
A &:= A_1 \oplus A_2 := \pi_*(\mathcal{A}_1) \oplus \pi_*(\mathcal{A}_2) \\
B &:= B_1 \oplus B_2 := \pi_*(\mathcal{B}_1) \oplus \pi_*(\mathcal{B}_2).
\end{aligned}
$$

Then the two-term complex of vector bundles \(A \to B\) gives a resolution of \(\mathbb{R}\pi_* \mathcal{V}\) over \(S\).

DEFINITION 3.2. Define \(U\) to be the open substack of \(\text{tot}(A) = \text{tot}(A_1 \oplus A_2)\), where the section \(s \in \Gamma(C, \mathcal{A}_1)\) is nowhere vanishing. Let \(\tau: U \to \text{Bun}_{g,n,d}^\circ\) be the map which forgets the section of \(\mathcal{A}_1\), and define

\(
E := \tau^*(B).
\)

The map \(A \to B\) induces a section \(\beta \in \Gamma(U, E)\). We conclude that
$$
\overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)_\beta^0 = Z(\beta) \subset U
$$

as desired.

# ## 3.2. Incorporating \(w\). Recall that \(w(x_0, \dots, x_r)\) is a homogeneous polynomial of degree \(k\) defining a hypersurface \(X_w \subset \mathbb{P}^r\). Define

\(
\hat{w} = \hat{w}(x_0, \dots, x_r, y) := y \cdot w(x_0, \dots, x_r).
\)

# ### PROPOSITION 3.3. The function \(\hat{w}\) induces a morphism
$$
\tilde{\alpha}: \text{Sym}^{k+1}([A \to B]) \to \mathcal{O}_S[-1]
$$

in the derived category of \(S\).

PROOF. The morphism \(\tilde{\alpha}\) will be defined as a composition of morphisms in the derived category:

(3.3)
\(\text{Sym}^{k+1}([A \to B]) \xrightarrow{\sim} \text{Sym}^{k+1}(\mathbb{R}\pi_* \mathcal{V}) \xrightarrow{\text{nat}} \mathbb{R}\pi_*(\text{Sym}^{k+1}(\mathcal{V})) \xrightarrow{\hat{w}} \mathbb{R}\pi_*(\omega_\pi)\)
\(\downarrow\)
\(\mathbb{R}^1 \pi_*(\omega_\pi)[-1]\)
\(\downarrow\)
\(\mathbb{R}^0 \pi_*(\mathcal{O}_S)^\vee[-1]\)
\(\downarrow\)
\(\mathcal{O}_S[-1].\)
(with a dashed arrow \(\tilde{\alpha}\) from top left to bottom right)

In the above, the first vertical map is obtained by taking cohomology in degree one, the second vertical map is Serre duality, and the third is the trace map. The first