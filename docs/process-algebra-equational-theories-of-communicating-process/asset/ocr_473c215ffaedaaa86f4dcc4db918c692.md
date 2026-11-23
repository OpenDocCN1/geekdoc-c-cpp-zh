+   - s = x for some (normal or recursion) variable x. Then s is not completely guarded, which means this case cannot occur.

The next proposition states that any projection of any solution of a recursion variable specified by a guarded recursive specification can be rewritten into an equivalent closed (BSP + PR)(A)-term, i.e., a term without any variables. The intuition behind this result is that any guarded recursive specification can be rewritten such that the recursion variables in the right-hand sides of the equation in the specifications occur in the scope of any desirable number of nested action-prefix operators, in particular a number larger than the depth of the projection. Recall Definition 2.2.6 (Substitution). Let, for any term t over some arbitrary signature and variable x, t[x/t] denote the substitution that maps x to t and all other variables onto themselves.

# **Proposition 5.5.27 (Projections of guarded recursive specifications)**

Let E be a guarded recursive specification and X a recursion variable in V_R(E). For any natural number n, there is a closed (BSP + PR)(A)-term p, such that for any (BSP + PR)_rec(A)-term t satisfying the recursive specification of X, i.e., (BSP + PR)_rec(A) |- E[t/X], (BSP + PR)_rec(A) |- pi_n(t) = p.

# **Proof**

Assume without loss of generality that recursive specification E is completely guarded.

Let X = t_X be the recursive equation defining X in E. Since E is guarded, based on Propositions 5.5.26 (HNF property) and 5.5.25 (Head normal forms), it follows that

```
(BSP + PR)_rec(A) |- t = t_X[t/X] = sum_{i<m} a_i.t_i[t/X](+1),
```

for some natural number m in N and actions and terms t_i for any i < m. It follows immediately that

```
(BSP + PR)_rec(A) |- pi_n(t) = pi_n(t) = sum_{i<m} a_i.pi_i[t/X](+1),
```

for any natural number n in N.

Therefore, in the remainder, a slightly more general property is proven, namely that, for any natural number n, and any head normal form sum_{i<l} b_i.s_i(+1) with l in N, and for any i < l, actions b_i and (BSP + PR)_rec(A)-terms s_i, such that the s_i contain only recursion variables in V_R(E), there is a closed (BSP + PR)(A)-term q, such that

```
(BSP + PR)_rec(A) |- pi_n(sum_{i<l} b_i.s_i[t/X](+1)) = q.
```