Prove that $V$ is a vector space with these defined operations.

13. This exercise will shed some light as to how our non-classical vector space was formulated.

+   a. Let $(V, +, \cdot)$ be a vector space and $f : V \longrightarrow V$ be a bijection (i.e. $f$ is one-to-one and maps onto $V$). Define the following two new operations $\oplus$ and $\odot$:

For $u, v \in V, u \oplus v = f^{-1}(f(u) + f(v))$.

For $a \in \mathbb{R}$ and $v \in V, a \odot v = f^{-1}(a \cdot f(v))$.

Show that $(V, \oplus, \odot)$ forms a vector space.

+   b. Referring to part a, find the bijection $f$ which yields our non-classical vector space in the section.

# 3.2 SUBSPACE

Every algebraic structure has a notion of a sub-algebraic structure and vector spaces are no exception.

Definition 3.2 A non-empty subset $U$ of a vector space $V$ is a subspace if $U$ together with the operations defined for $V$ is a vector space in its own right.

Before giving any examples we first prove a fact that will make it easier to verify whether or not a given subset of a vector space is a subspace. It states that one doesn't need to check all nine properties of a vector space to ensure that $U$ is a subspace, but rather only one of the properties. This is certainly a time saver.

Lemma 3.1 A non-empty subset $U$ of a vector space $V$ is a subspace iff $U$ satisfies Property 0 of a vector space, namely

+   a. If $u_1, u_2 \in U$, then $u_1 + u_2 \in U$. (Closure under Addition)

+   b. If $a \in \mathbb{R}$ and $u \in U$, then $au \in U$. (Closure under Scalar Multiplication)

Proof 3.5 One direction of the “if” is immediate (assuming $U$ is a subspace). Now assume that $U$ satisfies Property 0. We need to show Properties 1 through 8 hold as well, and so we will be done.

First note that Properties 1, 2, 5-8 are what we call inherited from the vector space $V$. For instance, since all the vectors in $V$ commute (Property 1) certainly the vectors in the subset $U$ also commute.

To prove Property 4, let $u \in U$. We need to show that $u$ has an additive inverse also in $U$. In $V$ we know $-u$ exists. But since $U$ satisfies Property 0, $-u = (-1)u \in U$.

To prove Property 3, we know there is a $0$ in $V$. We show this same $0$ is in $U$ as well. Take any $u \in U$ (here we use the fact that $U$ is non-empty). From what we just proved we know there exists $-u \in U$. Now by Property 0, $0 = u + (-u) \in U$.