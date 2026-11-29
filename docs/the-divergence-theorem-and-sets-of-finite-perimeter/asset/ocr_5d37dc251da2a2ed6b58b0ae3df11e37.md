for each φ ∈ L^0(E, μ; ℝ^s), and for 1 ≤ p ≤ ∞, define

L^p(E, μ; ℝ^s) := { f ∈ L^0(E, μ; ℝ^s) : ‖f‖_{L^p(E,μ;ℝ^s)} < ∞ }.

Let 1 ≤ p ≤ ∞ and 1 ≤ q ≤ ∞ be such that 1/p + 1/q = 1 where we define 1/∞ := 0. The Hölder inequality

‖fg‖_{L^1(E,μ;ℝ^s)} ≤ ‖f‖_{L^p(E,μ;ℝ^s)} ‖g‖_{L^q(E,μ;ℝ^s)}    (1.3.1)

holds for each f,g ∈ L^0(E, μ; ℝ^s); see [63, Theorem 3.5].

Let μ be a Borel measure in an open set Ω ⊂ ℝ^m. For 1 ≤ p ≤ ∞, we denote by L^p_loc(Ω, μ; ℝ^s) the linear space of all maps φ ∈ L^0(Ω, μ; ℝ^s) such that φ | U belongs to L^p(U, μ; ℝ^s) for each open set U ⊂ Ω. Unless stated otherwise, throughout we assume that L^p_loc(Ω, μ; ℝ^s) has been equipped with the Fréchet topology defined by seminorms

φ ↦ ‖φ | U‖_{L^p(U,μ;ℝ^s)} : L^p_loc(Ω, μ; ℝ^s) → ℝ

where U ⊂ Ω is an open set; cf. Example 1.2.2. We write L^p(E, μ) and L^p_loc(Ω, μ) instead of L^p(E, μ; ℝ) and L^p_loc(Ω, μ; ℝ), respectively.

The following theorem is essential for establishing Theorem 2.3.7 and Proposition 7.4.3 below; in addition, it simplifies proofs of some differentiation results (Theorems 4.3.4 and 6.2.3 below). We call it the Henstock lemma, but the name Saks-Henstock lemma is also used — cf. [44] and [37].

**Theorem 1.3.5.** Let μ be a Radon measure in X ⊂ ℝ^m, let E ⊂ X be a μ measurable set with μ(E) < ∞, and let f ∈ L^1(E, μ) be real-valued. Given ε > 0, there is δ : E → ℝ_+ satisfying the following condition: for every collection {E_1, ..., E_p} of μ measurable μ nonoverlapping subsets of E, and for every set of points {x_1, ..., x_p} ⊂ E, the inequality

∑_{i=1}^p | f(x_i) μ(E_i) − ∫_{E_i} f dμ | < ε

holds whenever d(E_i ∪ {x_i}) < δ(x_i) for i = 1, ..., p.

**PROOF.** Choose ε > 0, and using the Vitali-Carathéodory theorem [63, Theorem 2.25], find functions g and h defined on E that are, respectively, upper and lower semicontinuous, and satisfy

g ≤ f ≤ h and ∫_E (h − g) dμ < ε.

There is δ : E → ℝ_+ such that g(y) < f(x) + ε and h(y) > f(x) − ε for all x, y ∈ E with |x − y| < δ(x). If {E_1, ..., E_p} and {x_1, ..., x_p} satisfy the