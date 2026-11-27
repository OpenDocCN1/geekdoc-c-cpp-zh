

The main goal of this article is to show how the virtual fundamental class can be constructed using these techniques.

- (5) **Mark Shoemaker. Virtual classes via matrix factorizations.**

The cosection localization technique only constructs the virtual class in the case of narrow or compact-type insertions. This article describes the construction of the virtual class by 2-periodic complexes using the example of the zero section of a vector bundle. The main goal of this article is to present the ideas of the construction of the virtual class for the case of broad insertions using an algebraic method (an analytic approach was carried out by a different group). It should be read as a preparatory article to the more advanced article by Shoemaker and his coauthors detailing the algebraic construction of the virtual class.

- (6) **Jeongseok Oh. Localized Chern characters for 2-periodic complexes and virtual cycles.**

This article reviews the construction of a virtual fundamental class via a perfect obstruction theory. It describes the virtual fundamental class via localized Chern characters and compares the classical virtual class for the quintic to the virtual class constructed this way.

- (7) **Todor Milanov. Singularity theory and mirror symmetry.**

This article gives an introduction to Frobenius manifolds and Givental's R-matrix. These topics are less directly connected to the GLSM, but are essential in mirror symmetry. It details the construction of the Frobenius manifold associated to the Fermat hypersurfaces, including the I-function, the mirror map, and analytic continuation on the Frobenius manifold.

The remaining articles are more research oriented and have a looser connection to the GLSM. They should give readers a broader perspective of the subject.

- (8) **Ursula Whitcher. Counting points with Berglund-Hübsch-Krawitz mirror symmetry.**

This article gives a different perspective to mirror symmetry, namely it considers Calabi-Yau varieties over finite fields and BHK mirror symmetry in this setting. The main result is that if two polynomials are both dual (under BHK mirror symmetry) to two polynomials with the same weights, then the zeta functions share a common factor. Furthermore, in this case, the number of points on the hypersurfaces over a finite field of order q on each variety is equivalent modulo q.

- (9) **Honglong Fan and Y.P. Lee. Variations on the theme of quantum Lefschetz.**

This paper discusses several recursions that allow one to compute Gromov-Witten invariants via twisted invariants of some master space, reframing the computations in terms of Givental's formalism in order to extend from the case of Calabi-Yau hypersurfaces to more general targets. It explores the recursions one obtains by varying the master space. Finally, it considers the case where the Gromov-Witten theory of the hypersurfaces is trivial (such as for a K3 surface), and thereby obtains interesting relations on the Gromov-Witten theory of the ambient space.

- (10) **Rongxiao Mi. Extremal transitions and quantum D-modules.**

This article presents a conjecture about the relationship between quantum D-modules for two smooth projective varieties that are related by extremal transitions. It also presents several examples of Type II extremal transitions that support the conjecture.

- (11) Chiu-Chu Melissa Liu. A Lecture on Holomorphic Anomaly Equations and Extended Holomorphic Anomaly Equations.

This article presents a review of the holomorphic anomaly equations and introduces extended holomorphic anomaly equations. It includes a discussion of Gromov-Witten invariants for closed strings and for open strings, Teichmüller space, the Hodge bundle and Gauss-Manin connection, and various other constructions. It concludes with mirror symmetry conjectures about the potential functions for Gromov-Witten invariants in various genera and for various numbers of marked points.

Yongbin Ruan Nathan Priddis

## Quasimaps and some examples of stacks for everybody

Rachel Webb

### ABSTRACT

This note introduces the theory of quasimaps to GIT quotients with intuition and concrete examples, with the goal of explaining a closed formula for the quasimap $I$-function. Along the way, it emphasizes aspects of this story that illustrate general stacky concepts.

### 1. Introduction

In modern algebraic geometry, stacks are pervasive. To name just a few appearances, they arise as quotients of varieties by group actions, as the algebraic analog of orbifold curves, and as moduli spaces of objects with nontrivial automorphism groups. Unfortunately the theory is laden with technicalities, making it difficult for newcomers. This note provides concrete examples of stacks that arise in the theory of *quasimaps to GIT quotients*. Quasimaps are themselves a topic in Gromov-Witten theory with a growing list of applications.

Primarily a friendly introduction to quasimaps, this note is also a "second course" to Fantechi's brief introduction to stacks [16], a tour of some examples of stacks "in the wild." As an introduction to quasimaps, the goal of this note is to present a closed formula for the quasimap $I$-function. Along the way, we'll highlight examples that illustrate general stacky concepts with the heading Stack Example. We will always work over $\mathbb{C}$.

### 2. Motivation for the study of quasimaps

The theory of $\epsilon$-stable quasimaps to GIT quotients, as presented in this note, was introduced by Ciocan-Fontanine, Kim, and Maulik in a series of papers: [9], [8], [7], [12], and [13]. For the sake of novel and concrete exposition, this note omits much of the historical and mathematical context of the theory, which can be found in the original papers and in the survey articles [11] and [22].

Gromov-Witten theory begins with the study of maps from a smooth genus-$g$ curve with $n$ marks to a projective target, for example to $\mathbb{P}^n$. The set of such maps having a fixed degree $d$ forms a moduli space, denoted (in this example) $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^n, d)$. Unfortunately, $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^n, d)$ is not compact; in order to define Gromov-Witten invariants of $\mathbb{P}^n$ as integrals over a moduli space of maps, we must replace $\mathcal{M}_{g,n}(\mathbb{P}^n, d)$ with a compactification. One such compactification is the moduli space of Kontsevich-stable maps $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^n, d)$. These stable map moduli spaces are the central objects of Gromov-Witten theory.

The Kontsevich moduli space compactifies $\mathcal{M}_{g,n}(\mathbb{P}^n, d)$ by allowing the source curve to be nodal, but there are other ways to compactify. One may see hints of these other ways by looking at possible limits of families of maps in $\mathcal{M}_{g,n}(\mathbb{P}^n, d)$. Let $C$ be equal to $\mathbb{P}^1$ with homogeneous coordinates $[x : y]$ and markings at $[1 : 1]$ and $[2 : 1]$. Define

(2.1) $\phi : \mathbb{C}^* \times \mathbb{P}^1 \to \mathbb{P}^2 \quad \phi_a(x, y) = [ax^2 : xy : y^2] \text{ for } a \in \mathbb{C}^*$.

This is a family in $\mathcal{M}_{0,2}(\mathbb{P}^2, 2)$ with base $\mathbb{C}^*$. To extend it over the origin to a flat family over $\mathbb{C}$, we need to define a map $\phi_0$. The natural choice seems to be

(2.2) $\phi_0(s, t) = [0 : x y : y^2]$,

but this has a basepoint (is undefined) at $y = 0$. To recover the limit in $\overline{\mathcal{M}}_{0,2}(\mathbb{P}^2, 2)$, we resolve the rational map $\phi : \mathbb{A}^1 \times \mathbb{P}^1 \dashrightarrow \mathbb{P}^2$ (given by (2.1) and (2.2)) by blowing up this basepoint, adding an extra rational curve in the fiber over 0. This produces a morphism $\tilde{\phi}$ from the blowup to $\mathbb{P}^2$, and $\tilde{\phi}_0$ has a source curve that is two copies of $\mathbb{P}^1$, glued at a node. The limiting map has degree 1 on each copy. This is depicted in Figure 1.

![](img/7f7c40051ee673381f85912431adc094_12_0.png)

FIGURE 1. The morphism $\tilde{\phi}$ maps from $\text{Bl}_{a=y=0}\mathbb{A}^1 \times \mathbb{P}^1$ on the left to $\mathbb{P}^2$ on the right, depicted here in the chart of $\mathbb{P}^2$ where the middle coordinate is nonzero. The varying shades of gray show the fibers of this family of stable maps. The fiber over $a=0$ is a map from a nodal curve.

However, what happens if we compactify $\mathcal{M}_{0,2}(\mathbb{P}^2, 2)$ by allowing basepoints? That is, what if we take $\phi_0(x, y) = [0 : x y : y^2]$ as a rational map from $\mathbb{P}^1$ to $\mathbb{P}^2$ to be the limit of (2.1)? Indeed, this rational map is a stable quasimap, depicted in Figure 2.

We will see that with the right definitions, stable quasimaps form a moduli space that is just as well-behaved as the Kontsevich moduli spaces. In fact, stability for quasimaps depends on a positive rational parameter $\epsilon$, giving us a whole collection of moduli spaces! This collection has the following advantages:

- (1) When $\epsilon > 2$, the quasimap moduli space is equal to the familiar Kontsevich moduli space, and its invariants are Gromov-Witten invariants.

- (2) When $\epsilon$ is sufficiently small, certain quasimap invariants (the genus-0 invariants) are easier to compute. A generating function for these explicit invariants is called the *quasimap I-function*.

