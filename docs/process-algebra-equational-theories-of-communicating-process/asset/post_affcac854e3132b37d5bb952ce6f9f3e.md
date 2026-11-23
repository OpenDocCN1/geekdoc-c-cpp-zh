
either the tiger or the lady. He does not have a choice; in fact, the choice is made as soon as he chooses a door to open, which is the desired situation. In the previous chapter, such a choice was called a non-deterministic choice.

In Example 3.19, the described situation has been captured in the leftmost transition system of Figure 3.3. Term (4.2.1) corresponds to this transition system, except for the termination behavior. In Example 3.19, a distinction was made between successful and unsuccessful termination, expressed through a terminating state and a deadlock state, respectively. The process theory MPT(A) does not have the possibility to distinguish between these two kinds of termination behavior. Termination is specified by the inaction constant 0. In the next section, where a model of MPT(A) is given, it becomes clear that 0 corresponds to unsuccessful termination. In Section 4.4, theory MPT(A) is extended with a new constant that allows the specification of successful termination.

In Example 3.19, a second transition system is discussed, namely the rightmost transition system of Figure 3.3. Except for the termination behavior, also this transition system can be specified as an MPT(A)-term:

open.(cat + 0 + marry.0) (4.2.2)

For the same reasons as those given in Example 3.19, terms (4.2.1) and (4.2.2) describe different situations. Thus, it is desirable that the two terms are not derivably equal.

Generalizing the last observation in the above example means that terms of the form a.(x + y) and a.x + a.y, where a is an action and x and y are arbitrary but different terms, should not be derivably equal (unless x and y are derivably equal). It turns out that the general equality a.(x + y) = a.x + a.y is indeed not derivable from theory MPT(A) (see Exercise 4.3.7). In other words, action prefix does not distribute over alternative composition.

In term a.x + a.y, the choice between the eventual execution of x or y is made upon the execution of a, whereas in a.(x + y) this choice is made after the execution of a. In the terminology of Section 3.1, the two terms specify processes with different branching structure. Thus, (at least some) processes with different branching structure cannot be proven equal in theory MPT(A). In the next section, a model of MPT(A) is given in terms of the semantic domain introduced in the previous chapter. It turns out that derivability in MPT(A) coincides with bisimilarity in the semantic domain.

In Section 3.1, it has already been mentioned that it is not always necessary to distinguish between processes that only differ in branching structure. In the semantic domain, this translates to choosing another equivalence on transition systems. In the framework of the process theory MPT(A), it is possible to add the Distributivity of action prefix over choice as an axiom to the theory. In general, one has to design a process theory in such a way that derivability in the theory coincides with the desired semantic equivalence. In Chapter 1, bisimilarity has been chosen as the basic semantic equivalence. As a consequence, distributivity of action prefix over choice is not included as an axiom in theory MPT(A). Note that this conforms to the goal of this section that aims at developing a minimal process theory. By omitting distributivity of action prefix over choice from the minimal theory MPT(A), the freedom of adding it when necessary or desirable is retained. Of course, doing so has consequences for the semantic domain in the sense that a different equivalence on transition systems is needed in order to construct a model of the extended theory. Chapter 12 investigates a number of interesting axioms that lead to different semantic equivalences when they are included in a process theory.

## Exercises

- 4.2.1 Prove that the three axioms A1, A2, and A3 of MPT(A) are equivalent to the following *two* axioms:
  
  (x + y) + z = (y + z) + x A2'
  x + x = x A3
  
  (with x, y, z MPT(A)-terms).
  
  (Hint: First show that commutativity (A1) is derivable from A2' and A3.)

- 4.2.2 Prove that the three axioms A1, A2, and A3 of MPT(A) are equivalent to the following two axioms:
  
  (x + y) + z = y + (z + x) A2''
  x + x = x A3
  
  (with x, y, z MPT(A)-terms).
  
  (Hint: as in the previous exercise, show commutativity first. Use this several times in order to show associativity.)

- 4.2.3 For any (open) MPT(A)-terms x and y, define x ≤ y if and only if MPT(A) ⊢ x + y = y; if x ≤ y, it is said that x is a *summand* of y. The idea is that summand x describes a (not necessarily strict) subset of the alternatives of term x, and can thus be added to y without essentially changing the process.
  
  - (a) Prove that x ≤ y, for terms x and y, if and only if there is a term z such that MPT(A) ⊢ x + z = y.
  - (b) Prove that ≤ is a partial ordering, i.e., that
    - 1. \(\le\) is reflexive (for all terms \(x\), \(x \le x\)),
    - 2. \(\le\) is anti-symmetric (for all \(x, y\), \(x \le y\) and \(y \le x\) implies MPT(A) ⊢ \(x = y\)),
    - 3. \(\le\) is transitive (for all \(x, y, z\), \(x \le y\) and \(y \le z\) implies \(x \le z\)).
  - (c) Give an example of two closed MPT(A)-terms \(p\) and \(q\) such that not \(p \le q\) and not \(q \le p\).
  - (d) Prove that for any terms \(x, y, z\), \(x \le y\) implies \(x + z \le y + z\).
  - (e) Give an example of two closed MPT(A)-terms \(p\) and \(q\) such that \(p \le q\) but not \(a.p \le a.q\) (with \(a \in A\)).

## 4.3 The term model

In the previous section, the process theory MPT(A), with \(A\) a set of actions, has been introduced. This section presents a model of this equational theory, following the concepts explained in Section 2.3. The model is built using the semantic framework of Chapter 3.

The starting point of the construction of this model is a so-called *term algebra*. The term algebra for the theory MPT(A) has as its universe the set of all closed MPT(A)-terms. The constants and functions of the term algebra are the constants and functions of MPT(A). The identity on the domain of the algebra is the syntactical equivalence of terms (denoted \(\equiv\); see Definition 2.2.3 (Terms)). The term algebra itself is not a model of MPT(A). The reason is that syntactical equivalence of terms does not coincide with derivability as defined by the axioms of MPT(A). The term algebra can be turned into a model by transforming its domain, the closed MPT(A)-terms, into a transition-system space, as defined in Definition 3.1.1. As a consequence, bisimilarity, as defined in Definition 3.1.10, becomes an equivalence relation on closed MPT(A)-terms. As already suggested before, it turns out that bisimilarity is a suitable equivalence that matches derivability in MPT(A). It is shown that bisimilarity is a congruence on the term algebra. The term algebra modulo bisimilarity is shown to be a model of MPT(A), referred to as the term model. Finally, it is shown that the process theory MPT(A) is a ground-complete axiomatization of the term model.

The remainder often uses the notation \(C(T)\) to denote the set of closed terms over the signature of a process theory \(T\). (Note that this slightly generalizes the notation for closed terms introduced in Definition 2.2.3 (Terms).)

**Definition 4.3.1 (Term algebra)** The algebra \(\text{P}(\text{MPT}(A)) = (\mathcal{C}(\text{MPT}(A)), +, (a.\_)_{a \in A}, 0)\) is called the *term algebra* for theory MPT(A). Recall from Definition 2.2.3 (Terms) that syntactical equivalence, \(\equiv\), is the identity on the domain \(\mathcal{C}(\text{MPT}(A))\) of this algebra.

The term algebra is not a model of the process theory \(\text{MPT}(A)\), assuming the identity function as the interpretation of the signature of \(\text{MPT}(A)\) into \(\text{P}(\text{MPT}(A))\). The term algebra does not capture the equalities defined by the axioms of \(\text{MPT}(A)\). This can be easily seen as follows. Consider the equality \(a \cdot 0 + a \cdot 0 = a \cdot 0\), with \(a \in A\). Clearly, because of Axiom A3, \(\text{MPT}(A) \vdash a \cdot 0 + a \cdot 0 = a \cdot 0\), however, \(a \cdot 0 + a \cdot 0 \not\equiv a \cdot 0\). According to Definition 2.3.6 (Validity), this means that Axiom A3 is not valid in the term algebra \(\text{P}(\text{MPT}(A))\). As a direct consequence, the term algebra is not a model of \(\text{MPT}(A)\) (see Definition 2.3.8 (Model)).

The second step in the construction of a model of the theory \(\text{MPT}(A)\) is to turn the set of process terms \(\mathcal{C}(\text{MPT}(A))\) into a transition-system space as defined in Definition 3.1.1. The sets of states and labels are the sets of closed terms \(\mathcal{C}(\text{MPT}(A))\) and actions \(A\), respectively. A direct consequence of this choice is that closed \(\text{MPT}(A)\)-terms are turned into transition systems. The termination predicate \(\downarrow\) and the (ternary) transition relation \(\rightarrow \cdot \rightarrow\) are defined through a term deduction system. Recall that deduction systems are discussed in Section 3.2. The transition relation is constructed from a family of binary transition relations \(\rightarrow \cdot \rightarrow_a\) for each atomic action \(a \in A\). If \(p\) and \(p'\) are closed terms in \(\mathcal{C}(\text{MPT}(A))\), intuitively, \(p \xrightarrow{a} p'\) holds if and only if \(p\) can execute an action \(a\) and thereby transforms into \(p'\). The deduction system defining the termination predicate and the transition relation is given in Table 4.2. The tabular presentation of the deduction system is similar to the presentation of equational theories as outlined in Chapter 2. The term deduction system corresponding to an equational theory \(T\) is referred to as \(\text{TDS}(T)\). The first entry of Table 4.2 gives the signature of the term deduction system. The second entry contains the deduction rules. The termination predicate and the ternary transition relation of the transition-system space under construction are defined as the smallest set and relation satisfying these deduction rules, as explained in Definition 3.2.3 (Transition-system space induced by a deduction system).

The first deduction rule (which actually has an empty set of premises and is therefore also called an axiom, as explained in Section 3.2) states that any process term \(a \cdot p\), with \(a\) an action and \(p\) another process term, can execute the atomic action \(a\) and thereby transforms into process term \(p\). The other two deduction rules explain that a process term \(p + q\) can execute either an action from \(p\) or an action from \(q\). As a consequence, the alternative disappears and can no longer be executed. Since the term deduction system for theory \(\text{MPT}(A)\) does not have any rules for termination, the termination predicate
