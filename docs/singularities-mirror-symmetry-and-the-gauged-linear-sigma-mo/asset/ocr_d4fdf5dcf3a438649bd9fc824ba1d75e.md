A map from a curve C to \([\mathbb{C}^5 \times \mathbb{C}/\mathbb{C}^*]\) can be described by a line bundle \(\mathcal{L}\) over \(C\) and sections \((\varphi_1, \dots, \varphi_5) \in H^0(C, \mathcal{L})\) and \(\rho \in H^0(C, \mathcal{L}^{-5})\). Since the stability condition of geometric invariant theory (GIT) for \(\mathbb{P}^4\) is given by \((x_1, \dots, x_5) \neq 0\), or

\(K_{\mathbb{P}^1} = (\mathbb{C}^5 \times \mathbb{C} - (0, \dots, 0) \times \mathbb{C}) / \mathbb{C}^*,\)

the map from C to \(K_{\mathbb{P}^5}\) satisfies \((\varphi_1, \dots, \varphi_5) \neq 0\). We modify the last section \(\rho\) by requiring \(\rho \in H^0(C, \mathcal{L}^{-5} \otimes \omega_C)\). One of the reasons to make such a modification is to have the obstruction sheaf with a cosection. Thus, this explains the setup of the \(p\)-field treatment for Gromov-Witten theory.

The quotient stack \([\mathbb{C}^5 \times \mathbb{C}/\mathbb{C}^*]\) has another GIT quotient

\((\mathbb{C}^5 \times \mathbb{C} - \mathbb{C}^5 \times \{0\}) / \mathbb{C}^*,\)

which is the orbifold \([\mathbb{C}^5 / \mathbb{Z}_5]\).

Thus, a map from a curve \(C\) to the GIT quotient can be described by

\((C, \mathcal{L}, (\varphi_1, \dots, \varphi_5) \in H^0(C, \mathcal{L}^{\otimes 5}), \rho \in H^0(C, \mathcal{L}^{-5})).\)

Again, we modify the \(\rho\) section by requiring \(\rho \in H^0(C, \mathcal{L}^{-5} \otimes \omega_C)\). Therefore we obtain

\((C, \mathcal{L}, (\varphi_1, \dots, \varphi_5) \in H^0(C, \mathcal{L}^{\otimes 5}), \rho \in H^0(C, \mathcal{L}^{-5} \otimes \omega_C)).\)

The stability condition of the GIT implies that \(\rho\) is nowhere zero, in other words, \(\mathcal{L}^{\otimes 5} \cong \omega_C\). Hence we get a 5-spin curve \((C, \mathcal{L})\), and, as a consequence, we require \(C\) to be an orbifold curve (see [AJ]). We obtain a moduli stack \(\overline{\mathfrak{M}}_g^{1/5, 5\text{-spin}}\) of curves of genus \(g\) with five \(p\)-fields \(\varphi_1, \dots, \varphi_5\). This stack is not proper. Let \(\overline{\mathfrak{M}}_g^{1/5}\) be the moduli stack of 5-spin curves of genus \(g\). This moduli stack is proper. There is a natural forgetful morphism from \(\overline{\mathfrak{M}}_g^{1/5, 5\text{-spin}}\) to \(\overline{\mathfrak{M}}_g^{1/5}\), which is just to forget the sections. There is a perfect relative obstruction theory for \(\overline{\mathfrak{M}}_g^{1/5, 5\text{-spin}}/\overline{\mathfrak{M}}_g^{1/5}\). In fact, let \(\mathcal{C}\) be the universal curve with \(\pi_C\) as the projection from \(\mathcal{C}\) to \(\overline{\mathfrak{M}}_g^{1/5, 5\text{-spin}}\), and let \(\mathcal{L}_\mathcal{C}\) be the universal line bundle. Then, the relative obstruction theory is given by

\(\mathbb{L}^\bullet_{\overline{\mathfrak{M}}_g^{1/5, 5\text{-spin}}/\overline{\mathfrak{M}}_g^{1/5}} \to R^\dagger \pi_{C,*} (\mathcal{L}_\mathcal{C}^{\otimes 5} \oplus \mathcal{L}_\mathcal{C}^{-5} \otimes \omega_{\mathcal{C}/\overline{\mathfrak{M}}_g^{1/5, 5\text{-spin}}}).\)

The obstruction sheaf is

\(Ob_{\overline{\mathfrak{M}}_g^{5/5, 5\text{-spin}}/\overline{\mathfrak{M}}_g^{1/5}} = R^1 \pi_{C,*} (\mathcal{L}_\mathcal{C}^{\otimes 5} \oplus \mathcal{L}_\mathcal{C}^{-5} \otimes \omega_{\mathcal{C}/\overline{\mathfrak{M}}_g^{1/5, 5\text{-spin}}}).\)

Exactly the same as the setup in §5.1, we obtain a cosection of the obstruction sheaf whose degeneracy locus, in this case, is the moduli stack \(\overline{\mathfrak{M}}_g^{1/5}\) of 5-spin curves, which is proper. Hence we can define invariants. It is proved in [CLL15] that these invariants are exactly the FJRW invariants defined by Fan-Jarvis-Ruan in [FJR1] and by Witten in [W].

# 5.3. Mixed-spin-p fields.

Since \(K_{\mathbb{P}^4}\) and \(\mathbb{C}^5/\mathbb{Z}_5\) are two GIT quotients of the stack \([\mathbb{C}^5 \times \mathbb{C}/\mathbb{C}^*]\), one naturally should consider the variations of the GIT quotients, which gives rise to wall crossings. However, the Artin stacky point \([0/\mathbb{C}^*]\) poses a great difficulty. One can read [FJR2] and subsequent papers related to GLSM theory. Another way to work around this difficulty is to use the master space technique. In our case, we introduce a GIT quotient

\((\mathbb{C}^5 \times \mathbb{C} \times \mathbb{P}^1 - S)/\mathbb{C}^*, \quad S := \{(x_i = 0 = u_1) \cup (p = 0 = u_2)\};\)