
should be compatible with the following natural maps between the moduli spaces of curves

(0.1):
\(\overline{\mathcal{M}}_{g,n+1} \to \overline{\mathcal{M}}_{g,n}\),
\(gl_1: \overline{\mathcal{M}}_{g,n+2} \to \overline{\mathcal{M}}_{g+1,n}\),
\(gl_2: \overline{\mathcal{M}}_{g_1,n_1+1} \times \overline{\mathcal{M}}_{g_2,n_2+1} \to \overline{\mathcal{M}}_{g_1+g_2,n_1+n_2}\).

in a precise sense.

In attempting to rigorously define Gromov-Witten invariants, a serious technical challenge arises. In contrast to \(\overline{\mathcal{M}}_{g,n}\), the moduli space of stable maps \(\overline{\mathcal{M}}_{g,n}(X,d)\) is generally not smooth and often contains many irreducible components of different dimension. The fundamental class of \(\overline{\mathcal{M}}_{g,n}(X,d)\) is not well-defined; it is therefore unclear how one should "integrate" over \(\overline{\mathcal{M}}_{g,n}(X,d)\).

### 0.2. The virtual fundamental class.

The solution is the notion of a *virtual fundamental class*, a choice of element in the Chow group of \(\overline{\mathcal{M}}_{g,n}(X,d)\) which behaves in many ways like a fundamental class. To be more precise, one hopes to construct an element of \(A_*(\overline{\mathcal{M}}_{g,n}(X,d))\) which satisfies a number of properties analogous to those of a fundamental class, together with additional properties reflecting the goals of the previous section. In particular one requires:

- (1) the virtual fundamental class is supported entirely in a single degree of \(A_*(\overline{\mathcal{M}}_{g,n}(X,d))\), the so-called *expected dimension* (see Section 2.3);
- (2) the virtual fundamental class is compatible with the various gluing and forgetful maps of (0.1) (see [2, Section 2] for precise statements);
- (3) Gromov-Witten invariants of X, defined by integrating certain classes against the virtual fundamental class, are invariant under deformations of X.

It is not clear a-priori that such a class should exist, and in general there is no guarantee that a choice of such a class is unique. The construction of the virtual fundamental class has been a fundamental challenge in Gromov-Witten theory (as well as other curve counting theories). Unfortunately any construction of the virtual fundamental class is necessarily technical, especially in its full generality. As such, the virtual fundamental class is one of the more formidable hurdles for graduate students learning the theory.

Constructing the virtual fundamental class has now been successfully carried out in a number of different ways. In Gromov-Witten theory this has been done by Behrend-Fantechi in [3], Fukaya-Ono in [17], Li-Tian in [25], Ruan in [31], and others.

### 0.3. Summary.

These expository notes have two complementary goals. The first is to give an introduction to the concept of a virtual fundamental class. This is done in Section 1, where we explain the connection to more classical intersection theory. In Section 2 we detail the case of \(\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r,d)\) where the construction can be simplified.

The second goal of these notes is to present a new method, developed by Ciocan-Fontanine, Favero, Guéré, Kim, and the author in [11], of constructing a virtual class for the Gromov-Witten theory of a hypersurface using two-periodic complexes of vector bundles. This is done in Sections 3 and 4.

### 0.4. Audience.

These notes are intended for an audience who has some familiarity with Gromov-Witten theory, but has perhaps not yet learned the technical details of the virtual fundamental class. While this may seem to be a rather specific collection of readers, in our experience it includes a large proportion of graduate students learning Gromov-Witten theory. We assume readers have a familiarity with algebraic geometry at the level of at least the first three chapters of Hartshorne [21]. A sufficient pre-requisite for the Gromov-Witten theory material is, e.g., the excellent introductory text by Kock and Vainsencher [23]. On the other hand, while Sections 1 and 2 are certainly well-known to many, we hope that the later sections will be of interest to experts in the field, as they provide a new construction of the virtual fundamental class on the space of maps to a hypersurface.

### 0.5. A note on generality.

The method described in these notes is a particular case of a more general construction developed in [11]. The setting in which these techniques apply is that of a gauged linear sigma model (GLSM), which simultaneously generalizes Gromov-Witten theory of complete intersections as well as FJRW theory [15, 30] of homogeneous singularities. GLSMs were first described in physics by Witten in [32], while the first mathematical definition was given by Fan-Jarvis-Ruan in [16]. In the particular case of FJRW theory, Polishchuk-Vaintrob used two-periodic complexes (and more generally the derived category of factorizations) to give an algebraic construction of a virtual class in [29, 30]. The paper [11] was inspired by the work in [16] and [30]. In these notes we use two-periodic complexes in a manner analogous to that of [29] to define Gromov-Witten-like invariants for hypersurfaces. For a more detailed discussion of connections to other results, see Section 5. Although we do not make further mention of the GLSM, it is in the background of everything that follows. We hope that by focusing on a special case, these notes will provide a simplified roadmap for readers interested in [11].

## 1. The zero locus of a section

In this section we describe a relatively simple setting in which a virtual fundamental class arises, the zero locus of a section of a vector bundle. This is referred to as the *basic model* in [28, Appendix B]. In this setting, a virtual fundamental class can be defined using the techniques of intersection theory and is given by a more familiar object, the refined Euler class. We will see in the next section that the virtual class for \(\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)\) is in fact a particular case of this example. The material of this section is described in detail in [18, Chapter 6]. Let \(X\) be a smooth variety of dimension \(n\) and let \(E \to X\) be a vector bundle of rank \(r\). Let \(s \in \Gamma(X, E)\) be a section, and define \(Z := Z(s)\) to be the scheme-theoretic zero locus of the section \(s\). In this setting, \(Z\) has an *expected dimension*, given by \(n - r\). If \(s\) is a regular section of \(E\), then this is the dimension of \(Z\). We hope to construct a class \([Z]^{vir}\) in \(A_*(Z)\), called the virtual fundamental class, satisfying the following properties:

- (1) the class \([Z]^{vir}\) is supported in the expected dimension: \([Z]^{vir} \in A_{n-r}(Z)\);
- (2) the class \([Z]^{\text{vir}}\) is invariant under deformations in the following sense: if \(s'\) is another section of \(E\) such that \(Z' = Z(s') \subset Z\), then \([Z']^{\text{vir}}\) and \([Z]^{\text{vir}}\) are equal in \(A_*(Z)\);
- (3) if \(s(X)\) intersects the zero section of \(E\) transversally, then \([Z]^{\text{vir}} = [Z]\).

Such a class gives an invariant of \(Z\) which remembers the fact that \(Z\) arose from a section of \(E\). If \(s\) is not transverse to the zero section, one may attempt to construct such a class by deforming \(s\) to some \(s'\) which is transverse, and such that \(Z' = Z(s') \subset Z\). If such a deformation is possible, one could define the virtual fundamental class of \(Z\) to be \([Z'] \in A_*(Z)\). In many settings, however, such a section does not exist. One motivation for the deformation property (2) above is computation. Sometimes one can deform the section \(s\) to a section \(s'\) for which the virtual class is easier to compute.

If \(s \in \Gamma(X, E)\) is not a regular section, then \(\dim(Z)\) will be strictly greater than the expected dimension \(n - r\). We explain below how to construct a class in the Chow group of \(Z\) which satisfies the properties given above.

### Example 1.1.

Let us consider what is in some sense the worst possible case, that is, \(s \in \Gamma(X, E)\) is the zero section \(0 \in \Gamma(X, E)\). In this case we define

\([Z]^{\text{vir}} = e(E) \in A_{n-r}(X),\)

where \(e(E)\) denotes the Euler class (the top Chern class) of \(E\) [18, Chapter 3]. If \(X\) is compact, then under the cycle map \(A_*(X) \to H_*(X) \cong H^*(X)\), \(e(E)\) maps to the topological Euler class of, e.g., [4].

If there exists a section \(s' \in \Gamma(X, E)\) transverse to the zero section, and \(Z' = Z(s')\) is the zero locus, then the class \([Z'] \in A_{n-r}(X)\) is equal to \(e(E)\). In this sense \(e(E)\) is the correct replacement for \([X]\), as it coincides with the class obtained by deforming \(s\) into \(s'\) and taking the fundamental class of the deformed zero locus.

For a more general section \(s \in \Gamma(X, E)\), not necessarily regular or zero, there is a notion of a refined Euler class \(e(E, s)\) in \(A_{n-r}(Z)\). It agrees with the usual Euler class in the sense that under the pushforward map

\(i_* : A_*(Z) \to A_*(X),\)

\(e(E, s)\) maps to \(e(E)\).

### DEFINITION 1.2.

Given \(Z = Z(s)\) as above, the normal cone \(C_Z X\) is defined to be the limit of the graph of the section \(\lambda \cdot s\) as \(\lambda \to \infty\). More precisely, consider the map

\(X \times \mathbb{C} \to E \times \mathbb{C}^*\)
\((x, \lambda) \mapsto \lambda s(x).\)

Let \(\Gamma\) denote the image of this map and let \(\overline{\Gamma}\) denote its closure in \(E \times \mathbb{P}^1\). Define \(C_Z X\) to be the intersection tot\((E) \times \{\infty\}\) with \(\overline{\Gamma}\).

The scheme \(\overline{\Gamma} \to \mathbb{C}\) deforms the subvariety \(s(X) \subset E\) to \(C_Z X\). If \(s(x) \neq 0\) for a given point \(x\), \(\lambda s(x)\) will go to infinity as \(\lambda\) goes to \(\infty\). As a consequence, \(C_Z X\) is contained entirely in \(E|_Z\). In [18, Appendix B.6.6] it is shown that \(C_Z X\) is of pure dimension \(n\).
