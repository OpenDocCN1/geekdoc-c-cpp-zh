+   (iii) \(tr(a.p) = \{\epsilon\} \cup \{a\sigma \mid \sigma \in tr(p)\}\), for all actions \(a \in A\) and closed BSP(A)-terms \(p\);
+   (iv) \(tr(p + q) = tr(p) \cup tr(q)\), for all closed BSP(A)-terms \(p, q\).

With this interpretation, the non-empty prefix-closed trace sets T(A) form a model of BSP(A), i.e., for any closed BSP(A)-terms p and q, BSP(A) \(\vdash p = q\) implies \(tr(p) = tr(q)\).

However, theory BSP(A) is not a ground-complete axiomatization of the model. Consider the extra axiom in Table 12.1. This axiom is called the Trace Axiom. Theory BSP\(_{tr}\)(A) is also referred to as the basic equational theory of traces, or simply trace theory.

| | |
|---|---|
| BSP\(_{tr}\)(A) | |
| BSP(A); | |
| - | |
| x, y; | |
| \(a.(x + y) = a.x + a.y\) | TR |

Table 12.1. The process theory BSP\(_{tr}\)(A) (with \(\sigma \in A\)).

# **Theorem 12.1.4 (Soundness, ground-completeness of trace theory)** Equational theory BSP\(_{tr}\)(A) is a sound and ground-complete axiomatization of the model \(\mathbb{T}(A)\), i.e., for any closed BSP(A)-terms p and q, BSP\(_{tr}\)(A) \(\vdash p = q\) if and only if \(tr(p) = tr(q)\).

Proof First, consider soundness. Validity of Axioms A1–3 of Table 4.1 follows directly from the interpretation of alternative composition as set union in Definition 12.1.3 above. Axiom A6 follows as each non-empty prefix closed trace set contains the empty trace. Finally, consider Axiom TR. Then, for all actions \(a \in A\) and closed BSP(A)-terms p and q, \(tr(a.(p + q)) = \{\epsilon\} \cup \{a\sigma \mid \sigma \in tr(p + q)\} = \{\epsilon\} \cup \{a\sigma \mid \sigma \in tr(p) \cup tr(q)\} = \{\epsilon\} \cup \{a\sigma \mid \sigma \in tr(p)\} \cup \{a\sigma \mid \sigma \in tr(q)\} = tr(a.p) \cup tr(a.q) = tr(a.p + a.q)\). This proves soundness. Second, the outline of the ground-completeness proof is as follows. Consider two closed BSP(A)-terms p, q with the same trace set. Using Axioms TR and A2, all parentheses in p and q can be removed. Next, by A3, all duplicate occurrences of summands can be removed. In this way, normal forms \(p'\) and \(q'\) are obtained from which the trace sets can be immediately read off. Thus, p and \(q'\) are identical except for the order of the summands. This means that they can be proved equal by use of Axiom A1.