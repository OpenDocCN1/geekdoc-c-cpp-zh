![](bbox=[0.28, 0.07, 0.45, 0.16])

Fig. 4.2. BSP(A) is a conservative ground-extension of MPT(A).

system. This term deduction system is an extension of the term deduction system for MPT(A) given in Section 3.3. The term model is the quotient algebra of the term algebra modulo bisimilarity. The first step is to define the term algebra of closed BSP(A)-terms.

**Definition 4.4.2 (Term algebra)** The term algebra for BSP(A) is the algebra P(BSP(A)) = (C(BSP(A)), +, (a._)_{a \in A}, 0, 1).

The next step in the construction of a model is to turn the set of closed terms into a transition-system space (see Definition 3.1.1). The sets of states and labels are the sets of closed terms C(BSP(A)) and actions A, respectively. Both the ternary transition relation \(\rightarrow \subseteq C(BSP(A)) \times A \times C(BSP(A))\) and the termination predicate \(\downarrow \subseteq C(BSP(A))\) are defined through the term deduction system in Table 4.4 that extends the term deduction system in Table 4.2. In other words, the transition relation and the termination predicate are the smallest relation and predicate satisfying the deduction rules in Tables 4.2 and 4.4. Note that the domain over which the variables range in Table 4.2 has (implicitly) been extended from the closed MPT(A)-terms to the set of closed BSP(A)-terms.

| | |
|---|---|
| TDS(BSP(A)) |
| TDS(MPT(A)); |
| constant: 1; |
| x, y: |
| 1 ↓ | x ↓ | y ↓ |
| | (x + y) ↓ | (x + y) ↓ |

Table 4.4. Term deduction system for BSP(A).

The term deduction system for BSP(A) has three extra deduction rules when compared to the term deduction system for MPT(A). The first rule is an axiom: it says that 1 can terminate. The other two rules state that an alternative-