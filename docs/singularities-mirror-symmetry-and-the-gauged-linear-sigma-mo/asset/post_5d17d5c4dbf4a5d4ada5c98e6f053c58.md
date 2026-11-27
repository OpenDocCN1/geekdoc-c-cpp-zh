
As a quick check that this definition is reasonable, we do a dimension count. The refined Euler class \( e(E, \beta) \) lives in \( A_k(\overline{\mathfrak{M}}_{g,n}(\mathbb{P}^r, d)) \), where

\( k = \dim(\overline{\mathfrak{M}}_{g,n}(\mathbb{P}^r, d)) - \text{rank}(A) - \text{rank}(B) \)
\( = \dim(\mathfrak{Bun}_{g,n,d}) + \chi(V_s) \)
\( = 4g - 4 + n + (r+1)(1-g+d) \)
\( = (1-g)(r-3) + n + (r+1)d \)
\( =: \text{vir dim}(\overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)). \)

This is the expected dimension of \( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d) \) [14, Section 7.1.4]. More precisely, there is an open substack \( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)^\circ \) of \( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d) \) parametrizing equivalence classes of maps \( f: C \to \mathbb{P}^r \) such that \( C \) is smooth and \( H^1(C, f^*(\mathcal{O}_{\mathbb{P}^r}(1))) = 0 \). On this open locus \( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)^\circ \) is smooth, of dimension \( (1-g)(r-3) + n + (r+1)d \).

Proposition 2.14. The virtual fundamental class of Definition 2.13 agrees with the Gromov-Witten theory virtual fundamental class of \( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d) \) as defined by Behrend and Fantechi in [1, 3].

Proof. Consider the morphism

\( \phi: \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d) \to \mathfrak{M}_{g,n} \)

to the stack of pre-stable curves which forgets the map to \( \mathbb{P}^r \) (but does not stabilize the curve). Following [1, 3], the virtual fundamental class on \( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d) \) may be defined by using the relative perfect obstruction theory \( (\mathbb{R}\pi_* f^* T \mathbb{P}^r)^\vee \) (see the introduction of [1] for details).

The key to the proposition is the following fact, described in the beginning of Section 6 of [3]. Whenever one has the fiber square:

\( Z \xrightarrow{i} X \)
\( \downarrow 0 \quad \quad \downarrow s \)
\( X \xrightarrow{0} E \)

there is a perfect obstruction theory \( F^\bullet \) given by the complex

\( s|_Z(E)^\vee \to i^*\Omega_X, \)

together with the natural map to the cotangent complex \( L_Z^\bullet \) (see [3, Section 6] for details). In this special case, the virtual fundamental class \( [Z, F^\bullet] \) of Behrend-Fantechi is precisely the refined Euler class \( e(E, s) \) of Definition 1.4. More generally, consider the relative version of diagram (2.3) over a base stack \( S \). Assume that \( X \) and \( S \) are smooth Deligne-Mumford stacks. Then the complex

\( s|_Z(E)^\vee \to i^*\Omega_{X/S}, \)

defines a relative perfect obstruction theory \( F_S^\bullet \) for \( Z \) over \( X/S \). In this case, again the virtual fundamental class \( [Z, F_S^\bullet] \) is the refined Euler class \( e(E, s) \).

On the other hand, as described in Sections 2.1 and 2.2, a particular case of diagram (2.3) is given by:

\( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d) \xrightarrow{i} U \)
\( \downarrow 0 \quad \quad \downarrow \beta \)
\( U \xrightarrow{0} E. \)

Via the morphism \(\nu: U \to \mathfrak{M}_{g,n}\) which forgets the section of \(\mathcal{A}\) and the line bundle \(\mathcal{L}\), diagram (2.4) is relative to \(\mathfrak{M}_{g,n}\).

By the above discussion, the class in Definition 2.13 is equal to the class \([\overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d), F_{\mathfrak{M}_{g,n}^\bullet}]\),

for the relative perfect obstruction theory

(2.5) \(F_{\mathfrak{M}_{g,n}^\bullet} = \tau^* B^\vee \to \Omega_{U/\mathfrak{M}_{g,n}}.\)

The proposition will follow after identifying the relative perfect obstruction theory \(F_{\mathfrak{M}_{g,n}^\bullet}\) with \(([\mathbb{R}\pi_* f^* T \mathbb{P}^r])^\vee\).

Consider the following commutative diagram on the universal curve \(\mathcal{C}\) over \(\overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)\), viewed here as the vanishing locus \(Z(\beta) \subset U\):

(2.6)
\(\begin{array}{ccccc}
\mathcal{O}_\mathcal{C} & \longrightarrow & \mathcal{V} & \longrightarrow & f^*(T\mathbb{P}^{r-1}) \\
\downarrow & & \downarrow & & \downarrow \\
\mathcal{O}_\mathcal{C} & \longrightarrow & \mathcal{A} & \longrightarrow & \mathcal{A}' \\
\downarrow & & \downarrow & & \downarrow \\
0 & \longrightarrow & \mathcal{B} & \longrightarrow & \mathcal{B}.
\end{array}\)

Here \(f: \mathcal{C} \to \mathbb{P}^{r-1}\) is the universal map to \(\mathbb{P}^{r-1}\) and the top row is obtained by pulling back the Euler sequence,

\(0 \to \mathcal{O}_{\mathbb{P}^{r-1}} \to \mathcal{O}_{\mathbb{P}^{r-1}}(1)^{\oplus r} \to T \mathbb{P}^{r-1} \to 0,\)

from \(\mathbb{P}^{r-1}\). The vector bundles \(\mathcal{V}\), \(\mathcal{A}\), and \(\mathcal{B}\) are all pulled back from the corresponding vector bundles on the universal curve over \(\mathfrak{Bun}_{g,n}^{r,d}\). By abuse of notation we will denote them by the same letters. The section \(\mathcal{O}_C \to \mathcal{A}\) is defined by the tautological section and the vector bundle \(\mathcal{A}'\) is the cokernel of this map. Note that all rows and columns are short exact sequences.

For a given point \(\{C, \mathcal{L}|_C \to C, s \in \Gamma(C, \mathcal{A}|_C)\} \in U\), the relative tangent bundle \(T_\mathcal{V}\) consists of deformations of the line bundle \(\mathcal{L}|_C\), together with deformations of the section \(s \in \Gamma(C, \mathcal{A}|_C)\). The former space is given by \(R^1 \pi_*(C, \mathcal{O}_C)\) and the later is \(H^0(C, \mathcal{A}|_C)/\mathbb{C}\), where the quotient by \(\mathbb{C}\) accounts for the fact that two sections give equivalent points of \(U\) if they agree up to a scaling.

The bundle \(T_\mathcal{V}\) may be described globally by pushing forward the middle row of the above diagram:

\(\mathcal{O}_U \to \tau^* A \to \mathcal{A}' \to R^1 \pi_*(\mathcal{O}_C),\)

where \(A' := \pi_*(\mathcal{A}')\). This yields the short exact sequence

\(0 \to \text{cok}(\mathcal{O}_U \to \tau^* A) \to \mathcal{A}' \to R^1 \pi_*(\mathcal{O}_C) \to 0\)

Deformations of the section \(s\) up to scaling are described by exactly \(\text{cok}(\mathcal{O}_U \to \tau^* A)\) and we observe that \(T_s = A'\).

Returning to (2.5), \(F_{\mathfrak{M}_{g,n}^\bullet}\) may now be represented as \(B^\vee \to A'^\vee\), where the map is the dual of the pushforward of \(\mathcal{A}' \to \mathcal{B}\). Because the last column of (2.6) is exact, \(F_{\mathfrak{M}_{g,n}^\bullet}\) is equal to \(([\mathbb{R}\pi_* f^* T \mathbb{P}^r])^\vee\), and \([\overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d), F_{\mathfrak{M}_{g,n}^\bullet}]\) is therefore the virtual class of the first paragraph of the proof.

## 3. Stable maps to a hypersurface

Let \( w = w(x_0, ..., x_r) \) be a homogeneous polynomial of degree \( k \). We assume that \( w \) defines an isolated singularity at the origin in \( \mathbb{C}^{r+1} \), or equivalently, that the hypersurface \( X_w = Z(w) \subset \mathbb{P}^r \) is smooth. In this section we expand the ideas of the previous section to construct a virtual class on \( \overline{\mathcal{M}}_{g,n}(X_w, d) \).

Related to the moduli space of stable maps to \( \overline{X}_w \) is the space of maps to \( \mathbb{P}^r \) with \( p \)-fields, which has the advantage of being a space of sections of a vector bundle as in Section 2.1. This moduli space and various generalizations have appeared in [5, 13, 16].

Definition 3.1. [5] Given \( k \in \mathbb{Z}_{>0} \), define the space of stable maps to \( \mathbb{P}^r \) with a \( p \)-field of degree \( k \) to be the moduli space lying over \( \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d) \) parametrizing families of stable maps \( f: C \to \mathbb{P}^r \) of degree \( d \) from genus \( g \) curves \( C \), together with a section

(3.1)
\[
p \in \Gamma(C, f^*(\mathcal{O}_{\mathbb{P}^r}(-k) \otimes \omega_C)).
\]

This moduli stack is denoted by \( \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)^p \).

The stack \( \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)^p \) is easily seen to be a Deligne-Mumford stack because \( \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d) \) is. We can also view the stack as representing families

\[
(\pi: C \to S, \mathcal{L} \to C, (s, p) \in \Gamma(C, \mathcal{L}^{br+1} \oplus \mathcal{L}^{\otimes -k} \otimes \omega_\pi))
\]

where:

- (1) \(\pi\) is a flat family of prestable curves of genus \( g \);
- (2) \(\mathcal{L}\) is a line bundle on \( C \), of degree \( d \) on each fiber \( C_s \);
- (3) The section \( s \in \Gamma(C, \mathcal{L}^{br+1}) \) is nowhere vanishing;
- (4) The line bundle \( \omega_{\pi/\log} \otimes \mathcal{L}^{\otimes 3} \) is ample.

By the same reasoning as Proposition 2.12, we see that \( \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)^p \) is (an open subset of) a space of sections over \( \mathfrak{Bun}^0_{g,n,d} \).

### 3.1. Smooth embedding via resolutions.

We can repeat the argument of the previous section to realize \( \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)^p \) as the zero locus of a section of a vector bundle defined over a smooth Deligne-Mumford stack. Let

\[
\begin{array}{c}
\mathcal{L} \\
\downarrow \\
\mathcal{C} \\
\downarrow \\
\pi \\
\downarrow \\
S
\end{array}
\]

be a family of prestable curves together with a degree \( d \) line bundle over \( \mathcal{C} \), pulled back from \( \mathfrak{Bun}^0_{g,n,d} \) via a map \( S \to \mathfrak{Bun}^0_{g,n,d} \). Define the fiber products

(3.2)
\[
\begin{aligned}
\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)_S &:= S \times_{\mathfrak{Bun}^0_{g,n,d}} \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d) \\
\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)_S^p &:= S \times_{\mathfrak{Bun}^0_{g,n,d}} \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)^p \\
\overline{\mathcal{M}}_{g,n}(X_w, d)_S &:= S \times_{\mathfrak{Bun}^0_{g,n,d}} \overline{\mathcal{M}}_{g,n}(X_w, d).
\end{aligned}
\]
