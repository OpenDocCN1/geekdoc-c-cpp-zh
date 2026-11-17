**Definition 11.1.1** A regular language $L$ is a *k-testable language* if$_{def}$ given every pair of strings $lw$ and $l'w$ in $\Sigma^*$ such that $l, l', w \in \Sigma^*$, $|w| \ge k$, the following holds: $lw \in L \Longleftrightarrow l'w \in L$.

It should be noted that for strings of length less than $k$ nothing is said. But then for a fixed $k$ there are only a finite number of such strings.

# 11.1.1 Definition of k-testable machine

To recognise $k$-testable languages, as introduced in Definition 11.1.1 above, we need special machines:

**Definition 11.1.2** Given $k > 0$, a *k-testable machine* ($k - \mathcal{TSS}$) is a 5-tuple $Z_k = (\Sigma, I, F, T, C)$ with:

+   * $\Sigma$ a finite alphabet,
+   * $I, F \subseteq \Sigma^{k-1}$ (prefixes of length $k-1$ and suffixes (or finals) of length $k-1$),
+   * $C \subseteq \Sigma^{<k}$ (short strings),
+   * $T \subseteq \Sigma^k$ (allowed segments).

**Definition 11.1.3** Given a $k$-testable machine, the $k$-testable language recognised by $Z_k = (\Sigma, I, F, T, C)$ is $L(Z_k) = (I \Sigma^* \cap \Sigma^* F - \Sigma^* (\Sigma^k - T) \Sigma^*) \cup C$.

In words, this means that the only admissible strings are those either corresponding exactly to strings in $C$, or those whose prefix of length $k-1$ is in $I$, whose suffix of length $k-1$ is in $F$, and where all substrings of length $k$ belong to $T$. In other words there are two types of strings: those of length less that $k$ and defined exactly as in $C$ and those longer than $k$ for which $\Sigma^k - T$ defines the prohibited segments. The key idea is to use as a parser a window of size $k$ to reject the strings that at some moment do not comply with these conditions.

**Definition 11.1.4** $k - \mathcal{TSS}_G(\Sigma)$ is the class of all $k$-testable machines over alphabet $\Sigma$. $k - \mathcal{TSS}_L(\Sigma) = \{L \subseteq \Sigma^* : L 	ext{ is } k - \mathcal{TSS}\}$.

Given a $k - \mathcal{TSS}$ machine, a DFA recognising the language generated is constructed by Algorithm 11.1. The algorithm just converts the prefixes of the sets $I$ and $C$ into strings and makes final the states corresponding to the elements of $F$. More interesting is the way set $T$ is used: this set contains strings of length $k$, whereas the states in the DFA correspond to strings of length (at most) $k - 1$. So the algorithm makes two states out of each string $u$ in $T$: one is $u(1)^{|u|-1}$ and the other is $u - u(|u|)^{-1}$. A transition labelled by $u(|u|)^{-1}$ links these two states.

**Example 11.1.1** The automaton from Figure 11.1 recognises the language $a + aa^*b(ab)^*$. The language is clearly $3 - \mathcal{TSS}$ but is not $2 - \mathcal{TSS}$: with a window of size only two, we would not be able to avoid substring $bb$. The meaning of state $q_{ab}$ is no