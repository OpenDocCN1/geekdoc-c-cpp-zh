magnetic susceptibility of a magnetic system. The probability of having a percolating cluster,i.e., $\mathcal{N}(T)$ of equation (13.1), and $S$ defined in equation (13.2) are interesting quantities to compute numerically. They characterize the system properties, and determine, for example, whether it is possible or not to make phone calls in our city.

Finally, we define the density of sites belonging to an extensive cluster as

$\pi_\infty \equiv \frac{(\text{number of sites in the extensive cluster})}{(\text{total number of broken sites})} \quad (13.3)$

$\pi_\infty$ is a function of the impurity density $p$: $\pi_\infty(p)$. Below the percolation threshold we have that $\pi_\infty(p < p_c) = 0$ when the lattice size diverges (i.e., when $L \to \infty$). Obviously, for $p = 1$, we have that $\pi_\infty(p = 1) = 1$. Also the quantity defined in equation (13.3) is interesting to study numerically. It clearly distinguishes the percolating phase from the one with a low density of breakings. This is why it is said to be the order parameter of the percolation transition.

# Hands on 13.7 - Percolation on regular lattices

![](bbox=[0.09, 0.54, 0.2, 0.62])

Numerically study the percolation phenomenon on a two-dimensional square lattice. Use periodic boundary conditions. It is interesting to study all the definitions of an extensive cluster given above. Make a detailed study of the quantities (13.1), (13.2) and (13.3). Evaluate their statistical error and graphically analyze the results. Estimate $p_c(L)$ for various values of $L$. It is known that $p_c \simeq 0.593$ in the large volume limit [Stauffer and Aharony (1992)]. Verify this result. Study the phenomenon on a two-dimensional triangular lattice, and three-dimensional lattices with various types of connectivity.

The codes needed to study percolation are simple extensions of those reconstructing the connected components. The output of the program, i.e., the labels classifying each site by indicating to which connected component it belongs, allows us to compute all interesting quantities.

When $p \to p_c^-$, i.e., when, starting from small values the breakdown density $p$ tends to the critical density $p_c$, there exists a length $\xi$ characterizing the size of the lattice largest clusters, which diverges. When $p \to p_c^-$, $\xi \to \infty$. In Section 13.5 we see that understanding the physical properties of the problem (the presence of a length scale typically diverging if a system