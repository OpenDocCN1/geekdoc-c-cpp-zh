# Definition 2.4.4 (Reduction relation)

Let \((\Sigma, R)\) be a term rewriting system. The reduction relation \(\rightarrow^*\) on \(\Sigma\)-terms is the reflexive and transitive closure of the one-step reduction relation; that is, \(\rightarrow^*\) is the smallest relation that satisfies:

+   (i) \(\rightarrow \subseteq \rightarrow^*\),
+   (ii) \(\rightarrow^*\) is reflexive, and
+   (iii) \(\rightarrow^*\) is transitive.

Note that the reduction relation of Definition 2.4.4 is very similar to derivability as defined in Definition 2.2.8. The only difference is that derivability is symmetric whereas reduction is not. This means that an equational theory can be interpreted as a term rewriting system by giving direction to the essentially undirected equations of the theory.

# Definition 2.4.5 (Normal form)

Let \(\Sigma\) be a signature and let \(t\) be a \(\Sigma\)-term. Term \(t\) is a normal form with respect to term rewriting system \((\Sigma, R)\) if and only if there is no \(\Sigma\)-term \(s\) such that \(t \rightarrow s\). Alternatively, such a term is said to be in *normal form*.

Term \(t\) has a normal form if and only if there is a normal form \(s\) such that \(t \rightarrow^* s\).

The goal of a term rewriting system is often to rewrite some term to obtain a result that is as simple as possible. Thus, it is a desirable property of such a term rewriting system that every term has a, preferably unique, normal form. The term rewriting system *TRS*<sub>1</sub> just presented has this property.

# Definition 2.4.6 (Strong normalization)

A term rewriting system \((\Sigma, R)\) is *strongly normalizing* if and only if no \(\Sigma\)-term \(t\) allows an infinite sequence of reductions \(t \rightarrow t_1 \rightarrow t_2 \rightarrow \cdots\) (with \(t_1, t_2, \dots \in T(\Sigma)\)).

# Definition 2.4.7 (Confluence)

A term rewriting system \((\Sigma, R)\) is *confluent* if and only if, for all \(\Sigma\)-terms \(t_1, t_2\), and \(t_3\), if \(t_1 \rightarrow t_2\) and \(t_1 \rightarrow t_3\), then there exists a \(\Sigma\)-term \(t_4\) such that \(t_2 \rightarrow t_4\) and \(t_3 \rightarrow t_4\).

The following theorem is a standard result in the theory of term rewriting systems, see e.g., (Klop, 1987).

# Theorem 2.4.8 (Unique normal forms)

Let \(T = (\Sigma, R)\) be a term rewriting system. If \(T\) is strongly normalizing and confluent, then every term has a unique normal form.

A given term rewriting system can be turned into an equational theory by replacing every \(\rightarrow\) symbol in its set of rewrite rules by the \(=\) symbol. If the