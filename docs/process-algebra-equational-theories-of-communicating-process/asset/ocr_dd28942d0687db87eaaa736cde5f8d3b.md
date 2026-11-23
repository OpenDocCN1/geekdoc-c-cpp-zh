# **Example 2.3.10 (Models)** Consider again the equational theory $T_1$ of Example 2.2.5, the algebra $\mathbf{N} = (\mathbf{N}, +, \times, \mathit{succ}, 0)$ of natural numbers, and the interpretations $t_1$ and $t_2$ given in Example 2.3.5. It is not difficult to verify that $\mathbf{N}$ is a model of $T_1$ under interpretation $t_1$. However, it is not a model of $T_1$ under interpretation $t_2$. Example 2.3.7 shows that Axiom PA1 is not valid under $t_2$.

An equational theory usually has many models.

# **Example 2.3.11 (Models)** Consider the following variant of the algebra of the Booleans of Example 2.3.2: $\mathbf{B}_1 = (\mathbf{B}, \wedge, \oplus, \neg, \mathit{false})$ where $\mathbf{B}$, $\mathit{false}$, $\neg$, and $\wedge$ are as in Example 2.3.2 and $\oplus$ is the binary *exclusive or* on Booleans. The exclusive or of two Boolean values evaluates to *true* if and only if precisely one of the two values equals *true*; that is, for $b_1, b_2 \in \mathbf{B}$, $b_1 \oplus b_2 = \neg(b_1 \wedge b_2) \wedge \neg(\neg b_1 \wedge \neg b_2)$. Algebra $\mathbf{B}_1$ is a model of equational theory $T_1$ of Example 2.2.5 under the following interpretation:

+   - 0 |-> false .
+   - s |-> ...
+   - a |-> ... : and
+   - m |-> ...

In order to prove that $\mathbf{B}_1$ is a model of $T_1$, it is necessary to show that Axioms PA1 through PA4 are valid in $\mathbf{B}_1$ under the above interpretation. Possible techniques are truth tables or Boolean algebra. The proof is left as Exercise 2.3.1.

It is also possible to obtain models of a theory by extending existing models. Adding elements to the domain of a model of a theory results in another model of the theory. This occurs, for example, in the context of extensions of an equational theory, as introduced in Definition 2.2.14 (Extension). The following corollary follows immediately from Definitions 2.2.14 and 2.3.8 (Model).

# **Corollary 2.3.12 (Extension)** Let $T_1$ and $T_2$ be two equational theories such that $T_2$ is an extension of $T_1$. Any model $\mathbb{A}$ of $T_2$ is also a model of $T_1$, i.e., $\mathbb{A} \models T_2$ implies $\mathbb{A} \models T_1$.

Among all the models of an equational theory $T = (\Sigma, E)$, there is one special model, called the *initial algebra*, that validates precisely all equations of closed terms that are derivable from $E$. The initial algebra of an equational theory is an example of a so-called *quotient algebra*. To define the notion of a quotient algebra, some auxiliary definitions are needed.