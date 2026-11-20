# # Proof Idea for Miller-Rabin test: (with prob. of success >= 1/2 instead of >= 3/4)

Let $Z_x^* = \{a: 1 < a < x, \gcd(a,x) = 1\}$

let $S_r = \{a \in Z_x^*: a^r = \pm 1 \pmod n \dots \}$

**Lemma:** if $\exists a \in Z_x^*$ where $a^r \equiv -1 \pmod x$ Then $S_r$ is a proper subgroup of $Z_x^*$ & hence $|S_r| \le \frac{1}{2} |Z_x^*|$

**Proof Idea:** use this $a$ to show that $\exists b \in Z_x^*$ where $b \notin S_r$ & thus it's a proper subgroup. To Do this we use the Chinese remainder Theorem.