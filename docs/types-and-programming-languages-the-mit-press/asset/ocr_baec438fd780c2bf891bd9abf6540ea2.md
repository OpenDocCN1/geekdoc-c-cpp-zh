proofs we will see throughout the book—particularly proofs by “structural induction.”

# 3.3 Induction on Terms

The explicit characterization of the set of terms $\mathcal{T}$ in Proposition 3.2.6 justifies an important principle for reasoning about its elements. If $t \in \mathcal{T}$, then one of three things must be true about $t$: (1) $t$ is a constant, or (2) $t$ has the form succ $t_1$, pred $t_1$, or iszero $t_1$ for some smaller term $t_1$, or (3) $t$ has the form if $t_1$ then $t_2$ else $t_3$ for some smaller terms $t_1$, $t_2$, and $t_3$. We can put this observation to work in two ways: we can give inductive definitions of functions over the set of terms, and we can give inductive proofs of properties of terms. For example, here is a simple inductive definition of a function mapping each term $t$ to the set of constants used in $t$.

# 3.3.1 DEFINITION: The set of constants appearing in a term t, written Consts(t), is defined as follows:

```
Consts(true) = {true}
Consts(false) = {false}
Consts(0) = {0}
Consts(succ $t_1$) = Consts($t_1$)
Consts(pred $t_1$) = Consts($t_1$)
Consts(iszero $t_1$) = Consts($t_1$)
Consts(if $t_1$ then $t_2$ else $t_3$) = Consts($t_1$) $\cup$ Consts($t_2$) $\cup$ Consts($t_3$)
```

Another property of terms that can be calculated by an inductive definition is its size.

# 3.3.2 DEFINITION: The size of a term t, written size(t), is defined as follows:

```
size(true) = 1
size(false) = 1
size(0) = 1
size(succ $t_1$) = size($t_1$) + 1
size(pred $t_1$) = size($t_1$) + 1
size(iszero $t_1$) = size($t_1$) + 1
size(if $t_1$ then $t_2$ else $t_3$) = size($t_1$) + size($t_2$) + size($t_3$) + 1
```

That is, the size of t is the number of nodes in its abstract syntax tree. Similarly, the depth of a term t, written depth(t), is defined as follows: