Now we can see that if we have a cosection \(\sigma\) of the obstruction sheaf \(\mathcal{O}b_X\), the normal cone \(C_{X \subset W} \subset E|_X\) is in fact contained in a smaller set \(\text{Ker}(\bar{\sigma})\) by Lemma 4.2. We also have an exact sequence

\(0 \to \text{Ker}(\bar{\sigma}) \to E|_X \xrightarrow{\bar{\sigma}} \mathcal{O}_X \to 0.\)

Applying Lemma 4.3, we obtain that the virtual cycle \([X]^{\text{vir}}\) of \(X\), defined as \(s^!_E C_{X \subset W} \in A_*X\), is in fact equal to zero.

# 4.2. Localized gysin map.

Now we consider the general situation where the morphism from the obstruction to \(\mathcal{O}_X\) is not surjective. In fact, we study an even more general case where the obstruction sheaf has a meromorphic cosection. We explain that we can construct a localized virtual cycle contained in the degenerate locus of the cosection, where the cosection is undefined or not surjective and where its image in \(A_*X\) is the virtual cycle of \(X\).

Let \(V \to X\) be a vector bundle. Consider the meromorphic cosection

\(\sigma: V|_U \to \mathcal{O}_X|_U,\)

for an open subset \(U \subset X\) over which \(\sigma\) is well-defined and surjective, i.e., for a point \(p \notin U\), the map \(\sigma|_p\) is either undefined or not surjective. Let

\(\begin{aligned} X(\sigma) &:= X - U, \\ G &:= \text{Ker}\{\sigma|_U: V|_U \to \mathcal{O}_U\} \subset V|_U, \\ V(\sigma) &:= V|_{X(\sigma)} \cup G. \end{aligned}\)

Back to our basic example. We have a rank-\(r\) vector bundle \(E\) over a smooth manifold \(W\) with a section \(s\). Let \(X = s^{-1}(0)\) be the zero locus of \(s\), and \(V = E|_X\). We know that the normal cone \(C_{X \subset W}\) is contained in \(V\). When the obstruction sheaf \(\mathcal{O}b_X\) has a meromorphic cosection \(\sigma\), by the previous subsection, \(C_{X \subset W}\) is contained in \(V(\sigma)\). We define a localized Gysin map

\(s^!_{E, \sigma}: A_*V(\sigma) \to A_*X(\sigma)\)

as follows.

For a class \(B \in Z_d(V(\sigma))\), if \(B \subset V|_{X(\sigma)}\), we define

\(s^!_{E, \sigma} := s^!_{V|_{X(\sigma)}}(B);\)

if \(B \cap U \neq \emptyset\), take a proper morphism \(\rho\) from a variety \(M\) to \(X\) such that \(\rho^*\sigma\) extends to a surjective map

\(\bar{\sigma}: \bar{V}: = \rho^*V \to \mathcal{O}_M(D),\)

where \(D\) is a Cartier divisor on \(M\). Let

\(\begin{aligned} \rho(\sigma): = \rho|_{\text{Supp}D}: \text{Supp}D & \to X(\sigma), \\ \bar{G}: = \text{Ker}\bar{\sigma} \subset \bar{V}. \end{aligned}\)

Let \(\bar{\rho}: \bar{V} \to V\) be the natural map. There exists \(\bar{B} \subset \bar{G}\) such that

\(\bar{\rho}_*([\bar{B}]) = k[B]\)

for some integer \(k\). Motivated by Lemma 4.3, we define

\(s^!_{E, \sigma}([B]) = k^{-1}\rho(\sigma)_*([D] \cdot s^!_{\bar{G}}[\bar{B}]) \in A_{d-4}X(\sigma).\)