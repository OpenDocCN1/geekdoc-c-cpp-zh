| | |
|---|---|
| BSP*(A) | |
| BSP(A): | |
| unary: $(a^- : a^*)_{a \in A}:$ | |
| x: | |
| $a.(a^*x) + x = a^*x$ | PI1 |
| $a^*(a^*x) = a^*x$ | PI2 |

of BSP*(A). The closed BSP*(A)-terms with the signature of theory BSP*(A) form the term algebra P(BSP*(A)). This term algebra can be turned into a model for BSP*(A) via the deduction system given in Table 4.8. Compared to the deduction system for theory BSP(A) (see Tables 4.2 and 4.4), it contains three new deduction rules, all three for prefix-iteration operators. The first prefix-iteration rule implies that a closed term a*p can execute action a an arbitrary number of times. The other two rules state that closed term a*p can mimic the behavior (action execution and termination) of closed term p.

| | |
|---|---|
| TDS(BSP*(A)) | |
| TDS(BSP(A)): | |
| unary: $(a^2 : a)_{a \in A}:$ | |
| x, x': | |
| $a^*x \to a^*x$ | |
| $\frac{x \xrightarrow{b} x'}{a^*x \to x'}$ | |
| $\frac{x \downarrow}{a^*x \downarrow}$ | |

**Example 4.6.1 (Transition systems)** The transition systems that can be associated with terms a*1, a*0, and a*(b.1) are given in Figure 4.7. Note that transition systems induced by closed BSP*(A)-terms are still regular, but now, loops from a node to itself can occur. The relationship between (closed terms in) equational theories and regular transition systems is addressed in more detail in the next chapter. One of the results given in that chapter is an equational theory that precisely captures all regular transition systems.

**Proposition 4.6.2 (Congruence)** Bisimilarity is a congruence on term algebra P(BSP*(A)).