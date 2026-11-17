have been won, the common feature is that the winning algorithm was based on some theoretically founded idea, even if tuning with powerful heuristics and careful implementation were also required.

# 7.1.1 The setting

There are some problems whose tractability is of great importance in grammatical inference. We present these problems in the general setting where $\mathcal{L}$ is a language class, $\mathcal{G}$ is a class of representation of objects in this class and $L : \mathcal{G} \rightarrow \mathcal{L}$ is the *naming function*, i.e. $L(G)$ (with $G \in \mathcal{G}$) is the language denoted, accepted, recognised or represented by $G$.

For example, we may be considering regular languages over an alphabet $\Sigma$, and these can be represented by DFAs, NFAs or regular expressions. In this case we would talk about the class $\mathcal{REG}(\Sigma)$ represented by $\mathcal{DFA}(\Sigma), \mathcal{NFA}(\Sigma)$ or $\mathcal{REGEXP}(\Sigma)$. It should be noted that in the above setting the language class is given with reference to some set alphabet $\Sigma$.

# 7.1.2 Some decision problems that are central here

The first problem concerns the fact that given some language class $\mathcal{L}$ and some representation of objects in this class $\mathcal{G}$, the following **membership problem** is decidable:

+   Given $w \in \Sigma^*$ and $G \in \mathcal{G}$, is $w \in L(G)$?

For example, if we are working on context-free grammars, since there are parsing algorithms (for example CYK, page 80), the membership problem is, in that case, decidable.

The second problem is the equivalence problem:

+   Given $G$ and $G'$ in $\mathcal{G}$, do we have $G \equiv G'$, i.e. $L(G) = L(G')$?

Continuing with the example, it is known that the equivalence problem is undecidable for context-free grammars, whereas it is decidable in the case of finite automata, with an important difference in complexity depending on whether the automaton is deterministic or not.

When we use the term 'decision problems' we should add that we consider these under the point of view of complexity theory, not just of computability. In the above we can think of classes of languages as being the regular languages or the context-free languages, and classes of representations, in turn, as being those of context-free grammars, deterministic finite state automata or regular expressions. The situation of these two decision problems with respect to the main classes of language representations is summarised in Table 7.1.

In each case we denote by $n$ the size of the grammar, measured by the number of states in the case of automata, and measured as the length of the pattern or of the regular expression,