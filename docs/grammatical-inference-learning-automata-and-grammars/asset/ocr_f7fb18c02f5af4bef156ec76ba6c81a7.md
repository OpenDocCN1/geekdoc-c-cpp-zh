**Specific sampling queries.** Extended membership queries were introduced in (Bergadano & Varricchio, 1996); the learning algorithm may ask for the value $p(x)$ on strings $x$ of its choice.

We may consider refining the concept to the case where the answer to the query can be an approximate answer, obtained through a particular form of string. A specific sampling query is made by submitting a pattern $\pi$; the Oracle draws a string matching pattern $\pi$ sampled according to the distribution $\mathcal{D}$. Specific sampling queries are intended to fit the idea that the user can ask for examples matching some pattern he or she is interested in.

For example, the specific sampling query (a $\Sigma^*$ b) requires an example starting with a and ending with b, sampled following the distribution induced by $\mathcal{D}(a \Sigma^* 	ext{b})$. We suggest that these queries could be explored in an attempt to help us learn the class of DPFAs.

**Fixing the number of probabilities.** We suggest limiting the set of probabilities of the automaton in order to be able to obtain positive learning results. The idea here is to learn DPFAs but where the probabilities are chosen inside a fixed set. A typical definition could be:

**Definition 10.9.1 (K - DPFA)** A K - DPFA $\mathcal{A}$ is a DPFA $(Q, \Sigma, \delta_P, q_0, \mathbb{F}_P, P)$, where all probabilities (transition and final) are from a set $\mathcal{P}_K = \{ \frac{i}{K} : 0 \le i \le K \}$.

The idea here is that, the variance having diminished, the class of K - DPFAs might now be learnable in a variety of settings. More precisely we conjecture that the class is PAC-learnable for the distances $\mathbf{L}_1$ and $\mathbf{L}_2$.