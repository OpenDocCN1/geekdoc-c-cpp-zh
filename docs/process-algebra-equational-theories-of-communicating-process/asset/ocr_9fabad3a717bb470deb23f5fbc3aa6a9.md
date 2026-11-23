$-\mathit{TDS}(\langle \text{BSP}_\perp + \text{SHD} \rangle(\text{A}), \mathit{effect})$
$-\mathit{TDS}(\langle \text{BSP}_\perp + \text{RSE} \rangle(\text{A}), \mathit{effect});$
\(\text{unary}: \mathit{rs}: \langle \text{P.A} \rangle_p \in \text{pP};\)
\(\text{x}, \text{x}':\)
\[
\frac{(\text{x}, \text{v}[\text{true}/\text{P}]) \xrightarrow{\text{a}} (\text{x}', \text{v}')}{(\text{P} \Delta \text{x}, \text{v}) \xrightarrow{\text{a}} (\text{P} \Delta \text{x}', \text{effect}(\text{a}, \text{v}))} \quad \frac{(\text{x}, \text{v}[\text{false}/\text{P}]) \xrightarrow{\text{a}} (\text{x}', \text{v}')}{(\text{P} \Delta \text{x}, \text{v}) \xrightarrow{\text{a}} (\text{P} \Delta \text{x}', \text{effect}(\text{a}, \text{v}))}\\
\frac{(\text{x}, \text{v}[\text{true}/\text{P}]) \searrow}{(\text{P} \Delta \text{x}, \text{v}) \searrow} \quad \frac{(\text{x}, \text{v}[\text{false}/\text{P}]) \searrow}{(\text{P} \Delta \text{x}, \text{v}) \searrow}\\
\frac{(\text{x}, \text{v}) \searrow}{(\text{rs}(\text{x}), \text{v}) \searrow}
\]

# Table 10.15. Term deduction system for \(\langle \text{BSP}_\perp + \text{SHD} \rangle(\text{A})\) (with \(\text{a} \in \text{A}\), \(\text{v}, \text{v}' \in \text{BV}\), and \(\text{P} \in \text{pP}\)).

+   (a) \(\text{rs}(\text{p} \mid \text{q}) = \text{rs}(\text{q}) + \text{rs}(\text{q});\)
+   (b) \(\text{rs}(\text{p} \parallel \text{q}) = \text{rs}(\text{p});\)
+   (c) \(\text{rs}(\text{p} \parallel \text{q}) = \text{rs}(\text{p}) + \text{rs}(\text{q});\)
+   (d) \(\text{rs}(\partial_{\text{H}}(\text{p})) = \text{rs}(\text{p});\)

+   10.4.9 Prove that, for any closed (BCP\(_\perp\) + RSE)(A, \(\gamma\))-term \(p\), (BCP\(_\perp\) + RSE)(A, \(\gamma\)) \(\vdash\) rs(\(p\)) = \(\phi \neq 0\), for some \(\phi \in \text{FB}\).

+   10.4.10 Show that both rs(x . y) = rs(x) + rs(y) and rs(x | y) = rs(x . y) = rs(x) are not derivable from theory (TCP\(_\perp\) + RSE)(A, \(\gamma\)) (i.e., (BCP\(_\perp\) + RSE)(A, \(\gamma\)) extended with sequential composition), not even for closed terms.

+   10.4.11 Give details for the construction of term models for the various equational theories introduced in this section. Investigate elimination, soundness, ground-completeness, and conservativity.

+   10.4.12 Derive a recursive specification in (BCP\(_\perp\) + RSE)(A, \(\gamma\)) for the process TL\(_\perp\) || CD of Example 10.4.7 (Signal observation: traffic light). Also make the effect function specifying the effect of actions on valuations of propositional variables explicit.

+   10.4.13 Derive recursive specifications in (BCP\(_\perp\) + RSE)(A, \(\gamma\)) for the three buffer processes \(\partial_H(\text{BS}_y \| \text{BS}_a)\) with \(H = \{?d, !d \mid d \in D\}\), \(\partial_H(\text{BS}_{2y} \| \text{BS}_{2a})\) (with \(H = \{!l, ?l\}\)) and \(\text{BS}_{3y} \| \text{BS}_{3a}\) of Example 10.4.8 (Communication and signal observation). Make the effect function specifying the effect of actions on valuations of propositional variables explicit, and draw a transition system for each of the three