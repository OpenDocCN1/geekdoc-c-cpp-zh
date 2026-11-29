some \(x \in \operatorname{int} B\). Using translations, we may assume \(y = 0\). Proposition 4.7.1 implies \(B_\delta \subset \psi(\operatorname{int} B)\). Let \(\gamma := \phi \circ [\psi^{-1} \mid B_\delta]\), and observe

\[ |x - \gamma(x)| = |\psi[\psi^{-1}(x)] - \phi[\psi^{-1}(x)]| \le \delta \]

for each \(x \in B_\delta\). Thus \(\theta : x \mapsto x - \gamma(x)\) maps \(B_\delta\) into itself. By Brouwer’s fixed point theorem [69, Chapter 4, Section 7, Theorem 5], there is \(z \in B_\delta\) such that \(\theta(z) = z\). Hence \(y = 0 = \gamma(z) = \phi[\psi^{-1}(z)]\) and \(\psi^{-1}(z) \in \operatorname{int} B\). \(\square\)

The following result was obtained by Z. Buczolich [11]. However, our proof follows that presented in [35, Section A.2.4]. If \(A \subset \mathbb{R}^n\), then a lipomorphism \(\phi : A \to \mathbb{R}^n\) has a unique continuous extension to \(\operatorname{cl} A\). This extension is again a lipomorphism, still denoted by \(\phi\).

**Theorem 4.7.3.** Let \(C \subset \mathbb{R}^n\), \(x \in \operatorname{cl} C\), and let \(\phi : C \to \mathbb{R}^n\) be a lipomorphism. If \(\Theta(C, x) = 0\) then \(\Theta[\phi(C), \phi(x)] = 0\). If \(C\) is measurable and \(\Theta(C, x) = 1\), then \(\Theta[\phi(C), \phi(x)] = 1\); in particular,

\[ \partial_x \phi(C) = \phi(\partial_x C). \]

**Proof.** If \(D = \phi(C)\), then \(\operatorname{cl} D = \phi(\operatorname{cl} C)\) and there are \(a, b \in \mathbb{R}_+\) such that

\[ a|u - v| \le |\phi(u) - \phi(v)| \le b|u - v| \]

for all \(u, v \in \operatorname{cl} C\). Choose \(x \in \operatorname{cl} C\) and let \(y = \phi(x)\). Observe that

\[ D \cap B(y, r) \subset \phi[C \cap B(x, r/a)] \]

for each \(r > 0\). Thus \(\Theta(C, x) = 0\) implies \(\Theta(D, y) = 0\), since

\[ \limsup_{r \to 0} \frac{|D \cap B(y,r)|}{|B(y,r)|} \le \left(\frac{b}{a}\right)^n \limsup_{r \to 0} \frac{|C \cap B(x, r/a)|}{|B(x, r/a)|} = 0. \]

The rest of the proof is harder. Using translations, assume \(x = y = 0\) and \(\Theta(C, 0) = 1\). In view of Proposition 1.5.2, the lipomorphism \(\phi : \operatorname{cl} D \to \operatorname{cl} D\) has a Lipschitz extension \(\tilde{\phi} : \mathbb{R}^n \to \mathbb{R}^n\). Making \(b\) larger, the inequality \(|\tilde{\phi}(u) - \tilde{\phi}(v)| \le b|u - v|\) still holds for all \(u, v \in \mathbb{R}^n\). For \(r > 0\), define

\[ \psi_r : x \mapsto r^{-1}\tilde{\phi}(rx) : \mathbb{R}^n \to \mathbb{R}^n, \]

\(C_r = r^{-1}C\), and \(D_r = r^{-1}D\). Clearly \(\psi_r(0) = 0\), \(\psi_r(C_r) = D_r\), and

\[ a|u - v| \le |\psi_r(u) - \psi_r(v)| \quad \text{for all } u, v \in \operatorname{cl} C_r, \]
\[ |\psi_r(u) - \psi_r(v)| \le b|u - v| \quad \text{for all } u, v \in \mathbb{R}^n. \qquad (*) \]

**Claim.** If \(0 < c < a\), then each sequence \(\{r_k\}\) in \(\mathbb{R}_+\) converging to zero has a subsequence \(\{s_k\}\) such that \(B_c \subset \psi_{s_k}(B_1)\) for \(k = 1, 2, \ldots\).

**Proof.** From \(\Theta(C, 0) = 1\) and \(|C \cap B_r|/|B_r| = |C_r \cap B_1|/|B_1|\), we obtain

\[ \lim_{r \to 0} \frac{|C_r \cap B_1|}{|B_1|} = 1. \]