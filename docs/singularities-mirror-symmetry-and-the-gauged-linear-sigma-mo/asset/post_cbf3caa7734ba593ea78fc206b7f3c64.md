
EXAMPLE 2.1. Let \( E \) be a vector bundle on a finite type DM stack \( Y \). Let \( \alpha : E \to O_Y \) and \( \beta : O_Y \to E \) be a cosection and a section, respectively, of \( E \) such that \( \alpha \circ \beta = 0 \). The complex
\[
\cdots \to \oplus_k \wedge^{2k} E^\vee \xrightarrow{\alpha^\vee + \iota_\beta} \oplus_k \wedge^{2k-1} E^\vee \xrightarrow{\alpha^\vee + \iota_\beta} \oplus_k \wedge^{2k} E^\vee \to \cdots
\]
is strictly exact off \( Z(\alpha, \beta) := Z(\alpha) \cap Z(\beta) \), where \( Z(\alpha) \) is a closed substack of \( Y \) defined by an ideal sheaf \(\operatorname{im} \alpha \subset O_Y \), and \( Z(\beta) \subset Y \) is a zero locus of the section \( \beta \). Here, \(\wedge \cdot\) and \( i \) stand for the wedge and interior product, respectively. We will denote this 2-periodic complex by \(\{\alpha, \beta\}\). This is called the _Koszul 2-periodic complex associated to_ \( \alpha \) and \( \beta \). To write virtual classes in terms of localized Chern characters, we will use Koszul 2-periodic complexes (see Theorem 3.6).

By generalizing the idea of Baum, Fulton and MacPherson in [1], Polishchuk and Vaintrob define an additive (but not homogeneous) homomorphism
\[
\text{ch}_Y^Y(E_\bullet) : A_*(Y) \to A_*(X_Q)
\]
for a 2-periodic complex \( E_\bullet \) strictly exact off \( X \) (see [13]).

Here is the brief explanation of the construction of \(\text{ch}_Y^Y(E_\bullet)\). Let \( r_\pm \) be \(\text{rank}E_\pm \). Let \( G := Gr(E_+ \oplus E_-, r_+) \times_Y Gr(E_+ \oplus E_-, r_-) \). Here, \( Gr(E_+ \oplus E_-, r) \) is the Grassmannian stack parametrizing rank \( r \) sub-bundles in \( E_+ \oplus E_- \). On a Grassmann space \( Gr(E_+ \oplus E_-, r) \), there is a rank \( r \) tautological bundle. Since \( G \) is the fiber product of \( Gr(E_+ \oplus E_-, r_+) \) and \( Gr(E_+ \oplus E_-, r_-) \), there are two tautological bundles \( \xi_+ \) and \( \xi_- \). Let \( \xi \) be \( \xi_+ - \xi_- \), an element in a \( K \)-group of vector bundles. Consider the locally closed embeddings (we consider the second one only when \( Y \neq X \), which implies \( r_+ = r_- \))
\[
\phi : Y \times \mathbb{A}^1 \to G \times \mathbb{P}^1, (y, t) \mapsto (\Gamma(d_+(y)), \Gamma(d_-(y)), t),
\]
\[
\psi : Y - X := U \to G|_U, y \mapsto ((\text{ker } d_+(y), \text{ker } d_-(y)), (\text{ker } d_+(y), \text{ker } d_-(y))),
\]
where \( \Gamma(f) \subset A \oplus B \) for a homomorphism \( f : A \to B \) is a graph space, an image of \((id, f) : A \to A \oplus B \). Let \( [Y_1] \) be the class in \( Z_{\text{dim}Y}(G) \) defined to be \(\varpi^i[\varpi(\overline{Y \times \mathbb{A}^1})] \), where
\[
\varpi^i : Z_{\text{dim}Y+1}(G \times \mathbb{P}^1) \to Z_{\text{dim}Y}(G), [W] \mapsto (G \times \{\infty\}) \cap [W]
\]
is a specialization morphism. The overline here means taking a closure. We then have \(\varpi_U^i[\varpi(\overline{Y \times \mathbb{A}^1})|_{G \times \mathbb{P}^1}] = [\psi(U)] \) if \( U \) is non-empty, where
\[
\varpi^i|_U : Z_{\text{dim}Y+1}(G|_U \times \mathbb{P}^1) \to Z_{\text{dim}Y}(G|_U), [W] \mapsto (G|_U \times \{\infty\}) \cap [W]
\]
is also a specialization morphism. Let \( [Y_2] := [\varpi(\overline{U})] \in Z_{\text{dim}Y}(G) \). By construction, \( [Y_1] - [Y_2] \) can be considered as an element in \( Z_{\text{dim}Y}(G|_X) \). Let
\[
\text{ch}_Y^Y(E_\bullet)([Y]) := p_*(\text{ch}([\xi_{|G|_X}]) \cap ([Y_1] - [Y_2])),
\]
where \( p : G|_X \to Y \) is the projection. For any class \( [W] \) in \( Z_*(Y) \), we can define \(\text{ch}_Y^Y(E_\bullet)([W]) \) using the same idea, i.e. embedding of \( W \times \mathbb{A}^1 \) into \( G \times \mathbb{P}^1 \). Note that \(\text{ch}_Y^Y(E_\bullet) \) is well-defined on \( A_*(Y) \) because \( [Y_2] \in Z_{\text{dim}Y}(\Delta) \) (if it exists) where \( \Delta \) is a diagonal substack of \( G \). On \( \Delta \), we see that \( \xi = 0 \). The homomorphism \(\text{ch}_Y^Y(E_\bullet) \) is called the _localized Chern character for a 2-periodic complex_ \( E_\bullet \).

A localized Chern character for a 2-periodic complex \( E_\bullet \) is related to a usual Chern character by the following identity: for \( [W] \in A_*(Y) \), we have
\[
i_*(\text{ch}_Y^Y(E_\bullet)([W])) = (\text{ch}(E_+) - \text{ch}(E_-)) \cap [W].
\]
where \( i : X \to Y \) is an embedding.

Example 2.2. Let \( Y := \mathbb{A}^1_k \) and \( E_+ \) be trivial bundles \( \mathbb{A}^1_k \times \mathbb{A}^1_k \) of rank one. Let \( d_+ : E_+ \to E_- \) be a morphism defined by \( (a, s) \mapsto (a, as) \) and let \( d_- := 0 \). The 2-periodic complex \( E_\bullet \) is strictly exact off \( X := \{0\} \subset Y \). Note that \( E_+ \) is a Koszul complex \( \langle d_+, 0 \rangle \) by regarding \( d_+ \) as a section of a trivial bundle. In this case, we have \( G \cong Y \times \mathbb{P}^1 \times \mathbb{P}^1 \). The morphism \( \phi : Y \times \mathbb{A}^1 \to G \times \mathbb{P}^1 \cong Y \times \mathbb{P}^1 \times \mathbb{P}^1 \times \mathbb{P}^1 \) is

\((a, t) \mapsto (a, [1 : at], [0 : 1], t).\)

The restriction to \( t = \infty \) of the closure of an image of \( \phi \) is

(2.1) \(\quad (Y \times \{[0 : 1]\} \times \{[0 : 1]\}) \cup (\{0\} \times \mathbb{P}^1 \times \{[0 : 1]\}) \subset G \cong Y \times \mathbb{P}^1 \times \mathbb{P}^1\)

and it is \( Y_1 \). The first part of the decomposition (2.1) \( (Y \times \{[0 : 1]\} \times \{[0 : 1]\}) \) is \( Y_2 \). Hence, \( Y_1 - Y_2 \) is \( \{0\} \times \mathbb{P}^1 \times \{[0 : 1]\} \cong \mathbb{P}^1 \). Thus, a localized Chern character

\(\text{ch}_Y^\bullet(E_\bullet) : A_*(Y) = A_1(Y) \cong \mathbb{Z} \to A_*(X)_{(Q)} = A_0(X)_Q \cong \mathbb{Q}\)

sends a generator \([Y]\) to \(\int_{\mathbb{P}^1} \text{ch}(\mathcal{O}_{\mathbb{P}^1}(-1)) - \text{ch}(\mathcal{O}_{\mathbb{P}^1}) = \int_{\mathbb{P}^1} c_1(\mathcal{O}_{\mathbb{P}^1}(-1)) = -1 \in \mathbb{Q}\). This example shows that even if \(\text{ch}(E_+) - \text{ch}(E_-)\) is trivial, \(\text{ch}_Y^\bullet(E_\bullet)\) can be non-trivial.

### 2.2. Properties of localized Chern characters.

It is known that the usual Chern characters of vector bundles are bivariant classes: see [8, Section 17]. Also, they define a ring homomorphism from a \( K \)-group of vector bundles (with a tensor product) to a bivariant Chow ring (of an identity morphism). Localized Chern characters for 2-periodic complexes also have similar properties: see bivariant property, additive and weak multiplicative properties below. These properties have not only theoretical importance but also usefulness for the proofs of Theorem 3.6 and Theorem 4.1. For instance, the last property, called \(\mathbb{A}^1\)-homotopy below, is a very useful tool for the comparison of localized Chern characters. They are listed in [13, chapter 2].

Bivariant property. Consider the fiber product diagram of stacks:

```
X' \longrightarrow Y' \longrightarrow Z'
\big\downarrow p' \quad \big\downarrow p \quad \big\downarrow q
X \longrightarrow Y \longrightarrow Z
```

Let \( E_\bullet \) be a 2-periodic complex of vector bundles on \( Y \) strictly exact off \( X \). Let \( W \) and \( W' \) be closed subsets of \( Y \) and \( Y' \), respectively.

- (1) Suppose that \( p \) is proper. Then we have
  \[
  p'_*(\text{ch}_{Y'}^\bullet(p^*E_\bullet)([W'])) = \text{ch}_Y^\bullet(E_\bullet)(p_*[W']).
  \]

- (2) Suppose that \( p \) is flat. Then we have
  \[
  p^*(\text{ch}_Y^\bullet(E_\bullet)([W])) = \text{ch}_{Y'}^\bullet(p^*E_\bullet)(p^*[W]).
  \]

- (3) Suppose that \( q \) is a locally complete intersection morphism. Then we have
  \[
  q^!(\text{ch}_Y^\bullet(E_\bullet)([W])) = \text{ch}_{Y'}^\bullet(p^*E_\bullet)(q^![W]).
  \]

Additive property. For a short exact sequence of 2-periodic complexes of vector bundles on \( Y \) strictly exact off \( X \)

\[
0 \to E_1^\bullet \to E_2^\bullet \to E_3^\bullet \to 0,
\]

we have \(\text{ch}_Y^X(E_2^\bullet) = \text{ch}_Y^X(E_1^\bullet) + \text{ch}_Y^X(E_3^\bullet)\).

Weak multiplicative property. Let \( X \subset Y \), \( E_\bullet \) be as above. Let \( p: F \to Y \) be a vector bundle. On the total space \( F \), the diagonal morphism \( F \to F \times_Y F \) gives a tautological section \( t_F: \mathcal{O}_F \to p^*F \). With the zero cosection \( 0: p^*F \to \mathcal{O}_F \), it defines a Koszul 2-periodic complex \( \{0, t_F\} \) on \( F \) strictly exact off \( Y \). Then, we have

\[
\text{ch}_F^Y(p^*E_\bullet \otimes^L (0, t_F)) = \text{ch}_Y^X(E_\bullet) \circ \text{ch}_F^Y(0, t_F).
\]

### REMARK 2.3.

For 2-periodic complexes of vector bundles on \( Y \), namely \( E_1^\bullet \) and \( E_2^\bullet \), strictly exact off \( X_1 \subset Y \) and \( X_2 \subset Y \), respectively, its tensor product

\[
E_1^\bullet \otimes^2 E_2^\bullet
\]

is well-defined and a 2-periodic complex of vector bundles on \( Y \) strictly exact off \( X_1 \cap X_2 \). See [14] for the definition.

\(\mathbb{A}^1\)-homotopy property. Let \( \tilde{Y} \to \mathbb{A}^1 \) be a stack over \( \mathbb{A}^1 \) and let \( \mathcal{E}_\bullet \) be a 2-periodic complex of vector bundles on \( Y \). Suppose that there exists a stack \( X \) such that \( X \times \mathbb{A}^1 \) is embedded into \( \tilde{Y} \), whose composition with \( \tilde{Y} \to \mathbb{A}^1 \) is a projection to \( \mathbb{A}^1 \), and \( \mathcal{E}_\bullet \) is strictly exact off \( X \times \mathbb{A}^1 \). Let \( [W] \in A_*(\tilde{Y}) \). Suppose

\[
\lambda'(\text{ch}_{X \times \mathbb{A}^1}^{\tilde{Y}}(\mathcal{E}_\bullet)([\tilde{W}])) = \text{ch}_X^Y(\mathcal{E}_\bullet|_X)(\lambda'([\tilde{W}])) = 0
\]

for \( \lambda \in \mathbb{A}^1 - \{0\} \), where \( \lambda: \mathbb{A}^1 \to \mathbb{A}^1 \) is a regular embedding. Then we have

\[
0^!(\text{ch}_{X \times \mathbb{A}^1}^{\tilde{Y}}(\mathcal{E}_\bullet)([\tilde{W}])) = \text{ch}_X^{\tilde{Y}|_0}(\mathcal{E}_\bullet|_0)(0^!([\tilde{W}])) = 0.
\]

## 3. Virtual fundamental classes

### 3.1. Review of virtual fundamental classes.

Let \( M \) be a finite type DM stack over \( \mathbf{k} \). Let \( [A \to F] \) be a 2-term complex of vector bundles. Its dual \( [F^\vee \to A^\vee] \) is called a perfect obstruction theory if there is a finite cover \( M = \cup_\alpha M_\alpha \) of \( M \) and if for each \( \alpha \), there is a data \( (Y_\alpha, E_\alpha, s_\alpha) \) where \( Y_\alpha \) is a smooth stack, \( E_\alpha \to Y_\alpha \) is a vector bundle, and \( s_\alpha: \mathcal{O}_{Y_\alpha} \to E_\alpha \) is a section such that

- (1) \( s_\alpha^{-1}(0) \cong M_\alpha \),

- (2) \( [A \to F]|_{M_\alpha} \sim_{qis} [T_{Y_\alpha}|_{M_\alpha} \xrightarrow{ds_\alpha|_{E_\alpha|_{M_\alpha}}} E_\alpha|_{M_\alpha}] \), where \( \sim_{qis} \) denotes a quasi-isomorphism in \( D^b(M_\alpha) \), a derived category of bounded complexes of coherent sheaves on \( M_\alpha \).

Suppose that \( [A \to F] \) is a dual of a perfect obstruction theory on \( M \). A class \( [C_M] \in A_{\text{rank}(F)}(Q) \) is constructed in [2].

### REMARK 3.1.

Behrend and Fantechi constructed an Artin stack \( \mathfrak{C}_M \) of pure dimension 0 called the intrinsic normal cone of \( M \), which does not depend on perfect obstruction theories for a finite type DM stack \( M \), and then they showed
