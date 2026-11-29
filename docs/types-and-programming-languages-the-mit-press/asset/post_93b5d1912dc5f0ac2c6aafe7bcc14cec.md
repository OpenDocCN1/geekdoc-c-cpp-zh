
we can apply the induction hypothesis to the first recursive call by instantiating the universally quantified X with X1. This yields support(A1) ⊆ A1 ∪ X1 = A1 ∪ {x2} ∪ X0. Now, we can apply the induction hypothesis to the second recursive call by instantiating the universally quantified X with X0 to obtain the desired result: support(A2) ⊆ A2 ∪ X0. □

### 21.6.6 THEOREM:

- 1. If gfpF↓(∅, x) = A', then x ∈ vF.

- 2. If gfpF↓(∅, x) = fail, then x ∉ vF.

Proof: For part (1), observe that, by Lemma 21.6.5(1), x ∈ A'. Instantiating part (2) of the lemma with X = ∅, we obtain support(A') ⊆ A'—that is, A' is F-consistent by Lemma 21.5.7, and so A' ∈ vF by coinduction. For part (2), we argue (by an easy induction on the depth of a run of the gfpF↓ algorithm, using Lemma 21.5.8) that if, for some A, we have gfpF↓(A, x) = fail, then x ∉ vF. □

Since all of the algorithms in this section examine the reachable set, a sufficient termination condition for all of them is the same as that of the original gfp algorithm: they terminate on all inputs when F is finite state.

## 21.7 Regular Trees

At this point, we have developed generic algorithms for checking membership in a set defined as the greatest fixed point of a generating function F, assuming that F is invertible and finite state; separately, we have shown how to define subtyping between infinite trees as the greatest fixed point of a particular generating function S. The obvious next step is to instantiate one of our algorithms with S. Of course, this concrete algorithm will not terminate on all inputs, since in general the set of states reachable from a given pair of infinite types can be infinite. But, as we shall see in this section, if we restrict ourselves to infinite types of a certain well-behaved form, so-called regular types, then the sets of reachable states will be guaranteed to remain finite and the subtype checking algorithm will always terminate.

### 21.7.1 DEFINITION:

A tree type S is a subtree of a tree type T if S = λσ. T(π, σ) for some π—that is, if the function S from paths to symbols can be obtained from the function T by adding some constant prefix π to the argument paths we give to T; the prefix π corresponds to the path from the root of T to the root of S. We write subtrees(T) for the set of all subtrees of T. □

### 21.7.2 DEFINITION:

A tree type T ∈ T is regular if subtrees(T) is finite—i.e., if T has finitely many distinct subtrees. The set of regular tree types is written Tr. □

### 21.7.3 EXAMPLES:

- 1. Every finite tree type is regular; the number of distinct subtrees is at most the number of nodes. The number of distinct subtrees of a tree type can be strictly less than the number of nodes. For example, T = Top→(Top×Top) has five nodes but only three distinct subtrees (T itself, Top×Top, and Top).

- 2. Some infinite tree types are regular. For example, the tree

  T = Top × (Top × (Top × ...))

  has just two distinct subtrees (T itself and Top).

- 3. The tree type

  T = B × (A × (B × (A × (B × (A × (A × (A × (B × ...

  where pairs of consecutive Bs are separated by increasingly many As, is not regular. Because T is irregular, the set reachable$_s$(T,T) containing all the subtyping pairs needed to justify the statement T<:T is infinite.

### 21.7.4 PROPOSITION:

The restriction $S_r$ of the generating function $S$ to regular tree types is finite state.

Proof: We need to show that for any pair (S,T) of regular tree types, the set reachable$_s$(S, T) is finite. Observe that reachable$_s$(S, T) $\subseteq$ subtrees(S) $\times$ subtrees(T); the latter is finite, since both subtrees(S) and subtrees(T) are.

This means that we can obtain a decision procedure for the subtype relation on regular tree types by instantiating one of the membership algorithms with S. Naturally, for this to work in a practical implementation, regular trees must be represented by some finite structures. One such representation, $\mu$-notation, is discussed in the next section.

## 21.8 $\mu$-Types

This section develops the finite $\mu$-notation, defines subtyping on $\mu$-expressions, and establishes the correspondence between this notion of subtyping and the subtyping on tree types.

### 21.8.1 DEFINITION:

LET X range over a fixed countable set {X1, X2,...} of type variables. The set $T_{\mu}^{raw}$ of raw $\mu$-types is the set of expressions defined by the following grammar:

```
T ::= X
    Top
    T × T
    T → T
    μ X. T
```

The syntactic operator \(\mu\) is a binder, and gives rise, in the standard way, to notions of bound and free variables, closed raw \(\mu\)-types, and equivalence of raw \(\mu\)-types up to renaming of bound variables. FV(T) denotes the set of free variables of a raw \(\mu\)-type T. The capture-avoiding substitution [X → S]T of a raw \(\mu\)-type S for free occurrences of X in a raw \(\mu\)-type T is defined as usual. \(\square\)

Raw \(\mu\)-types have to be restricted a little to achieve a tight correspondence with regular trees: we want to be able to "read off" a tree type as the infinite unfolding of a given \(\mu\)-type, but there are raw \(\mu\)-types that cannot be reasonably interpreted as representations of tree types. These types have subexpressions of the form \(\mu X.\mu X_1 \dots \mu X_n.X\), where the variables \(X_1\) through \(X_n\) are distinct from X. For example, consider T = \(\mu X.X\). Unfolding of T gives T again, so we cannot read off any tree by unfolding T. This leads us to the following restriction.

### 21.8.2 DEFINITION:

A raw \(\mu\)-type T is contractive if, for any subexpression of T of the form \(\mu X.\mu X_1 \dots \mu X_n.S\), the body S is not X. Equivalently, a raw \(\mu\)-type is contractive if every occurrence of a \(\mu\)-bound variable in the body is separated from its binder by at least one → or \(\times\).

A raw \(\mu\)-type is called simply a \(\mu\)-type if it is contractive. The set of \(\mu\)-types is written \(\mathcal{T}_\mu\).

When T is a \(\mu\)-type, we write \(\mu\)-height(T) for the number of \(\mu\)-bindings at the front of T. \(\square\)

The common understanding of \(\mu\)-types as finite notation for infinite regular tree types is formalized by the following function.

### 21.8.3 DEFINITION:

The function treeof, mapping closed \(\mu\)-types to tree types, is defined inductively as follows:

```
treeof(Top)(*) = Top
treeof(T1 → T2)(*) = |
treeof(T1 → T2)(i, pi) = treeof(Ti)(pi)
treeof(T1 × T2)(*) = ×
treeof(T1 × T2)(i, pi) = treeof(Ti)(pi)
treeof(μ X.T)(pi) = treeof([X → μ X.T]T)(pi)
```

treeof(μ X. ((X × Top) → X)) = [Tree Diagram]

Figure 21-3: Sample treeof application

To verify that this definition is proper (i.e., exhaustive and terminating), note the following:

- 1. Every recursive use of treeof on the right-hand side reduces the lexicographic size of the pair (|T|, μ-height(T)); the cases for S → T and S × T reduce |T| and the case for μ X.T preserves |T| but reduces μ-height(T).

- 2. All recursive calls preserve contractiveness and closure of the argument types. In particular, the type μ X.T is contractive and closed iff its unfolding [X ↦ μ X.T]T is. This justifies the unfolding step in the definition of treeof(μ X.T).

The treeof function is lifted to pairs of types by defining treeof(S, T) = (treeof(S), treeof(T)).

A sample application of treeof to a $\mu$-type is shown in Figure 21-3.

The subtype relation for tree types was defined in §21.3 as the greatest fixed point of the generating function S. In the present section, we extended the syntax of types with $\mu$-types, whose behavior is intuitively described by the rules of (right and left, correspondingly) $\mu$-folding:

```
S <: [X ↦ μ X.T]T   and   [X ↦ μ X.S]S <: T
--------------------------------   ---------------------------------
S <: μ X.T                μ X.S <: T
```

Formally, we define subtyping for $\mu$-types by giving a generating function S_m, with three clauses identical to the definition of S and two additional clauses corresponding to the $\mu$-folding rules.
