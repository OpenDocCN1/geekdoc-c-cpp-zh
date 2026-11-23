+   1. \(\le\) is reflexive (for all terms \(x\), \(x \le x\)),
+   2. \(\le\) is anti-symmetric (for all \(x, y\), \(x \le y\) and \(y \le x\) implies MPT(A) + \(x = y\)),
+   3. \(\le\) is transitive (for all \(x, y, z\), \(x \le y\) and \(y \le z\) implies \(x \le z\)).

+   (c) Give an example of two closed MPT(A)-terms \(p\) and \(q\) such that not \(p \le q\) and not \(q \le p\).
+   (d) Prove that for any terms \(x, y, z\), \(x \le y\) implies \(x + z \le y + z\).
+   (e) Give an example of two closed MPT(A)-terms \(p\) and \(q\) such that \(p \le q\) but not \(a.p \le a.q\) (with \(a \in A\)).

# 4.3 The term model

In the previous section, the process theory MPT(A), with \(A\) a set of actions, has been introduced. This section presents a model of this equational theory, following the concepts explained in Section 2.3. The model is built using the semantic framework of Chapter 3.

The starting point of the construction of this model is a so-called *term algebra*. The term algebra for the theory MPT(A) has as its universe the set of all closed MPT(A)-terms. The constants and functions of the term algebra are the constants and functions of MPT(A). The identity on the domain of the algebra is the syntactical equivalence of terms (denoted \(\equiv\); see Definition 2.2.3 (Terms)). The term algebra itself is not a model of MPT(A). The reason is that syntactical equivalence of terms does not coincide with derivability as defined by the axioms of MPT(A). The term algebra can be turned into a model by transforming its domain, the closed MPT(A)-terms, into a transition-system space, as defined in Definition 3.1.1. As a consequence, bisimilarity, as defined in Definition 3.1.10, becomes an equivalence relation on closed MPT(A)-terms. As already suggested before, it turns out that bisimilarity is a suitable equivalence that matches derivability in MPT(A). It is shown that bisimilarity is a congruence on the term algebra. The term algebra modulo bisimilarity is shown to be a model of MPT(A), referred to as the term model. Finally, it is shown that the process theory MPT(A) is a ground-complete axiomatization of the term model.

The remainder often uses the notation \(C(T)\) to denote the set of closed terms over the signature of a process theory \(T\). (Note that this slightly generalizes the notation for closed terms introduced in Definition 2.2.3 (Terms).)

**Definition 4.3.1 (Term algebra)** The algebra \(\text{P}(\text{MPT}(A)) = (\mathcal{C}(\text{MPT}(A)), +, (a.\_)_{a \in A}, 0)\) is called the *term algebra* for theory MPT(A). Recall from