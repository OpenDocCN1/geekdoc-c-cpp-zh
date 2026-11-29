$$
‖Dg_k‖(Ω) = ∫_Ω |D[f_k(kx/(k+1))]| dx
= ((k+1)/k)^{n−1} ∫_{φ_k(Ω)} |Df_k(x)| dx
≤ ((k+1)/k)^{n−1} ‖Df_k‖(Ω)
$$

by the Fubini and change of variables theorems. These inequalities, (∗), and Proposition 5.1.7 imply lim ‖g_k − g‖_{L^1(Ω)} = 0 and
$$
limsup ‖Dg_k‖(Ω) ≤ lim ‖Df_k‖(Ω) = ‖Dg‖(Ω) ≤ liminf ‖Dg_k‖(Ω). □
$$

Recall from (5.1.2) that a norm in BV(Ω) is defined by
$$
‖f‖_{BV(Ω)} = ‖f‖_{L^1(Ω)} + ‖Df‖(Ω)
$$
for each f ∈ BV(Ω).

**Lemma 5.8.2.** Let Ω be convex, and let U ⊂ ℝ^n be an open set for which Ω ⊂ U. There is a constant κ > 0 such that each g ∈ Lip(Ω) has an extension h ∈ Lip(ℝ^n) satisfying the following conditions:

+   (i) spt h ⊂ U,
+   (ii) ‖h‖_{L^∞(ℝ^n)} ≤ ‖g‖_{L^∞(Ω)},
+   (iii) ‖h‖_{BV(ℝ^n)} ≤ κ‖g‖_{BV(Ω)}.

PROOF. Select z ∈ Ω, and let φ : cl Ω − {z} → ℝ^n − Ω be the radial reflection from z across ∂Ω. More precisely: for x ∈ Ω − {z}, the ray

$$
ℓ_x := {z + t(x−z) : t ∈ ℝ_+}
$$

emanating from z and passing through x meets ∂Ω at a unique point x′, and we let φ(x) := 2x′ − x. There is a compact set K ⊂ Ω such that z ∈ int K and the open set V := clΩ ∪ φ(Ω − K) satisfies Ω ⊂ V ⊂ U. The restriction ψ = φ | (Ω − K) is a lipomorphism from Ω − K onto V − clΩ. Since g has a Lipschitz extension to clΩ, still denoted by g,

$$
g_1(x) := { g(x)  if x ∈ clΩ;  g[ψ^{−1}(x)]  if x ∈ V − clΩ }
$$

defines a Lipschitz function g_1 on V which extends g and satisfies

$$
‖g_1‖_{L^∞(V)} ≤ ‖g‖_{L^∞(Ω)},
$$
$$
‖g_1‖_{L^1(V)} ≤ β‖g‖_{L^1(Ω)},  ‖Dg_1‖_{L^1(V)} ≤ β‖Dg‖_{L^1(Ω)}  (∗)
$$

where β > 0 is a constant depending only on Lip(ψ). Select open sets V_1, V_2 so that Ω ⊂ V_1 ⊂ V_2 ⊂ V, and find φ ∈ C^1(ℝ^n) with χ_{V_1} ≤ φ ≤ χ_{V_2}. We see at once that h : ℝ^n → ℝ defined by the formula

$$
h(x) := { g_1(x)φ(x)  if x ∈ V;  0  if x ∈ ℝ^n − V }
$$