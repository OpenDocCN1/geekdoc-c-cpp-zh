**Lemma 4.2.3.** Let $\{C_k\}$ be a sequence of subsets of $\mathbb{R}^n$ and $x \in \mathbb{R}^n$. If $\lim d(C_k \cup \{x\}) = 0$ and $\inf s(C_k \cup \{x\}) > 0$, then for each $E \subset \mathbb{R}^n$,

$$
\lim \frac{|E \cap C_k|}{|C_k|} =
\begin{cases}
0 & \text{if } x \in \operatorname{ext}_* E,\\ 1 & \text{if } x \in \operatorname{int}_* E.
\end{cases}
$$

**PROOF.** Let $d_k = d(C_k \cup \{x\})$ and $B_k = B(x, d_k)$. Observe $C_k \subset B_k$ and $\inf(|C_k|/|B_k|) \ge \inf s(C_k \cup \{x\})/\alpha(n) > 0$. If $x \in \operatorname{ext}_* E$, then

$$
0 = \lim \frac{|E \cap B_k|}{|B_k|} \ge \limsup \left( \frac{|E \cap C_k|}{|C_k|} - \frac{|C_k|}{|B_k|} \right)
\ge \limsup \frac{|E \cap C_k|}{|C_k|} \inf \frac{|C_k|}{|B_k|} \ge 0
$$

and hence $\lim(|E \cap C_k|/|C_k|) = 0$. If $x$ belongs to $\operatorname{int}_* E = \operatorname{ext}_* (\mathbb{R}^n - E)$, then by the first part of the proof,

$$
0 = \lim \frac{|(\mathbb{R}^n - E) \cap C_k|}{|C_k|} \ge \limsup \frac{|C_k| - |E \cap C_k|}{|C_k|}
= 1 - \liminf \frac{|E \cap C_k|}{|C_k|} \ge 0. \qquad \square
$$

**Proposition 4.2.4.** If $A, B \subset \mathbb{R}^n$, then $\operatorname{cl}_* A \cap \operatorname{int}_* B \subset \operatorname{cl}_*(A \cap B)$.

**PROOF.** Choose $x \in \operatorname{cl}_* A \cap \operatorname{int}_* B$. There is a sequence $\{r_k\}$ in $\mathbb{R}_+$ such that $\lim r_k = 0$ and

$$
\lim \frac{|A \cap B(x, r_k)|}{|B(x, r_k)|} = a > 0.
$$

Let $B_k := B(x, r_k)$, and observe that

$$
s[(A \cap B_k) \cup \{x\}] \ge \frac{|A \cap B_k|}{(2r_k)^n} = \frac{\alpha(n)}{2^n} \cdot \frac{|A \cap B_k|}{|B_k|} > \frac{\alpha(n)}{2^n} \cdot \frac{a}{2}
$$

for all sufficiently large $k$. Applying Lemma 4.2.3, we obtain

$$
\lim \frac{|(A \cap B) \cap B_k|}{|B_k|} = \lim \frac{|B \cap (A \cap B_k)|}{|A \cap B_k|} \cdot \lim \frac{|A \cap B_k|}{|B_k|} = a.
$$

Consequently $x \in \operatorname{cl}_*(A \cap B)$. $\square$

**Corollary 4.2.5.** If $A$ and $B$ are measurable sets, then

$$
\partial_*(A \cap B) \supset (\partial_* A \cap \operatorname{int}_* B) \cup (\operatorname{int}_* A \cap \partial_* B)
$$

and

$$
\partial_*(A \cap B) \subset (\partial_* A \cap \operatorname{int}_* B) \cup (\operatorname{int}_* A \cap \partial_* B) \cup (\partial_* A \cap \partial_* B).
$$