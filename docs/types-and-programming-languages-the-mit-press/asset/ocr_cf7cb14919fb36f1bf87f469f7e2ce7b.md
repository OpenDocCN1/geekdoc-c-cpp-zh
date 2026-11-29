# 21.7.3 EXAMPLES:

+   1. Every finite tree type is regular; the number of distinct subtrees is at most the number of nodes. The number of distinct subtrees of a tree type can be strictly less than the number of nodes. For example, T = Top→(Top×Top) has five nodes but only three distinct subtrees (T itself, Top×Top, and Top).

+   2. Some infinite tree types are regular. For example, the tree
+   
+   T = Top × (Top × (Top × ...))
+   
+   has just two distinct subtrees (T itself and Top).

+   3. The tree type
+   
+   T = B × (Ax (B × (Ax (B × (Ax (Ax (Ax (B × ...
+   
+   where pairs of consecutive Bs are separated by increasingly many As, is not regular. Because T is irregular, the set reachable$_s$(T,T) containing all the subtyping pairs needed to justify the statement T<:T is infinite.

# 21.7.4 PROPOSITION:

The restriction $S_r$ of the generating function $S$ to regular tree types is finite state.

Proof: We need to show that for any pair (S,T) of regular tree types, the set reachable$_s$(S, T) is finite. Observe that reachable$_s$(S, T) $\subseteq$ subtrees(S) $\times$ subtrees(T); the latter is finite, since both subtrees(S) and subtrees(T) are.

This means that we can obtain a decision procedure for the subtype relation on regular tree types by instantiating one of the membership algorithms with S. Naturally, for this to work in a practical implementation, regular trees must be represented by some finite structures. One such representation, $\mu$-notation, is discussed in the next section.

# 21.8 $\mu$-Types

This section develops the finite $\mu$-notation, defines subtyping on $\mu$-expressions, and establishes the correspondence between this notion of subtyping and the subtyping on tree types.

# 21.8.1 DEFINITION:

LET X range over a fixed countable set {X1, X2,...} of type variables. The set $T_{\mu}^{raw}$ of raw $\mu$-types is the set of expressions defined by the following grammar: