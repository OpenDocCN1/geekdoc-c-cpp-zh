| \(\psi\) | \(P_X\) |
| :--- | :--- |
| 0 | \((1-281T)^{19}(1+462T+281T^2)\) |
| 1, 53, 228, 280 | not smooth |
| 2, 106, 175, 279 | \((1-281T)^{11}(1+281T)^7(1+283T+281T^2)\) |
| 3, 122, 159, 278 | \((1-281T)^{19}(1+78T+281T^2)\) |
| 4, 69, 212, 277 | \((1-281T)^{15}(1+281T)^7(1-434T+281T^2)\) |
| 5, 16, 265, 276 | \((1-281T)^{13}(1+281T)^7(1+418T+281T^2)\) |
| 6, 37, 244, 275 | \((1-281T)^{15}(1+281T)^7(1-50T+281T^2)\) |
| 7, 90, 191, 274 | \((1-281T)^{11}(1+281T)^7(1+238T+281T^2)\) |
| 8, 138, 143, 273 | \((1-281T)^{15}(1+281T)^7(1-50T+281T^2)\) |
| 9, 85, 196, 272 | \((1-281T)^{15}(1+281T)^7(1-50T+281T^2)\) |
| 10, 32, 249, 271 | \((1-281T)^{17}(1+281T)^4\) |

TABLE 3. Examples of \(P_X\) for L\(_{4L_2}\) when \(q = 281\)

**PROPOSITION 5.1.** The primitive middle-dimensional cohomology group \(H^2_{\text{prim}}(X_{\mathbf{4}, \psi}, \mathbb{C})\) has 21 periods whose Picard-Fuchs equations are hypergeometric differential equations as follows:

+   - 3 periods are annihilated by \(D(\frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1; 1, 1 | \psi^{-4})\)
+   - 6 periods are annihilated by \(D(\frac{1}{3}, \frac{2}{3}, 1; \frac{1}{2} | \psi^{-4})\)
+   - 12 periods are annihilated by \(D(\frac{1}{2}, 1; \frac{1}{2}, \frac{1}{2} | \psi^{-4})\).

Several of the periods for the L\(_{4L_2}\) family satisfy trivial Picard-Fuchs equations. The rest are hypergeometric:

**PROPOSITION 5.2** ([DKSSVW20]). The group \(H^2_{\text{prim}}(X_{\mathbf{4}L_2, \psi}, \mathbb{C})\) has periods whose Picard-Fuchs equations are hypergeometric differential equations as follows:

+   - 3 periods are annihilated by \(D(\frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1; 1, 1 | \psi^{-4})\)
+   - 2 periods are annihilated by \(D(\frac{1}{3}, \frac{2}{3}, 1; \frac{1}{2} | \psi^4)\)
+   - 8 periods are annihilated by \(D(\frac{1}{8}, \frac{3}{8}, \frac{5}{8}, \frac{7}{8}; 0, 0; 0, \frac{1}{2}, \frac{1}{2}, \frac{3}{4} | \psi^4)\)

To organize the corresponding point-counting information, we use an incomplete \(L\)-series. Let \(S\) be the set of bad primes for \(X_\psi\), and define

(5.1) \(\quad L_S(X_{\psi, \psi}, s) = \prod_{p \in S} P_{X_{\psi, \psi}}(p^{-s})^{-1}\)

which is convergent for \(s \in \mathbb{C}\) in a right half-plane.

The main theorem of [DKSSVW20] writes \(L_S(X_{\psi, \psi}, s)\) explicitly in terms of finite field hypergeometric functions whose parameters are consistent with the Picard-Fuchs hypergeometric parameters. Such functions have been studied by many authors, under different hypotheses on the parameters; [DKSSVW20] allows for a further weakening of the hypotheses.

Recall that one may define the rising factorials used in hypergeometric functions as ratios of gamma functions. The notation analogous to the gamma function over a finite field is a Gauss sum. Let \(p\) be prime, let \(q = p^r\), and abbreviate \(q - 1\) as \(q^*\).

**DEFINITION 5.3.** Let \(\omega: \mathbb{F}_q^\times \to \mathbb{C}^\times\) be a generator of the character group on \(\mathbb{F}_q^\times\), and let \(\Theta: \mathbb{F}_q \to \mathbb{C}^\times\) be a nontrivial additive character. For \(m \in \mathbb{Z}\), we define