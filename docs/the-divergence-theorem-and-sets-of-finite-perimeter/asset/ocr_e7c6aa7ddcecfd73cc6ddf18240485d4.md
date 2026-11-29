A sequence $\{r_k\}$ in $\mathbb{R}_+$ converging to zero has a subsequence $\{s_k\}$ such that

$$\frac{|C_{s_k} \cap B_1|}{|B_1|} > 1 - 2^{-k} \tag{**}$$

for $k = 1,2,\ldots$ . In view of $(**)$, Ascoli's theorem [61, Chapter 9, Section 8] shows that $\{\psi_{s_k}\}$ has a subsequence, still denoted by $\{\psi_{s_k}\}$, converging uniformly on $B_1$ to a map $\psi : B_1 \to \mathbb{R}^n$ that satisfies

$$\psi(0)=0 \quad \text{and} \quad |\psi(u)-\psi(v)| \le b|u-v| \tag{\dagger}$$

for all $u,v \in B_1$. Letting $E_j := \bigcap_{k=j}^{\infty} (C_{s_k} \cap B_1)$ and $E := \bigcup_{j=1}^{\infty} E_j$, we deduce from $(*)$ that $a|u-v| \le |\psi_{s_k}(u)-\psi_{s_k}(v)|$ whenever $u,v \in E_j$ and $k \ge j$. Since $\{E_j\}$ is an increasing sequence,

$$a|u-v| \le |\psi(u)-\psi(v)| \tag{\dagger\dagger}$$

for all $u,v \in E$. Observe

$$B_1 - E = \bigcap_{j=1}^{\infty} (B_1 - E_j) = \bigcap_{j=1}^{\infty} \bigcup_{k=j}^{\infty} (B_1 - C_{s_k}).$$

The measurability of $C$ and $(**)$ imply $|B_1 - C_{s_k}| \le 2^{-k}|B_1|$, and so

$$|B_1 - E| \le |B_1 - E_j| \le 2^{-j+1}|B_1|$$

for $j = 1,2,\ldots$ . Consequently $|B_1 - E| = 0$; in particular $E$ is a dense subset of $B_1$. Inequalities $(\dagger)$ and $(\dagger\dagger)$ together with the continuity of $\psi$ show that $\psi : B_1 \to \mathbb{R}^n$ is a lipsomorphism. By Proposition 4.7.1, the set $\psi(U_1)$ is open and $\partial\psi(U_1) = \psi(\partial U_1)$. As $0 \in \psi(U_1)$ and $a = |a| \ge 0 \ge |\psi(z) - 0|$ for each $z \in \partial B_1$, we see that $B_c \subset U_a \subset \psi(U_1)$. Since $\lim \psi_{s_k} = \psi$ uniformly in $B_1$, passing to a subsequence, still denoted by $\{\psi_{s_k}\}$, we obtain

$$\sup_{z\in B_1} |\psi_{s_k}(z)-\psi(z)| < \operatorname{dist}(B_c, \psi(\partial B_1))$$

for $k = 1,2,\ldots$ . The claim follows from Proposition 4.7.2.

Returning to the main proof, select $0 < c < a$ and a sequence $\{r_k\}$ in $\mathbb{R}_+$ converging to zero. Find a subsequence $\{s_k\}$ of $\{r_k\}$ according to the claim. As $B_c$ is contained in each $\psi_{s_k}(B_1) = s_k^{-1} \tilde{\phi}(s_k B_1)$, there are inclusions

$$B_{cs_k} \subset \tilde{\phi}(B_{s_k}) \subset \tilde{\phi}(B_{s_k}-C) \cup \tilde{\phi}(C) = \tilde{\phi}(B_{s_k}-C) \cup D.$$

Hence $B_{cs_k} \subset \tilde{\phi}(B_{s_k}-C) \cup (D \cap B_{cs_k})$, and consequently

$$1 \le \frac{|\tilde{\phi}(B_{s_k}-C)|}{|B_{cs_k}|} + \frac{|D \cap B_{cs_k}|}{|B_{cs_k}|}$$