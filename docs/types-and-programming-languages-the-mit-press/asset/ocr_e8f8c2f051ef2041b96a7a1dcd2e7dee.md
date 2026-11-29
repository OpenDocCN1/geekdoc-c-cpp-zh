The final piece of the proof establishes that every top-down subexpression of a \(\mu\)-type can be found among its bottom-up subexpressions.

# 21.9.10 PROPOSITION: If S \(\in\) T, then S \(\le\) T.

Proof: We want to show that \(\mu TD = \mu BU\). By the principle of induction, this will follow if we can show that \(\mu BU = TD\) closed—that is, \(TD(\mu BU) \in \mu BU\). In other words, we want to show that (A, B) \(\in TD(\mu BU)\) implies (A, B) \(\in \mu BU = BU(\mu BU)\). The latter will be true if every clause of TD that could have generated (A, B) from \(\mu BU\) is matched by a clause of BU that also generates (A, B) from \(\mu BU\). This is trivially true for all the clauses of TD except the last, since they are exactly the same as the corresponding clauses of BU. In the last clause, (A, B) = (S, \(\mu X\).T) \(\in TD(\mu BU)\) and (S, [X \(\mapsto\) \(\mu X\).T]T) \(\in \mu BU\) or, equivalently, S \(\le\) [X \(\mapsto\) \(\mu X\).T]T. By Lemma 21.9.9, either S \(\le \mu X\).T, which is (S, \(\mu X\).T) \(\in \mu BU\) what is needed, or S = [X \(\mapsto\) \(\mu X\).T]S' for some S' with (S', T) \(\in \mu BU\). The latter implies (S, \(\mu X\).T) \(\in BU(\mu BU) = \mu BU\), by the last clause of BU.

Combining the facts established in this section gives us the final result.

# 21.9.11 PROPOSITION: For any \(\mu\)-types S and T, the set \(reachable_{sm}(S, T)\) is finite.

Proof: For S and T, let Td be the set of all their top-down subexpressions, and Bu be the set of all their bottom-up subexpressions. According to Proposition 21.9.5, \(reachable_{sm}(S, T) \subseteq Td \times Bu\). By Proposition 21.9.10, \(Td \times Td \subseteq Bu \times Bu\). By Lemma 21.9.8, the latter set is finite. Therefore, \(reachable_{sm}(S, T)\) is finite.

# 21.10 Digression: An Exponential Algorithm

The algorithm subtype presented at the beginning of §21.9 (Figure 21-4) can be simplified a bit more by making it return just a boolean value rather than a new set of assumptions (see Figure 21-5). The resulting procedure, subtype\(^{ec}\), corresponds to Amadio and Cardelli's algorithm for checking subtyping (1993). It computes the same relation as the one computed by subtype, but much less efficiently because it does not remember pairs of types in the subtype relation across the recursive calls in the — and \(\times\) cases. This seemingly innocent change results in a blowup of the number of recursive calls the algorithm makes. Whereas the number of recursive calls made by subtype is proportional to the square of the total number of subexpressions in the two argument types (as can be seen by inspecting the proofs of Lemma 21.9.8 and Proposition 21.9.11), in the case of subtype\(^{ec}\) it is exponential.