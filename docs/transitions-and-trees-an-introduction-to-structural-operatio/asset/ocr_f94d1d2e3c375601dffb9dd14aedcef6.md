# 13.3.4 Properties of the type system

We can now analyse the type system for Flan. The first two sections deal only with Flan⁻, the sublanguage without recursive declarations. We consider letrec-declarations in Section 13.3.5.

# Subject reduction

Our first result is a preservation result commonly known as the subject reduction property; it states that a well-typed expression e will remain well-typed after a small-step transition.

The proof of this result proceeds by an induction on the derivation tree for the type judgment E ⊢ e : T. A complication is that we can perform substitutions as the result of a function application. Therefore we first need to show that whenever we substitute a variable x by a value v (where x does not occur free) of the same type within a well-typed expression e, the resulting expression e[x ↦ v] remains well-typed.

This is the content of the following important lemma.

**Lemma 13.17** (Substitution lemma) _Suppose that e is a Flan⁻ expression, that E[x ↦ T₁] ⊢ e : T and that for value v where x ∉ fv(v) we have E ⊢ v : T₁. Then E ⊢ e[x ↦ v] : T, where x ∉ dom(E)._

**Proof** The proof proceeds by induction on the structure of the derivation tree of the type judgment E ⊢ e : T. Many of the cases are similar, so we consider only two here and leave the remaining ones as an exercise.

+   **[varfun]:** Here, e = x. Since x[x ↦ v] = v and we have E ⊢ v : T₁, this case follows immediately.

+   **[absfun]:** Here, e = fn y.e₁. Since we are considering only confusion-free expressions, we know that y ≠ x and e[x ↦ v] = fn y.e₁[x ↦ v]. By virtue of our induction hypothesis, we have that E[y ↦ T₁] ⊢ e₁[x ↦ v], where x ∉ dom(E). By using [ABSFUN], we get that E ⊢ (fn y.e₁)[x ↦ v].

**Problem 13.18** Prove the remaining cases of the substitution lemma.

We can now prove the following theorem.

**Theorem 13.19** (Subject reduction) _Suppose e is a Flan⁻ expression and that E ⊢ e : T and e → e'. Then also E ⊢ e' : T._

**Proof** We proceed by induction on the derivation tree for e → e'. We do