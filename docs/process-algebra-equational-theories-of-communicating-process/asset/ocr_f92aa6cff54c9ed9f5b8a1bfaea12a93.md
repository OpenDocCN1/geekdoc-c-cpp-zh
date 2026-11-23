+   (d) Give an example showing that p + q may be deadlock free even if one of the two terms p or q has a deadlock.
+   (e) Show that, if p has a deadlock, then a . p + q has a deadlock.
+   (f) Give an inductive definition defining when a closed BSP(A)-term has a deadlock in a model-independent way, that is consistent with the earlier two definitions concerning deadlocks (Definitions 3.1.14 and 4.4.14).
+   (g) Give an inductive definition defining deadlock freeness in a model-independent way.
+   (h) Prove that a closed term has a deadlock according to the inductive definition of item (f) if and only if it is not deadlock free according to the inductive definition of item (g).

+   4.4.4 Complete the proof of Theorem 4.4.7 (Soundness) by proving the validity of Axioms A1 through A3.

+   4.4.5 Prove Lemma 4.4.11.

# 4.5 Projection

This section considers an extension of the process theory BSP(A). Contrary to the situation in the previous section, this extension does not allow to describe more processes, but rather allows to describe already present processes in more ways than before. Thus, it is an extension for convenience.

Theory BSP(A) can be extended with a family of so-called projection operators \(\pi_n\), for each \(n \in \mathbf{N}\). There are several reasons for introducing such operators. First, they are interesting in their own right. Second, they are a good candidate to explain what concepts play a role in extending a process theory with additional syntax and axioms. (Recall that the simple extension of MPT(A) to BSP(A) discussed in the previous section does not introduce any new axioms.) Third, the projection operators turn out to be useful in reasoning about iterative and recursive processes; a simple form of iteration is introduced later in this chapter, and recursion is the topic of the next chapter. A more general form of iteration is briefly discussed in Chapter 6.

Let x be some term in some process theory. Intuitively speaking, the term \(\pi_n(x)\), for some \(n \in \mathbf{N}\), corresponds to the behavior of x up to depth n, where the depth is measured in terms of the number of actions that have been executed. Table 4.5 gives process theory (BSP + PR)(A), the extension of theory BSP(A) with projection operators.

Table 4.5 expresses that (BSP + PR)(A) is an extension of BSP(A), and gives the additional syntax and axioms. Note that the five axioms are in fact axiom