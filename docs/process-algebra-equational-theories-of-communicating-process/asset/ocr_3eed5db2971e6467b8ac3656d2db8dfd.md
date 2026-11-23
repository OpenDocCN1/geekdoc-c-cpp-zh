| | | |
|---|---|---|
| TDS(TSP(A)) | | |
| TDS(BSP(A)): | | |
| binary: :- | | |
| x, x', y, y': | | |
| x↓ y↓ (x.y)↓ | x --a--> x' x.y --a--> x'.y | x↓ y --a--> y' x.y --a--> y' |

Table 6.2. Term deduction system for TSP(A) (with a ∈ A).

p and q have this option; the second deduction rule states that actions from p can be executed; and the third deduction rule explains that actions from q can be executed in case p has an option to terminate.

**Proposition 6.3.2 (Congruence)** Bisimilarity is a congruence on P(TSP(A)).

Proof The property follows immediately from the format of the deduction rules in Tables 4.2, 4.4, and 6.2 by application of Theorem 3.2.7 (Congruence theorem).

**Definition 6.3.3 (Term model of TSP(A))** The term model of theory TSP(A) is the quotient algebra P(TSP(A)) / ≡_∞, see Definition 2.3.18 (Quotient algebra), where P(TSP(A)) is the term algebra defined in Definition 6.3.1.

**Theorem 6.3.4 (Soundness)** The process theory TSP(A) is a sound axiomatization of the algebra P(TSP(A)) / ≡_∞, i.e., P(TSP(A)) / ≡_∞ ⊨ TSP(A).

Proof The proof of this statement follows the same lines as the proof of soundness of BSP(A) with respect to P(BSP(A)) / ≡_∞ (Theorem 4.4.7). It must be shown that, for each axiom s = t of TSP(A), P(TSP(A)) / ≡_∞ ⊨ s = t. The axioms of BSP(A) form a subset of the axioms of TSP(A) and no deduction rules have been added for the operators from the signature of BSP(A). Therefore, the validity proof of the BSP(A) axioms remains valid. Hence, only the validity of the additional axioms A4, A5, and A7–A10 has to be proven. This is left as an exercise (Exercise 6.3.3).

The above theorem has two immediate corollaries.

**Corollary 6.3.5 (Soundness)** Let s and t be two TSP(A)-terms. If TSP(A) ⊢ s = t, then P(TSP(A)) / ≡_∞ ⊨ s = t.