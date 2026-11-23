| |
|---|
| TCP(A, γ) |
| TSP(A), BCP(A, γ); |
| - |
| x; |
| x [] 0 = x · 0 SC8 |

Table 7.5. The process theory TCP(A, γ).

![](bbox=[0.15, 0.24, 0.85, 0.4])

Fig. 7.5. Conservativity results for TCP(A, γ).

# Theorem 7.7.1 (Standard concurrency) For closed TCP(A, γ)-terms, Axiom SC8 is derivable from the other axioms of TCP(A, γ).

Proof By structural induction. See Exercise 7.7.2.

The term deduction system underlying the term model of theory TCP(A, γ) is just the union of the two term deduction systems for TSP(A) and BCP(A, γ). It is a useful exercise to show that the resulting term model admits a soundness and a ground-completeness theorem.

Extension of TCP(A, γ) with other features does not present difficulties. For instance, it is straightforward to extend the theory with projection operators π_n for all n ∈ N, resulting in the theory TCP + PR(A, γ), or with renaming (see Section 6.7), resulting in (TCP + RN)(A, γ).

# Example 7.7.2 (CSP parallel composition and communication) As an example of a definition in the theory (TCP + RN)(A, γ), consider the parallel composition operator of CSP, see [Hoare, 1985]. For a given set of action names S, the actions in S must synchronize as much as possible, where different actions with the same name may synchronize, resulting in one occurrence of the same action. The difficulty is to ensure that these actions do not occur by themselves when they should synchronize. In order to achieve this,