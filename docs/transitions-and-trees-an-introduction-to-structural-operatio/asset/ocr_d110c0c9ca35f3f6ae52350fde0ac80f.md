Then we can define the property eventually $Q$ is true, written $EFQ$, recursively by

$$EFQ = Q \vee \circ EFQ.$$

For either it is the case that $Q$ is true now or after the next step it is the case that $Q$ will eventually hold.

We can therefore specify program properties by means of recursively defined formulae. We can then use Theorem 15.3 to compute the set of program configurations which satisfy $EFQ$.

The operator $\circ$ is known as a *modality*; logics with operators of this kind are known as modal logics and have become very important in computer science. The idea of considering modal logics with recursive declarations dates back to unpublished notes from 1969 by Dana Scott and Jaco de Bakker; after that, the important developments in the area are from the 1980s and onwards. Two particularly important developments of this era are due to Dexter Kozen (1982), who introduced the so-called propositional $\mu$-calculus, and to Emerson and Clarke (1980), who independently of Kozen devised a modal logic with least as well as greatest fixed points.

# 15.9.2 A recursively defined program equivalence

The ‘dual’ version of Theorem 15.3, which talks about the existence of a *maximal* fixed-point, has applications in the study of program equivalence. For Definition 8.8 of bisimulation equivalence speaks of the maximal bisimulation relation, and this can be defined recursively. Let us here recall the definition.

Definition 15.32 Let $\Gamma = (\Gamma, A, \xrightarrow{a})$ be a labelled transition system. A bisimulation is a relation $R \subseteq \Gamma \times \Gamma$ which satisfies the following conditions.

If $xRy$ then for all $a \in A$ we have that

+   1. If $x \xrightarrow{a} x'$ then there exists a $y'$ such that $y \xrightarrow{a} y'$, where $x'Ry'$.  
+   2. If $y \xrightarrow{a} y'$ then there exists an $x'$ such that $x \xrightarrow{a} x'$, where $x'Ry'$.

If $xRy$ for some bisimulation $R$ over $\Gamma$, we say that $x$ and $y$ are bisimulation equivalent (or bisimilar) and write $x \sim y$.

Another way of putting this is that we have defined a relation $\sim$ by the following recursive definition.

Definition 15.33 Let $\mathcal{G} = (\Gamma, A, \xrightarrow{a})$ be a labelled transition system. Then $\sim$ is the largest relation $\sim \subseteq \Gamma \times \Gamma$ which satisfies the following conditions:

If $xRy$ then for all $a \in A$ we have that