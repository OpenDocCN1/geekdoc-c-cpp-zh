Kloosterman showed in [Klo18] that one can extend Theorem 4.1 to a broader class of hypersurfaces: he allows for invertible polynomials \(A\) and \(B\) that do not necessarily satisfy the Calabi-Yau condition, and permits more general one-parameter monomial deformations. The resulting common factor of \(P_{X_{A,\psi}}(T)\) and \(P_{X_{B,\psi}}(T)\) may be of larger degree than the common factor identified in Theorem 4.1.

The idea of Kloosterman's proof is to use a Fermat space \(Y_\psi\) covering both \(X_{A,\psi}\) and \(X_{B,\psi}\), rather than relying on the hypergeometric structure. This construction, which originated in [Shi86], is called a Shioda map. In mirror symmetry, it has been used to study “multiple mirror” phenomena, as in [Kel13]. Kloosterman studies Shioda maps in more generality, for deformations of invertible polynomials corresponding to hypersurfaces in weighted projective spaces, and shows that when \(Y_\psi\) is smooth, the characteristic polynomial of Frobenius acting on a certain subspace of \(H^{n-1}(Y_\psi)\) divides the characteristic polynomials of Frobenius on both \(H^{n-1}(X_{A,\psi})\) and \(H^{n-1}(X_{B,\psi})\). In the projective case, no cancellation occurs, so the result for characteristic polynomials yields a factor of the zeta function.

# 5. Point counting and hypergeometric formulas

Theorem 4.1 shows that, for invertible pencils describing hypersurfaces \(X\) in \(\mathbb{P}^n\), the piece of middle cohomology corresponding to the holomorphic form and its derivatives corresponds to a factor of \(P_X\). This raises the question of whether one can describe other factors of \(P_X\) in a similar fashion. For the families of K3 surfaces \(X_{A,\psi}\) with \(\psi \in \{F_4, F_2L_2, F_1L_3, L_2L_2, L_4\}\), this correspondence is worked out completely in [DKSSVW20].

Let us take the Dwork-Fermat quartic pencil \(F_4\) and the \(L_2L_2\) family as examples. The polynomials \(P_X\) for several different values of \(\psi\) when \(p=q=281\) are given in Table 2 and Table 3. We computed this data using code written by Edgar Costa and described in [CT14].

| \(\psi\) | \(F_4\) |
|---|---|
| 0 | \((1-281T)^{19}(1+462T+281^2T^2)\) |
| 1, 53, 228, 280 | not smooth |
| 2, 106, 175, 279 | \((1-281T)^3(1+281T)^{16}(1+238T+281^2T^2)\) |
| 3, 122, 159, 278 | \((1-281T)^{18}(1+787T+281^2T^2)\) |
| 4, 69, 212, 277 | \((1-281T)^2(1+281T)^{16}(1-434T+281^2T^2)\) |
| 5, 16, 265, 276 | \((1-281T)^{13}(1+281T)^7(1+418T+281^2T^2)\) |
| 6, 37, 244, 275 | \((1-281T)^3(1+281T)^{16}(1-50T+281^2T^2)\) |
| 7, 90, 191, 274 | \((1-281T)^2(1+281T)^{16}(1+238T+281^2T^2)\) |
| 8, 138, 143, 273 | \((1-281T)^3(1+281T)^{16}(1-50T+281^2T^2)\) |
| 9, 85, 196, 272 | \((1-281T)^3(1+281T)^{16}(1+50T+281^2T^2)\) |
| 10, 32, 249, 271 | \((1-281T)^7(1+281T)^{16}\) |

TABLE 2. Examples of \(P_X\) for \(F_4\) when \(q=281\)

One can compute a Picard-Fuchs equation for any primitive differential form, not just the holomorphic form. We obtain hypergeometric (or trivial) differential equations organized by the group of symmetries.

The Picard-Fuchs equations for the Dwork-Fermat quartic are given by the following hypergeometric equations, as described for example in [Dwo69] and [Klo07], and reviewed in [DKSSVW20].