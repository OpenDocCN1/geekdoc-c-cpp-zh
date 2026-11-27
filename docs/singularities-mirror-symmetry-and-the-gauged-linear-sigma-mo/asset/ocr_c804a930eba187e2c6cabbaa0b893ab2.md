# Introduction to the gauged linear sigma model

Emily Clader

ABSTRACT. We describe the definition of the gauged linear sigma model (GLSM), focusing specifically on Fan–Jarvis–Ruan–Witten theory and its generalization, the hybrid model. These theories are related, via the celebrated Landau–Ginzburg/Calabi–Yau (LG/CY) correspondence, to the Gromov–Witten theory of complete intersections in weighted projective space. We discuss how the LG/CY correspondence motivates the meaning of the GLSM, and conversely, how a GLSM perspective can be used to prove the correspondence in many cases.

The goal of these lectures is to motivate the definition of the gauged linear sigma model, or GLSM, a generalization of Gromov–Witten theory as well as other (perhaps less familiar) objects such as Fan–Jarvis–Ruan–Witten (FJRW) theory. In particular, we show that, from a GLSM viewpoint, the definition of FJRW theory is an entirely natural analogue of the definition of Gromov–Witten theory. The celebrated Landau–Ginzburg/Calabi–Yau correspondence relates these two theories to one another, and placing both in the more general context of the GLSM hints at a method by which this correspondence could be proven. In the last lecture, we discuss the proof of the Landau–Ginzburg/Calabi–Yau correspondence in genus zero, and we mention ongoing work that points toward a proof in higher genus.

# 1. Preliminaries on orbifolds and Gromov–Witten theory

Before beginning our discussion of the GLSM, we must recall some basics about orbifolds and their cohomology, as well as the definition of Gromov–Witten theory and quantum cohomology.

# 1.1. What is an orbifold?

Roughly speaking, an orbifold is a space locally homeomorphic to the quotient of an open subset of Euclidean space by the action of a finite group. More precisely, paralleling the definition of a manifold, the definition of an orbifold uses the language of an atlas of compatible orbifold charts.

Definition 1.1. Let X be a topological space. An orbifold chart on X consists of

+   (1) an open set \( U \subseteq X \);
+   (2) an open set \( \tilde{U} \subseteq \mathbb{R}^n \) for some \( n \);