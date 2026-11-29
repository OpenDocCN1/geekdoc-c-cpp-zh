Case: T = X and X \notin FV(S)

Similar.

Case: S = S1 -> S2 and T = T1 -> T2

Straightforward. Just note that \(\delta\) is a unifier of \(\{S_1 \to S_2 = T_1 \to T_2\} \cup C'\) iff it is a unifier of \(C' \cup \{S_1 = T_1, S_2 = T_2\}\).

If none of the above cases apply to S and T, then unify(C) fails. But this can happen in only two ways: either S is Nat and T is an arrow type (or vice versa), or else S = X and X = T (or vice versa). The first case obviously contradicts the assumption that C is unifiable. To see that the second does too, recall that, by assumption, \(\delta S = \delta T\); if X occurred in T, then \(\delta T\) would always be strictly larger than \(\delta S\). Thus, if unify(C) fails, then C is not unifiable, contradicting our assumption that \(\delta\) is a unifier for C; so this case cannot occur. \(\square\)

# 22.4.6 EXERCISE [RECOMMENDED, ****]: Implement the unification algorithm. \(\square\)

# ## 22.5 Principal Types

We remarked above that if there is *some* way to instantiate the type variables in a term so that it becomes typable, then there is a *most general* or *principal* way of doing so. We now formalize this observation.

# 22.5.1 DEFINITION: A *principal solution* for \((\Gamma, \tau, S, C)\) is a solution \((\sigma, T, S)\) such that, whenever \((\sigma', T')\) is also a solution for \((\Gamma, T, S, C)\), we have \(\sigma \sqsubseteq \sigma'\). When \((\sigma, T)\) is a principal solution, we call T a *principal type* of \(\tau\) under \(\Gamma\).\(^3\) \(\square\)

# 22.5.2 EXERCISE [* +-]: Find a principal type for \(\lambda X:X. \lambda Y:Y. \lambda Z:Z. (x Z) (y Z)\). \(\square\)

# 22.5.3 THEOREM [PRINCIPAL TYPES]: If \((\Gamma, T, S, C)\) has any solution, then it has a principal one. The unification algorithm in Figure 22-2 can be used to determine whether \((\Gamma, T, S, C)\) has a solution and, if so, to calculate a principal one. \(\square\)

Proof: By the definition of a solution for \((\Gamma, T, S, C)\) and the properties of unification. \(\square\)

# 22.5.4 COROLLARY: It is decidable whether \((\Gamma, \tau)\) has a solution. \(\square\)

Proof: By Corollary 22.3.8 and Theorem 22.5.3. \(\square\)