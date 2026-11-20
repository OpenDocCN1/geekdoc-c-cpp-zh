# # Unit 9

# # Sparse Recovery

We have seen several algorithms that maintain a small linear sketch of an evolving vector $f$ (that undergoes turnstile updates) and then answer questions about $f$ using this sketch alone. When $f$ is arbitrary, such sketches must necessarily throw away most of the information in $f$ due to size constraints. However, when $f$ itself holds only a small amount of information—for instance, by having at most $s$ many nonzero coordinates—it is reasonable to ask whether such a linear sketch can allow a complete reconstruction of $f$ on demand. This is the problem of sparse recovery.

Sparse recovery is an important area of research first studied extensively in the world of signal processing (especially for the problem of image acquisition), where it also goes by such names as compressed sensing and compressive sensing. It has many connections to topics throughout computer science and mathematics [GI10]. We will focus on a clean version of the problem, rather than the most general version.

# ## 9.1 The Problem

We are in the turnstile streaming model. Stream tokens are of the form $(j, c)$, where $j \in [n]$ and $c \in \mathbb{Z}$ and have the usual meaning "$f_j \leftarrow f_j + c$". The net result is to build a frequency vector $f \in \mathbb{Z}^n$. We will need a bound on how large the individual entries of $f$ can get, we assume that $\|f\|_\infty := \max_{j \in [n]} |f_j| \le M$ at all times. One often assumes that $M = \text{poly}(n)$, so that $\log M = O(\log n)$. 

The support of a vector $v = (v_1, \dots, v_n)$ is defined to be the set of indices where the vector is nonzero:

$$ \text{supp } v = \{ j \in [n] : v_j \neq 0 \} . $$

We say that $v$ is $s$-sparse if $|\text{supp } v| \le s$, and the cardinality $|\text{supp } v|$ is called the sparsity of $v$.

The streaming $s$-sparse recovery problem is to maintain a sketch $y$ of the vector $f$, as the stream comes in, so that if $f$ ends up being $s$-sparse, it can be recovered from $y$, and otherwise we can detect the non-sparsity. Think $s \ll n$. We would like our sketch size to be "not much bigger" than $s$, with the dependence on the ambient dimension $n$ being only polylogarithmic.

# ## 9.2 Special case: 1-sparse recovery

An important special case is $s = 1$, i.e., the problem of 1-sparse recovery. Let us first consider a *promise* version of the problem, where it is guaranteed that the final frequency vector $f$ resulting from the stream is indeed 1-sparse.

For this, consider the following very simple deterministic algorithm: maintain the population size $\ell$ (the net number