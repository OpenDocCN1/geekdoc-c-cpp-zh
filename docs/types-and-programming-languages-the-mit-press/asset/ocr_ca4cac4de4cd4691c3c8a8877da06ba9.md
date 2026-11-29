Parallel reduction

T => T (QR-REFL)

S1 => T1   S2 => T2
------------------- (QR-ARROW)
S1 => S2 => T1 => T2

S2 => T2
------------------- (QR-ALL)
∀X::K1. S2 => ∀X::K1. T2

S2 => T2 (QR-ABS)
λX::K1. S2 => λX::K1. T2

S1 => T1   S2 => T2 (QR-APP)
S1 => S2 => T1 => T2

S12 => T12   S2 => T2 (QR-APPABS)
(λX::K11. S12) S2 => [X → T2]T12

Figure 30-3: Parallel reduction on types

+   3. If Γ, Y :: J, Δ ⊢ t : T and Γ ⊢ S :: J, then Γ, [Y → S]Δ ⊢ [Y → S]t : [Y → S]T. [Y ⇒ S]T.

Proof: Straightforward induction on derivations, using weakening (Lemma 30.3.2) for the K-TVAR, and T-VAR cases. For the Q-APPABS case, we also need the observation that [X → [Y → S]T2]([Y → S]T12) is the same thing as [Y → S]([X → T2]T12).

# Type Equivalence and Reduction

For establishing the properties of typing in Fw, it is convenient to use a directed variant of the type equivalence relation, called parallel reduction (see Figure 30-3). The differences from type equivalence are that the rules of symmetry and transitivity are dropped, and that the QR-APPABS rule allows reductions in the subphrases of the redex. Dropping symmetry gives the reduction relation a more “computational” feel, with (λX:K11. T12) T2 reducing to [X → T2]T12, but not the other way around; this directness makes the reduction easier to analyze, e.g., in the proof of Lemma 30.3.12 below. Dropping transitivity and allowing reduction of the components at the same time as reducing a lambda-redex are technicalities: we make these changes to obtain a relation with the single-step diamond property stated in Lemma 30.3.8 below. A key property of the parallel reduction relation is that its transitive and symmetric closure, written ⇒*, coincides with type equivalence.

30.3.5 LEMMA: S ≡ T iff S ⇒* T.

Proof: The (⇒) direction is obvious. For the (⇐) direction, the only difficulty is the fact that a type equivalence derivation may use instances of Q-SYMM and Q-TRANS at arbitrary points, while the definition of the ⇒* relation permits