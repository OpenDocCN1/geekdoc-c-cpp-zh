added to these components are part of the steiner tree F we return at the end. we only add edges to F when two components merge.

y_S = 0
Time t = 0
M_c = {c}
While (|Y| > 1)

∀ S ∈ V : S separates T (Initial dual feasible sol)

(At any time t and C ∈ Y at time t, M_c contains all subsets S of C s.t. y_S may be non-zero)

For all C ∈ Y, increase y_C at the same rate as t till Σ_{S:S separates e} y_S ≤ c_e is tight for some (u,v) ∈ E.

If u ∈ C_i, v ∈ C_j for some C_i, C_j ∈ Y Add C_i ∪ C_j to Y and delete C_i, C_j from Y.

X_{C_i ∪ C_j} = X_{C_i} ∪ X_{C_j} + e
Let P be a path (connecting F ∩ C_i and F ∩ C_j in X_{C_i ∪ C_j})
F = F ∪ P (add edges and vertices of P to F)
M_{C_i ∪ C_j} = M_{C_i} ∪ M_{C_j} ∪ {C_i ∪ C_j}