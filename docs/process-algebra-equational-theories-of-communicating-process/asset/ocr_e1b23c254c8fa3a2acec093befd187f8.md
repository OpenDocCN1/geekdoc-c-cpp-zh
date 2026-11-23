The formal definition of process theory BCP, the theory of Basic Communicating Processes, is given in Table 7.1. It extends theory (BSP + DH)(A) of Table 6.8. The theory thus includes the encapsulation operator because this operator is essential in describing communication between processes, as illustrated by the example in Section 7.3. As before, the theory has as a parameter the set of actions A. Besides this, it has as a second parameter a communication function γ : A × A → A satisfying the conditions of Definition 7.2.1 (Communication function). The signature of process theory BCP(A, γ) extends the signature of the process theory (BSP + DH)(A) with the merge operator ||, the left-merge operator |, and the communication-merge operator |. The three new operators bind stronger than choice but weaker than action prefix. The axioms of BCP(A, γ) are the axioms in Table 7.1 added to the axioms of theory (BSP + DH)(A) of Table 6.8. Note that Axioms LM3 and CM4–6 are actually axiom schemes: there is such an axiom for each combination of atomic actions a, b, c ∈ A occurring in them.

__BCP(A, γ)__
(BSP + DH)(A):
binary: || ... | ... | ... :
x, y, z:
x || y = x || y || y || x || x + y || x | y = y | x SC1
0 || x = 0 LM1 x || M
1 || x = x LM2 x || 1 = x SC2
a(x || y) = a(x || y) LM3 1 || x = 1 SC3
(x + y) || z = x || z + y || z LM4
0 | x = 0 CM1 (x || y) || z = x || (y || z) SC4
(x + y) | z = x | z + y | z CM2 (x || y) | z = x | (y || z) SC5
1 | 1 = 1 CM3 (x || y) || z = x || (y || z) SC6
a.x | 1 = 0 CM4 (x || y) || z = x || (y || z) SC7
a.x | b.y = c(x || y) if γ(a, b) = c CM5
a.x | b.y = 0 if γ(a, b) is not defined CM6
Table 7.1. The process theory BCP(A, γ) (with a, b, c ∈ A).

Axioms M, LM1–4, and CM1–6 of BCP(A, γ) have been discussed above. They serve to rewrite each closed term involving parallel composition operators into a closed BSP(A)-term (see the elimination theorem below). Besides these axioms, the theory BCP(A, γ) contains seven additional axioms denoting properties of parallel composition, the so-called Axioms of Standard Concurrency. These properties are often convenient.

The commutativity and associativity of the merge operator, and the fact that