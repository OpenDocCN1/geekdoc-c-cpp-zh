compute the rate$^1$ of the event “presence of an extensive cluster”. If this probability is smaller than $\frac{1}{2}$, no percolation has occurred yet. Otherwise, the system is said to have percolated. By repeating this operation for various values of $p$ we obtain an estimate of $p_c(L)$. Finally, we vary the value of $L$. We estimate $p_c(L)$ for increasing values of the linear size, and we analyze the functional dependency on $L$ in the limit of large $L$. We evaluate the value of the asymptotic $p_c$ and compute the size of the corrections changing the asymptotic value when $L$ is finite.

Let us summarize this rather complex approach we just described. We compute a sample average (with respect to the various configurations of site failures or, in the example of a material description, with respect to different configurations of the impurities). To estimate the critical density for fixed $L$, we do this for varying values of the density $p$. To numerically reconstruct the limit $L \to \infty$, we perform this operation for various values of $L$. A reliable analysis of the phenomenon requires all these steps together with an evaluation of the statistical error characterizing the studied quantities.

Once the structure of connected components has been reconstructed, the system can be characterized by means of a certain number of interesting quantities. First of all, we consider the *probability to find a connected cluster of given size T*, defined as

$$\mathcal{N}(T) \equiv \frac{(\text{number of clusters of size } T)}{(\text{total number of clusters})}, \quad (13.1)$$

where the line on top indicates the average with respect to the different system configurations. The probability that a randomly chosen lattice site belongs to a connected cluster of size $T$ is

$$\frac{T \mathcal{N}(T)}{\sum_T T \mathcal{N}(T)}.$$

Thus, the average size of a cluster is

$$S = \frac{\sum_T T^2 \mathcal{N}(T)}{\sum_T T \mathcal{N}(T)}. \quad (13.2)$$

It is essential to note that if we choose a density larger than the critical one, $p > p_c$, the extensive cluster *should not be included in the sums* of equation (13.2). This is necessary to obtain an interesting result both in the region with $p < p_c$, and the percolating region with $p \ge p_c$. The extended cluster would cause the average cluster size to be infinite everywhere in the percolating region. The same phenomenon occurs when defining the

$^1$We are using the rate to estimate the probability.