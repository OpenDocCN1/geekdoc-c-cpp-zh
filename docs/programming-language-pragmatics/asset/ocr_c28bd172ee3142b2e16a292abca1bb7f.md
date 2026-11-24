# 12.1 Logic Programming Concepts

Logic programming systems allow the programmer to state a collection of *axioms* from which theorems can be proven. The user of a logic program states a theorem, or *goal*, and the language implementation attempts to find a collection of axioms and inference steps (including choices of values for variables) that together imply the goal. Of the several existing logic languages, Prolog is by far the most widely used.

**EXAMPLE 12.1 Horn clauses**

In almost all logic languages, axioms are written in a standard form known as a Horn clause. A Horn clause consists of a head or consequent $H$, and a body consisting of terms $B_i$:

$$H \leftarrow B_1, B_2, ..., B_n$$

The semantics of this statement are that when the $B_i$ are all true, we can deduce that $H$ is true as well. When reading aloud, we say “$H$, if $B_1, B_2, ..., \text{and } B_n$.” Horn clauses can be used to capture most, but not all, logical statements. (We return to the issue of completeness in Section C-12.3.)

**EXAMPLE 12.2 Resolution**

In order to derive new statements, a logic programming system combines existing statements, canceling like terms, through a process known as resolution. If we know that $A$ and $B$ imply $C$, for example, and that $C$ implies $D$, we can deduce that $A$ and $B$ imply $D$:

$$C \leftarrow A, B$$ $$D \leftarrow C$$ $$D \leftarrow A, B$$

In general, terms like $A$, $B$, $C$, and $D$ may consist not only of constants (“Rochester is rainy”) but also of *predicates* applied to *atoms* or to *variables*: $rainy(Rochester)$, $rainy(Seattle)$, $rainy(X)$.

**EXAMPLE 12.3 Unification**

During resolution, free variables may acquire values through *unification* expressions in matching terms, much as variables acquire types in ML (Section 7.2.4):

$$flowery(X) \leftarrow rainy(X)$$ $$rainy(Rochester)$$ $$flowery(Rochester)$$

In the following section we consider Prolog in more detail. We return to formal logic, and to its relationship to Prolog, in Section C-12.3.