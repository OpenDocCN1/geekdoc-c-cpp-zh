**Remark 4.2.** The proofs of parts (i), (ii), and the last part of (iii) follow those of P. Cannarsa and C. Sinestrari [1, Thm. 3.2.1, p. 55, and Thm. 2.1.7, p. 33]. Part (iv) applies to the pre- and postcompositions with *f* under the assumptions of P. Cannarsa and C. Sinestrari [1, Thm. 2.1.12, p. 37].

# 5 ▶ Semidifferential of a Parametrized Extremum

This section deals with the important issue of the semidifferentiability of an infimum (lower envelope) or a supremum (upper envelope) that depends on a set of parameters. We have already seen the rule for the lower and upper envelopes of a finite family of functions in Theorem 3.3(ii). We now generalize it to an infinite family at the price of a few assumptions.

A problem amenable to that formulation is the optimal shape of a column formulated by J. L. Lagrange [1] in 1770 and later studied by T. Clausen [1] in 1849. It consists in finding the best profile of a vertical column to prevent buckling. It is one of the very early optimal design problems. Since Lagrange many authors have proposed solutions, but a complete theoretical and numerical solution was only given in 1992 by S. J. Cox and M. L. Overton [1] using the generalized gradient. Other problems related to columns have been revisited in a series of papers by S. J. Cox [1, 2] and S. J. Cox and C. M. McCarthy [1]. This problem can also be tackled by using the Hadamard semidifferential (see section M. C. Delfour and J.-P. Zolésio [1]). The theorems and explicit formulae given in this section can be directly applied to get the Hadamard semidifferential of the discretized version of the *Euler buckling load* which is nothing but an eigenvalue depending on the shape parameters of the column.

The specialization of this section to the semidifferential of the least and greatest eigenvalues of a parametrized symmetric matrix will be given in section 2.2 of Chapter 4.

# 5.1 Semidifferential of an Infimum with respect to a Parameter

First, we introduce a simple but important theorem that will be used to get the formula of the semidifferential of an infimum. By combining with another property such as the Lipschitz continuity of the infimum with respect to the parameters, it yields the stronger Hadamard semidifferential of the infimum.

Consider the function

$G: [0, \tau] \times X \to \overline{\mathbb{R}}$ (5.1)

for some $\tau > 0$ and some subset $X$ of $\mathbb{R}^n$. For each $t$ in $[0, \tau]$, define

$g(t) \stackrel{\text{def}}{=} \inf \{G(t, x) : x \in X\} \quad \text{and} \quad X(t) \stackrel{\text{def}}{=} \{x \in X : G(t, x) = g(t)\}$. (5.2)

The objective is to find conditions for the existence and characterization of the limit

$dg(0) \stackrel{\text{def}}{=} \lim_{\substack{\searrow \\ t \searrow 0}} \frac{g(t) - g(0)}{t}$ (5.3)

when $X(t)$ is not empty for all $t, 0 \le t \le \tau$.