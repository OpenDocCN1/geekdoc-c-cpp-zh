# RR3: Deletion of redundant immediate transitions

Rule RR3 eliminates an immediate transition t that has only one input place, for which it is the only output transition, and that has only one output place whose tokens enable transitions of priority not higher than that of t; the input and output places of t are merged into one.

# RR4: Reduction of non-conflicting timed transitions

Rule RR4 (numbered R2 in Simone19) considers a timed transition T with infinite-server semantics that is not in conflict with other transitions, and that has just one input place. This place is the only output of k immediate transitions t1,...,tk that are persistent (a transition is said to be persistent if once it becomes enabled, it cannot be disabled before firing).

The timed transition T and the k immediate transitions t1,...,tk are substituted with k timed transitions T1,...,Tk each one having the input set of the corresponding immediate transition (T1 corresponds to t1, etc.), and the output set of T. Each of the timed transitions T1,...,Tk has infinite-server semantics, and the same rate as T.

# RR5 : Reduction of apparent conflicts

Rule RR5 reduces sets of conflicting transitions u1,...,uk (immediate of equal priority, or timed with either single-server or infinite-server semantics) with weights w1,...,wk to only one transition u, if all transitions have the same set of input and output places, and the same input and output arc weights.

The only remaining transition u, has weight W(u) = \sum_{i=1}^k w_i.

# RR6 : Reduction of sets of mutually exclusive transitions

Rule RR6 reduces sets of mutually exclusive transitions u1,...,uk (immediate of equal priority, or timed with either single-server or infinite-server semantics) with identical weights w to only one transition u, if the following conditions hold: i) all transitions induce the same modification in the marking; ii) the enabling condition of each of the k original transitions can be expressed as Phi_i /\ Psi_i, i = 1,...,k and V_{i=1}^k Phi_i = TRUE and V_i : j != j, Psi_j /\ Psi_i = FALSE (Phi_i and Psi_i are expressed as a conjunction of conditions on the marking of places).