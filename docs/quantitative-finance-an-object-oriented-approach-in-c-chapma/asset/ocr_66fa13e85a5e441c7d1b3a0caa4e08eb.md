unit square, but on each axis there is still empty space of length 1/4 between points, and viewed in two dimensions there are large rectangles devoid of any points, like the one indicated in the figure. If the points are shifted as in Figure 7.5, these empty spaces are reduced, both in terms of two-dimensional rectangles and one-dimensional projections.

In higher dimensions, a grid of points becomes even more problematic. Furthermore, in a grid the total number of points $N$ has to be specified in advance and refining the grid by adding points becomes computationally very costly. Suppose we have points in a grid spaced $1/2^{k+1}$ apart in each of the $d$ dimensions, i.e. a grid of $2^{kd}$ points. Refining the grid by adding points in the gaps along each dimension requires $2^{(k+1)d} - 2^{kd}$ additional points — this is exponential in $d$ and grows very quickly in $k$. For appropriately chosen quasi-random sequences, on the other hand, much fewer additional points are needed to maintain uniformity on refinement.

Deviation from uniformity in quasi-random sequences is measured by discrepancy — thus the alternative nomenclature low-discrepancy sequences. These are defined relative to a collection $\mathcal{A}$ of (Lebesgue measurable) subsets of $[0, 1]^d$, with the discrepancy of a sequence $\{u_1, ..., u_N\}, u_i \in [0, 1]^d$ given by

$$D(u_1, ..., u_N; \mathcal{A}) = \sup_{A \in \mathcal{A}} \left| \frac{\#\{u_i \in A\}}{n} - \text{vol}(A) \right| \tag{7.77}$$

where $\#\{u_i \in \mathcal{A}\}$ denotes the number of $u_i$ contained in $A \in \mathcal{A}$ and $\text{vol}(A)$ is the volume (measure) of $A$. As Glasseran (2004) notes, the discrepancy is the supremum over errors in integrating the indicator function of $A$ using the points $u_1, ..., u_N$. Ordinary (also called extreme) discrepancy is obtained when $\mathcal{A}$ is the collection of all rectangles in $[0, 1]^d$ of the form

$$\prod_{j=1}^d [s_j, t_j), \quad 0 \le s_j < t_j \le 1 \tag{7.78}$$

When $\mathcal{A}$ is the collection of all rectangles

$$\prod_{j=1}^d [0, s_j), \quad 0 < s_j \le 1 \tag{7.79}$$

one speaks of star discrepancy $D^*(u_1, ..., u_N; \mathcal{A})$, which is a slightly weaker concept. Glasseran (2004) cites Niederreiter (1992) as stating that “it is widely believed” that in dimensions $d \ge 2$ there is a lower bound to star discrepancy in that any possible sequence $u_1, ..., u_N$ will satisfy

$$D^*(u_1, ..., u_N) \ge c_d \frac{(\ln N)^{d-1}}{N} \tag{7.80}$$

and the first $n$ elements of any sequence $u_1, u_2, ...$ will satisfy

$$D^*(u_1, ..., u_n) \ge c'_d \frac{(\ln n)^d}{n} \tag{7.81}$$

for constants $c_d, c'_d$ depending only on the dimension $d$. Since there are known