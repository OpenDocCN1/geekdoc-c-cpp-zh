# 4.1.2 Deterministic finite automata

A **deterministic finite automaton** (DFA) is an NFA in which the two non-deterministic liberties have been eliminated: there is only one initial state and, in each state, reading a symbol brings us to a unique state. Therefore \(\forall q \in Q, a \in \Sigma . |\delta_N(q, a)| \le 1\).

The above definition also excludes the use of \(\lambda\)-transitions.

This makes the set notation for the result of the transitions cumbersome, so we will denote transitions in a slightly different manner:

**Definition 4.1.5** (DFA) A **deterministic finite automaton** (DFA) is a sextuple \(\mathcal{A} = (\Sigma, Q, q_I, F_A, \mathbb{F}, \delta)\) where \(\Sigma\) is an alphabet, \(Q\) is a finite set of states, \(q_I \in Q\) is the initial state, \(\delta : Q \times \Sigma \rightarrow Q\) is a transition function, and \(\mathbb{F}_A \subseteq Q\) and \(\mathbb{F}_R \subseteq Q\) are sets of marked states, called the final accepting and rejecting states (respectively).

It is usual to recursively extend \(\delta\) to \(Q \times \Sigma^* \rightarrow Q : \delta(q, \lambda) = q\) and \(\delta(q, a.w) = \delta(\delta(q, a), w)\) for all \(q \in Q, a \in \Sigma, w \in \Sigma^*\). Let \(\mathbb{L}_{\mathbb{F}_A}(\mathcal{A})\) denote the language recognised by automaton \(\mathcal{A}\):

\(\mathbb{L}_{\mathbb{F}_A}(\mathcal{A}) = \{w \in \Sigma^* \mid \delta(q_I, w) \in \mathbb{F}_A\}\).

In the same way:

\(\mathbb{L}_{\mathbb{F}_R}(\mathcal{A}) = \{w \in \Sigma^* \mid \delta(q_I, w) \in \mathbb{F}_R\}\).

We will usually denote by L(A) the language \(\mathbb{L}_{\mathbb{F}_A}(\mathcal{A})\) and in a general way denote by \(\mathbb{L}\) the *naming* function, i.e. the function associating with a finite automaton the language it recognises.

**Definition 4.1.6** A language is *regular* if_def it is recognised by a DFA.

It is well-known result that DFA and NFA have an identical expressive power: any language recognised by an NFA can also be recognised by a DFA. The result is constructive: a determinisation algorithm exists, but the resulting DFA can be much larger than the equivalent NFA.

**Definition 4.1.7** We denote by \(\mathcal{DFA}(\Sigma)\) the class of all DFAs over the alphabet \(\Sigma\) and by \(\mathcal{NFA}(\Sigma)\) the class of all NFAs over the alphabet \(\Sigma\). \(\mathcal{REG}(\Sigma)\) is the family of all regular languages over the alphabet \(\Sigma\).

There are alternative ways of defining regular languages: regular expressions, regular grammars or systems. Because of the interest in certain fields in manipulating regular expressions (for instance X-paths and *grep* expressions) it may be of interest to learn and manipulate these in a grammatical inference setting.

**Definition 4.1.8** Given a DFA \(\mathcal{A} = (\Sigma, Q, q_I, \mathbb{F}_A, \mathbb{F}_R, \delta)\) and a state \(q\) in \(Q\), we call *marker* for \(q\) the shortest string (for the lex-length order) that reaches state \(q\): \(\text{marker}(q) = \min_{\le_{lex-length}} \{w \in \Sigma^* : \delta(q_I, w) = q\}\).

Markers will allow us to index the states not by numbers, but by strings.