from s (= 1) to t in I(A, S) can be derived from Q_i by \Phi-derivation for all 1 \le i \le m so that R_1, R_2, ..., R_m are all shortest and disjoint to each other. The formal descriptions of Paths(2 \Phi, m, n, D, I, T) are given below, and its intuitive meanings follow.

# Procedure Paths(2\Phi, m, n, D, I, T).

+   Step 1. Obtain Q_1, Q_2, ..., Q_m from 0^t to d_1, d_2, ..., d_m, respectively, in an n-cube by executing Paths(1 \Phi, m, n, D, I).

+   Step 2. /* Without loss of generality, assume that d_1, d_2, ..., d_m are divided into p node-disjoint (consecutive) sections so that the q'th section consists of d_{i_{q-1}+1}, d_{i_{q-1}+2}, ..., d_{i_q} such that d_{i_{q-1}+1} = d_{i_{q-1}+2} = ... = d_{i_q}, where 1 \le p \le m, i_0 = 0, 1 \le i_1 \le i_2 \le ... \le i_p \le m, and 1 \le q \le p. */

+   For q = 1, 2, ..., p, {

+   For \beta = i_{q-1}+1, i_{q-1}+2, ..., i_q - 1, {

+   Find a w in {\beta + 1, ..., i_q} such that either t_{w,\beta} < t_{z,\beta} or (t_{w,\beta} = t_{z,\beta} and |I_w(z)| \le |I_z(z)| for all z in {\beta, \beta + 1, ..., i_q} - {w}).

+   If t_q \neq t_{w,\beta} then swap t_q for t_{w,\beta} /* That is, t_q and t_w are exchanged. */ }

+   Step 3. /* Assume that the final \tilde{t}_1, \tilde{t}_2, ..., \tilde{t}_m were obtained after the rearrangements of t_1, t_2, ..., t_m in Step 2 so that Q_i is from 0^t to d_i = \phi(\tilde{t}_i) and \tilde{t}_i = t_{i_f} for all 1 \le i \le m, where 1 \le f \le m and f_1, f_2, ..., f_m are mutually distinct. */

+   Return \tilde{Q}_1, \tilde{Q}_2, ..., \tilde{Q}_m where \tilde{Q}_i = Q_i for all 1 \le i \le m.

As shown in Step 1 of procedure Paths(2 \Phi, m, n, D, I, T), Q_1, Q_2, ..., Q_m from 0^t to d_1, d_2, ..., d_m, respectively, were first obtained in an n-cube by executing Paths(1 \Phi, m, n, D, I). Then, d_1, d_2, ..., d_m were divided into p node-disjoint sections in Step 2 so that the section of each section are identical to each other, where 1 \le p \le m. In order to make the derived R_1, R_2, ..., R_m disjoint to each other, for all 1 \le q \le p, \tilde{t}_q with \beta in the q'th section may possibly be swapped for some t_{w,\beta} with w in the same section, and henceforth the resulting t_q will never be chosen for swapping again. It should be noted that if the vertex swaps took place, then the order of t_1, t_2, ..., t_m would be changed while the order of Q_1, Q_2, ..., Q_m kept intact. Finally, we obtained the required m disjoint shortest paths in Step 3 by rearranging Q_1, Q_2, ..., Q_m according to the original order of t_1, t_2, ..., t_m.

# Lemma 7. Given T = (t_1, t_2, ..., t_m), D = (d_1, d_2, ..., d_m), and a routing function \Phi: D \rightarrow I such that d_{i, \Phi^{-1}(d_i)} = 1 for all 1 \le i \le m, then Paths(2 \Phi, m, n, D, I, T) can produce m disjoint shortest paths Q_1, Q_2, ..., Q_m from 0^n to d_1, d_2, ..., d_m, respectively, in an n-cube, where d_i = \phi(t_i) for all 1 \le i \le m. Moreover, each R_i from s to t_i in I(A, S) can be derived from Q_i by \Phi-derivation for all 1 \le i \le m so that R_1, R_2, ..., R_m are all shortest and disjoint to each other.

When \Sigma_D = m, we have d_{i, \Phi(d_i)} = 1 for all 1 \le i \le m, which implies