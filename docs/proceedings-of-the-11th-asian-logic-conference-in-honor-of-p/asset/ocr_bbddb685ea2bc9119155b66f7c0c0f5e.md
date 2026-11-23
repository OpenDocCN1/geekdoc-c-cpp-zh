Proposition 3.1: Let $R \subseteq \Sigma^*$ be a regular language. If $\Sigma$ has at least two members then

$$d_{dfa}(R) \le \frac{|\Sigma|^{d_{run}(R)} - 1}{|\Sigma| - 1};$$

otherwise $d_{dfa}(R) = d_{run}(R)$.

Proof: Recall that $A_R$ is the minimal deterministic finite automaton recognising $R$. One can look at the finite tree $T$ of all runs of $A_R$ in which no state is visited twice. The height of this tree $T$ is at most $d_{run}(R) - 1$. Furthermore, every state of $A_R$ occurs in this tree $T$ as it can be reached by a repetition-free run. In the case that $\Sigma$ has exactly one element, $T$ has $d_{run}(R)$ members and $d_{dfa}(R) = d_{run}(R)$. In the case that $\Sigma$ has at least two members, the formula

$$d_{dfa}(R) \le |T| \le |\Sigma|^0 + |\Sigma|^1 + \dots + |\Sigma|^{d_{run}(R)-1} = \frac{|\Sigma|^{d_{run}(R)} - 1}{|\Sigma| - 1}$$

provides an upper bound on the number of members of $T$ and thus on the value $d_{dfa}(R)$.

Remark 3.2: The exponential bound in the case of the alphabet $\Sigma$ having at least two symbols looks large, but the gap cannot be made much smaller.

The proof of this fact and later results uses the notation of the derivative: $L[x] = \{y : xy \in L\}$ is called the *derivative* of $L$ at $x$. Note that $d_{dfa}(L)$ coincides with the number of distinct derivatives of $L$.

The exponential bound is now witnessed by the example family $L_0, L_1, L_2, \dots$ where $L_n = \{xx : x \in \Sigma^n\}$. Then $d_{run}(L_n) = 2n + 2$ while $d_{dfa}(L_n) \ge |\Sigma|^n$, as for every $x \in \Sigma^n$ the derivative $L_n[x] = \{x\}$ is encoding $x$.

The following connections hold between the size based on automatic families and these two measures.

Theorem 3.3: For every automatic family $\mathcal{L}$ there is a constant $c$ such that $d_{dfa}(R) \le d_L(R) \cdot c + 1$ for all $R \in \mathcal{L}$.

Proof: Let $\Sigma$ be the alphabet satisfying $\mathcal{L} \subseteq \Sigma^*$ for all $R \in \mathcal{L}$ and let $A$ be the automaton recognising the automatic class. That is, there is a regular set $I$ of indices such that $\mathcal{L} = \{L_i : i \in I\}$ and a deterministic finite automaton $A$ which accepts $conv(i, x)$ iff $i \in I$ and $x \in L_i$. Let $c$ be the number of states of $A$. Let $n$ be the length of the index $i$ of some $L_i$. Now one constructs an automaton $Comb(A, i)$ which recognises the language $L_i$ and which has at most $n \cdot c + 1$ states. $Comb(A, i)$ is constructed as follows.