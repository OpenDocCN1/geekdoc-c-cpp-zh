so that B ∩ Ω is measurable, and observe that

V(B ∩ Ω, Ω) = V(B, Ω)   and   P(B ∩ Ω, Ω) = P(B, Ω)

according to (5.1.1) and (4.5.1). Thus if V(B, Ω) < ∞ or P(B, Ω) < ∞, then B ∩ Ω ∈ BV(Ω). In this case, the equality V(B, Ω) = P(B, Ω) follows from Theorem 6.5.2. □

**Proposition 6.5.6.** Let E ∈ BV(Ω) and ε > 0. There is an open set U ⊂ Ω such that the following conditions are satisfied:

+   1. ∂_ε E ∩ U = ∂_ε E ∩ Ω;
+   2. P(U) ≤ β[P(E, Ω) + ε] where β = β(n) > 0;
+   3. the sets U and E ∩ U belong to BV(R^n);
+   4. the measures ||Dχ_E|| and ||Dχ_{E∩U}|| coincide on subsets of ∂_ε E ∩ Ω.

**PROOF.** For each x ∈ ∂_ε E ∩ Ω, select 0 < δ_x ≤ 1 with B(x, δ_x) ⊂ Ω. By Lemma 2.2.1, there is a family C of dyadic cubes such that

+   a. C is a star cover of ∂_ε E ∩ Ω;
+   b. for each C ∈ C there is x_C ∈ C ∩ ∂_ε E ∩ Ω with d(C) < δ_{x_C};
+   c. ∑_{C∈C} d(C)^{n−1} ≤ κ[η^{n−1}(∂_ε E ∩ Ω) + ε] where κ = κ(n) > 0.

Let U := int (∪ C). Conditions (a) and (b) imply, respectively, the inclusions ∂_ε E ∩ Ω ⊂ U and U ⊂ Ω. Thus ∂_ε E ∩ Ω = ∂_ε E ∩ U. Since

∪{int C : C ∈ C} ⊂ U ⊂ ∪{C : C ∈ C},

the sets U and ∪C are equivalent. By Theorem 6.5.5 and Propositions 5.1.7,

P(U) = V(∪C) ≤ ∑_{C∈C} V(C) = ∑_{C∈C} P(C) = 2n ∑_{C∈C} d(C)^{n−1}

and (c) shows that (2) is satisfied with β := 2nκ. Thus U ∈ BV(R^n), since (c) implies |U| < ∞. From the inclusion ∂_ε(E ∩ U) ⊂ (∂_ε E ∩ Ω) ∪ ∂_ε U we obtain E ∩ U ∈ BV(R^n). As ∂_ε E ∩ Ω ⊂ ∂_ε(E ∩ U), condition (4) follows. □

Proposition 6.5.6 allows us to derive many properties of sets in BV(Ω) from those in BV(R^n). Accordingly, in the remainder of this book we concentrate on the family BV(R^n).

# 6.6. Properties of BV sets

The additivity of flux, which is trivial for figures (Observation 2.1.1), holds also for BV sets, albeit nontrivially.