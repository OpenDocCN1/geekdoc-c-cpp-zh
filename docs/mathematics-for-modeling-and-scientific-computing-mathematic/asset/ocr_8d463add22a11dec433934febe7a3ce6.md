LEMMA 2.12.– We have \(\mathscr{X} = L^2(]0, L[)\). Moreover, there exists two constants \(\underline{c}, \overline{c} > 0\), such that the equivalence of norms

\(\underline{c}\|p\|_{L^2} \le \|p\|_{\mathscr{X}} := \|p\|_{H^{-1}} + \|\frac{dp}{dx}\|_{H^{-1}} \le \overline{c}\|p\|_{L^2}\)

is satisfied for all \(p \in L^2(]0, L[)\).

PROOF.– Lemma 2.11 ensures the inclusion \(L^2(]0, L[) \subset \mathscr{X}\) since it is clear that \(L^2(]0, L[) \subset H^{-1}(]0, L[)\). In particular, note that \(\|p\|_{\mathscr{X}} \le 2\|p\|_{L^2}\). The difficulty is in proving the inverse inclusion. Let \(\psi \in C_c^\infty(]0, L[)\). We fix a \(C^\infty\) function \(\theta\) on \(]0, L[\), such that

+   0 \le \theta(x) \le 1, \quad \text{for } x \in ]0, L[,
+   \theta(x) = 1, \quad \text{for } x \in [3L/4, L],
+   \theta(x) = 0, \quad \text{for } x \in ]0, L/4].

![](bbox=[0.25, 0.42, 0.75, 0.7])

Figure 2.39. Function \(x \mapsto \theta(x)\)

Finally, we set

\(\varphi(x) = \int_0^x \psi(y) \, dy - \theta(x) \int_0^L \psi(y) \, dy.\)