+   5.1. The number of models 156
+   5.2. Atomic theories 156
+   5.3. $\mathcal{L}_{\omega_1, \omega}$ 156
+   6. Stability, Type-Completeness and Type-Admissibility 157
+   References 157

# 1. Introduction

This paper stands on its own four feet$^1$ but also serves as an introduction to the arguments of its sequel [5], where longer sentences, larger models and more complex countable approximations are studied. The proof of the **Main Result** below was inspired by the work of Barwise [1] and his students on admissible sets and their application to model theory [4]. Jensen's proof [2] of the gap-2 conjecture in $L$ plays a part, behind the scenes in this paper, but on stage in its sequel [5].

Let $\mathcal{L}$ be a countable first order language. Recall that $\mathcal{L}_{\infty, \omega}$ is an extension of first order logic that allows arbitrary conjunctions and disjunctions of formulas subject to the restriction that a formula can contain only finitely many free variables. On the other hand a formula may mention arbitrarily many individual constants.

Recall that a set $A$ is $\mathbf{\Sigma_1}$ **admissible** iff $A$ is transitive, closed under pairing and unary unions, and satisfies $\Delta_0$ separation and $\Delta_0$ collection (or bounding); $\Sigma_1$ admissibility implies $\Sigma_1$ separation and $\Sigma_1$ collection.

**From now on assume** $A$ is a $\Sigma_1$ admissible set such that $\mathcal{L} \in A$ and the cardinality of $A$ is $\omega_1$.

(Note: the uncountability of $A$ does not imply $\omega_1 \in A$.) For any $Z \subseteq A$, define

```
$A[Z] = \cup \{ L(\alpha, tc(\{a\}); Z) \mid a \in A \},$ (1.1)
```

where $\alpha$ is the least ordinal not in $A$, and $L(\alpha, tc(\{a\}); Z)$ is the result of iterating first order definability, with $x \in Z$ as an additional $\Delta_0$ formula, through the ordinals less than $\alpha$, and with $tc(\{a\})$ as the starting set ($tc$ is transitive closure). The structure $< A[Z], Z >$ is said to be $\mathbf{\Sigma_1}$ **admissible** iff $A[Z]$ is $\Sigma_1$ admissible with $x \in Z$ as an additional $\Delta_0$ formula. Define $\mathcal{L}_{A, \omega}$ to be the restriction of $\mathcal{L}_{\infty, \omega}$ to formulas with standard codes in $A$.