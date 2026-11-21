![](bbox=[0.168, 0.153, 0.856, 0.316])

FIGURE 3.2. The application of rule $RR_6$ - a) original subnet - b) reduced subnet.

The only remaining transition u, has weight w, and its input, output and inhibitor arcs are such that it induces the same modification in the marking as the originating transitions u_j, j = 1, ..., k, and its enabling condition is $\Psi$.

Fig. 3.2 shows an example of application of this rule where $\Phi_1 = (p_1 > 0) \wedge (p_2 > 0)$, $\Phi_2 = (p_1 = 0) \wedge (p_2 > 0)$, $\Phi_3 = (p_1 > 0) \wedge (p_3 = 0)$, $\Phi_4 = (p_1 = 0) \wedge (p_3 = 0)$, and $\Psi = (p_2 > 0)$.

In case transitions u are timed with infinite-server semantics, it might be necessary to transform the rate of the new timed transition u into a marking-dependent rate, in order to take into account the fact that some input places may be disconnected from the transition, so that its enabling degree may be affected by the reduction.

# $RR_7$: Reduction of immediate subnets

Rule $RR_7$ reduces a subnet of immediate transitions that has an unique enabling marking, to an (extended) free-choice conflict of immediate transitions. This is done by explicitly considering all possible paths followed within the immediate subnet.

Consider an open subnet A, whose border transitions are connected to the rest of the net through places $q_1, ..., q_r$ in input, and through places $p_{11}, ..., p_{k_{s_a}}$ in output (note that some of the $p_{ij}$ can coincide with some of the $q_h$, and that the $p_{ij}$ need not be all different).

The reduced net comprises one immediate transition $t_i$ for each sequence $\sigma_i$ of immediate transitions leading from the (unique) initial marking ($M_{0A}$) of the input interface places $q_1, ..., q_r$, to each possible final marking $M_i$.