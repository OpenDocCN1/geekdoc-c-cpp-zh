A run of $\mathcal{A}$ on an $\omega$-string $u$ is a mapping $\rho_u : \mathbb{N} \to Q$ such that:

+   - $\rho_u(0) = q_1$ and
+   - $\rho_u(i + 1) \in \delta(\rho_u(i), u_i)$, for all $i \in \mathbb{N}$.

Note that $\rho_u$ is undefined if at some point, $\rho_u(i)$ is undefined.

# Definition 7.4.5.

An $\omega$-string $u$ is accepted by $\mathcal{A}$ if$_{def}$ there exists a state of $F$ which appears infinitely often in a run of $\mathcal{A}$ on $u$. Let $\mathbb{L}(\mathcal{A})$ be the set of all accepted $\omega$-strings by $\mathcal{A}$. We can show that an $\omega$-language $L$ is $\omega$-regular if$_{def} L = \mathbb{L}(\mathcal{A})$ for some Büchi automaton $\mathcal{A}$.

A Büchi automaton is deterministic if$_{def} |\delta(q, a)| \le 1$ for all states $q$ and letters $a$.

A DB-machine is a deterministic Büchi automaton where $F = Q$. As the automaton need not be complete, the strings that are not accepted are those that simply cannot be parsed through the automaton.

# Theorem 7.4.2

$L$ is a safe $\omega$-regular language if and only if $L$ is recognised by a DB-machine.

Let $\text{SAFE}(\Sigma)$ denote the class of all safe $\omega$-regular languages, and $\text{DB}(\Sigma)$ the class of DB-machines over the alphabet $\Sigma$. The learning problem we are interested in is that of learning DB-machines from positive and negative examples. If we are to consider that asking for infinite examples is too much, let us suppose that we want to learn from finite prefixes: a positive prefix is one that has at least one good continuation, and a negative one is a string which, whatever comes next, will not be accepted.

One can prove by building a new algorithm that safe languages are identifiable from such prefixes. But the result can be reached in a much simpler way through Theorem 7.4.1:

![](bbox=[0.2, 0.5, 0.8, 0.65])

$\zeta_\mathcal{P}(u, l) = \{(w, l) \in \Sigma^* : w \in \text{PREF}(u)\}$, and $\zeta_\text{L}$ and $\chi$ are the natural transformations. Details of the transformations are not given, but these can be reconstructed.

# 7.4.3 Even linear grammars

Even linear languages and grammars have been analysed in the context of grammatical inference in several papers.