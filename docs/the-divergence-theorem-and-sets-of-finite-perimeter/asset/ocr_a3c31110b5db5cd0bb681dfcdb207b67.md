for each \(v \in C(\Omega;\mathbb{R}^n)\). Being convergent, the sequence \(\{\Gamma^*(\alpha_i)\}\) is bounded in \((C(\Omega;\mathbb{R}^n), \mathcal{S}^*)\). Thus for each bounded set \(B \subset C(\Omega;\mathbb{R}^n)\),

\[ \sup \left\{ \left| \int_\Omega v \cdot d(Dg_i) \right| : v \in B \text{ and } i=1,2,\dots \right\} \] \[ = \sup \left\{ \left| \langle \Gamma^*(\alpha_i), v \rangle \right| : v \in B \text{ and } i=1,2,\dots \right\} \] \[ = \sup \left\{ \left| \Gamma^*(\alpha_i) \right|_B : i=1,2,\dots \right\} < \infty. \]

Lemma 11.3.4 implies that \(\sup \|Dg_i\|(\Omega) < \infty\), and that there is a compact set \(K \subset \Omega\) containing the support of each \(g_i\). By Theorem 5.5.12, the sequence \(\{g_i\}\) has a subsequence, still denoted by \(\{g_i\}\), such that \(\lim \|g - g_i\|_{L^1(\Omega)} = 0\) for some \(g \in BV_c(\Omega)\). Moreover \(Dg = \text{w-lim}\, Dg_i\), by Proposition 5.5.4. Let \(\alpha := \mathcal{E}(g)\) and choose \(v \in C(\Omega;\mathbb{R}^n)\). Since the supports of \(g\) and of all \(g_i\) are contained in \(K\), we can apply the weak convergence to \(v\):

\[ \langle T, v \rangle = \lim \langle \Gamma^*(\alpha_i), v \rangle = - \lim \int_\Omega v \cdot d(Dg_i) = \] \[ = - \int_\Omega v \cdot d(Dg) = \langle \Gamma^*(\alpha), v \rangle. \]

From the arbitrariness of \(v\), we conclude \(T = \Gamma^*(\alpha)\). \(\square\)

**Remark 11.3.7.** Although we did not need this for the proof of Lemma 11.3.6, using the Riesz theorem (Theorem 5.4.4), one can show that the map

\[ \Lambda : \mu \mapsto L_\mu : M_c(\Omega;\mathbb{R}^n) \to C(\Omega;\mathbb{R}^n)^* \]

is bijective [27, Theorem 4.10.1]. Loosely speaking, it means that

\[ D : BV_c(\Omega) \to M_c(\Omega;\mathbb{R}^n) \quad \text{and} \quad \Gamma^* : CH(\Omega) \to C(\Omega;\mathbb{R}^n)^* \]

are two representations of the same map. A geometric rationale supports our vague assertion. Identifying vectors in \(C(\Omega;\mathbb{R}^n)\) with the corresponding \((n-1)\)-dimensional differential forms, the weak divergence operator \(\Gamma\) becomes the weak exterior derivative. In this context, interpreting elements of \(BV_c(\Omega)\) as \(n\)-dimensional normal currents [33, Section 4.5.1], it is clear that the adjoint map \(\Gamma^*\) is the boundary operator \(D\). This reasoning suggests that diagram (11.3.3) may commute. The actual verification of it is routine.

The following theorem is an easy corollary of Lemmas 11.3.1 and 11.3.6.

**Theorem 11.3.8.** *Let \(L \in \mathcal{D}'(\Omega)\). The equation \(\operatorname{div} v = L\) has a weak solution \(v \in C(\Omega;\mathbb{R}^n)\) if and only if \(L\) is a charge in \(\Omega\).*

Let \(f \in L^1_{\text{loc}}(\Omega)\). Combining Theorem 11.3.8 and Proposition 10.1.4, we see at once that the equation \(\operatorname{div} v = f\) has a weak solution \(v \in C(\Omega;\mathbb{R}^n)\). In view of this and Theorem 11.2.4, the equation \(\operatorname{div} v = f\) has bounded weak solutions, as well as continuous weak solutions. The next theorem shows that it has a solution \(v\) which is bounded and continuous simultaneously. The idea of the proof is due to T. De Pauw.