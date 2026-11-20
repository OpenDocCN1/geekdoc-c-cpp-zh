
## Unit 9

## Sparse Recovery

We have seen several algorithms that maintain a small linear sketch of an evolving vector $f$ (that undergoes turnstile updates) and then answer questions about $f$ using this sketch alone. When $f$ is arbitrary, such sketches must necessarily throw away most of the information in $f$ due to size constraints. However, when $f$ itself holds only a small amount of information—for instance, by having at most $s$ many nonzero coordinates—it is reasonable to ask whether such a linear sketch can allow a complete reconstruction of $f$ on demand. This is the problem of sparse recovery.

Sparse recovery is an important area of research first studied extensively in the world of signal processing (especially for the problem of image acquisition), where it also goes by such names as compressed sensing and compressive sensing. It has many connections to topics throughout computer science and mathematics [GI10]. We will focus on a clean version of the problem, rather than the most general version.

## 9.1 The Problem

We are in the turnstile streaming model. Stream tokens are of the form $(j, c)$, where $j \in [n]$ and $c \in \mathbb{Z}$ and have the usual meaning "$f_j \leftarrow f_j + c$". The net result is to build a frequency vector $f \in \mathbb{Z}^n$. We will need a bound on how large the individual entries of $f$ can get, we assume that $\|f\|_\infty := \max_{j \in [n]} |f_j| \le M$ at all times. One often assumes that $M = \text{poly}(n)$, so that $\log M = O(\log n)$.

The support of a vector $v = (v_1, \dots, v_n)$ is defined to be the set of indices where the vector is nonzero:

$$ \text{supp } v = \{ j \in [n] : v_j \neq 0 \} . $$

We say that $v$ is $s$-sparse if $|\text{supp } v| \le s$, and the cardinality $|\text{supp } v|$ is called the sparsity of $v$.

The streaming $s$-sparse recovery problem is to maintain a sketch $y$ of the vector $f$, as the stream comes in, so that if $f$ ends up being $s$-sparse, it can be recovered from $y$, and otherwise we can detect the non-sparsity. Think $s \ll n$. We would like our sketch size to be "not much bigger" than $s$, with the dependence on the ambient dimension $n$ being only polylogarithmic.

## 9.2 Special case: 1-sparse recovery

An important special case is $s = 1$, i.e., the problem of 1-sparse recovery. Let us first consider a *promise* version of the problem, where it is guaranteed that the final frequency vector $f$ resulting from the stream is indeed 1-sparse.

For this, consider the following very simple deterministic algorithm: maintain the population size $\ell$ (the net number of tokens seen) and the frequency-weighted sum $z$ of all token values seen. In other words,

\(\ell = \sum_{j=1}^n f_j; \quad z = \sum_{j=1}^n j f_j .\)

Since \(f\) is 1-sparse, \(f = \lambda e_i\) for some \(i \in [n]\) and \(\lambda \in \mathbb{Z}\), where \(e_i\) is the standard basis vector that has a 1 entry at index \(i\) and 0 entries elsewhere. Therefore, \(\ell = \lambda\) and \(z = i f_i = i \lambda\). It follows that we can recover \(f\) using

```
\(f = \begin{cases} \mathbf{0}, & \text{if } \ell = 0, \\ \ell e_{z/\ell}, & \text{otherwise.} \end{cases}\)
```

Of course, in the absence of the promise, the above technique cannot detect whether \(f\) is indeed 1-sparse.

To solve the more general problem of 1-sparse detection and recovery, we employ the important idea of fingerprinting. Informally speaking, a fingerprint is a randomized mapping from a large object to a much smaller sketch with the property that two distinct large objects will very likely have distinct sketches, just as two distinct humans will very likely have distinct fingerprints. In computer science, an often-used technique is to treat the large object as a polynomial and use a random evaluation of that polynomial as its fingerprint.

These events are incorporated into the algorithm below, which is parametrized by a finite field \(\mathbb{F}\), the size of which affects the eventual error probability. As we shall see, a good choice for \(\mathbb{F}\) is one with \(n^2 < |\mathbb{F}| \le 2n^2\). We know that we can always find a finite field (in fact a prime field) with size in this range.

```
Algorithm 14 Streaming 1-sparse detection and recovery
Initialize:
1: \((\ell, z, p) \leftarrow (0, 0, 0) \triangleright\) (population, sum, fingerprint)
2: \(r \leftarrow\) uniform random element of finite field \(\mathbb{F} \triangleright |\mathbb{F}|\) controls the error probability
Process (token \((j, c)\)):
3: \(\ell \leftarrow \ell + c\)
4: \(z \leftarrow z + cj\)
5: \(p \leftarrow p + cr^j\)
Output:
6: If \(z = p = 0\) then declare \(f = \mathbf{0} \triangleright\) very likely correct
7: else if \(z / \ell \notin [n]\) then declare \(\|f\|_0 > 1 \triangleright\) definitely correct
8: else if \(p \neq \ell r^{z/\ell}\) then declare \(\|f\|_0 > 1 \triangleright\) definitely correct
9: else
10: declare \(f = \ell e_{z/\ell} \triangleright\) very likely correct
```

## 9.3 Analysis: Correctness, Space, and Time

Let \(R\) be the random value of \(r\) picked in the initialization. The final values of \(\ell\), \(z\), and \(p\) computed by Algorithm 14 are

```
\(\ell = \sum_{j=1}^n f_j, \qquad (9.1)\)
\(z = \sum_{j=1}^n j f_j, \qquad (9.2)\)
\(p = \sum_{j=1}^n f_j R^j = q(R), \qquad (9.3)\)
```

where \( q(X) \in \mathbb{F}[X] \) is the polynomial \( q(X) = \sum_{j=1}^n f_j X^j \). This polynomial \( q(X) \) is naturally in 1-to-1 correspondence with the vector \( f \): coefficients of the polynomial correspond to entries in the vector.

Consider the case when \( f \) is indeed 1-sparse: say \( f = \lambda e_i \). As before, we have \( \lambda = \ell \) and \( z = i\ell \). So, \( z/\ell = i \in [n] \) and \( p = f_i R^i = \ell R^i \). In the subcase \( f = \mathbf{0} \), this makes \( p = 0 \) and the algorithm gives a correct output, by the logic of line 6. In the subcase \( \|f\|_0 = 1 \), the algorithm reaches line 10 and thus gives a correct output. Overall, we see that there are no false negatives.

Consider the case when \( f \) is not 1-sparse. Then, for certain "bad" choices of \( R \), Algorithm 14 might err by giving a false positive. To be precise, an error happens when \( \ell = z = p = 0 \) in line 6 or \( z/\ell \) happens to lie in \( [n] \) and then \( p = R^{z/\ell} \) in line 8. These cases can be "cleverly" combined by defining

\( i = \begin{cases} 0, & \text{if } \ell = z = 0 \text{ or } z/\ell \notin [n], \\ z/\ell, & \text{otherwise.} \end{cases} \)

A false positive happens only if \( q(R) - \ell R^i = 0 \), i.e., only if \( R \) is a root of the polynomial \( q(X) - \ell X^i \). This latter polynomial has degree at most \( n \) and is not the zero polynomial, since \( q(X) \) has at least two nonzero coefficients. Recall the following basic theorem from algebra.

### Theorem 9.3.1. Over any field, a nonzero polynomial of degree d has at most d roots.

By Theorem 9.3.1, \( q(X) - \ell X^i \) has at most \( n \) roots. Since \( R \) is drawn uniformly from \( \mathbb{F} \),

\( \mathbb{P}\{\text{false positive}\} \le \frac{n}{|\mathbb{F}|} = O\left( \frac{1}{n^2} \right), \) (9.4)

by choosing \( \mathbb{F} \) such that \( n^3 < |\mathbb{F}| \le 2n^3 \).

For the space and time cost analysis, suppose that \( |\mathbb{F}| = \Theta(n^3) \). Algorithm 14 maintains the values \( \ell, z, p \), and \( r \). Recall that \( \|f\|_\infty \le M \) at all times. By eqs. (9.1) and (9.2), \( |\ell| \le nM \) and \( |z| \le n^2 M \); so \( \ell \) and \( z \) take up at most \( O(\log n + \log M) \) bits of space. Since \( p \) and \( r \) lie in \( \mathbb{F} \), they take up at most \( \log |\mathbb{F}| = O(\log n) \) bits of space. Overall, the space usage is \( O(\log n + \log M) \), which is \( \tilde{O}(1) \) under the standard (and reasonable) assumption that \( M = \text{poly}(n) \).

Assume, further, that the processor has a word size of \( \Theta(\log n) \). Then, by using repeated squaring for the computation of \( r^i \), the processing of each token takes \( O(\log n) \) arithmetic operations and so does the post-processing to produce the output. We have thus proved the following result.

### Theorem 9.3.2. Given turnstile updates to a vector \( f \in \mathbb{Z}^n \) where \( \|f\|_\infty = \text{poly}(n) \), the 1-sparse detection and recovery problem for \( f \) can be solved with error probability \( O(1/n) \) using a linear sketch of size \( \tilde{O}(1) \). The sketch can be updated in \( \tilde{O}(1) \) time per token and the final output can be computed in \( \tilde{O}(1) \) time from the sketch.

## 9.4 General Case: s-sparse Recovery

We turn to the general case. Let \( s \ll n \) be a parameter. We would like to recover the vector \( f \) exactly, provided \( \|f\|_0 \le s \), and detect that \( \|f\|_0 > s \) if not. Our solution will make use of the above 1-sparse recovery sketch as a black-box data structure, denoted \( \mathcal{D} \). When an instance of \( \mathcal{D} \) produces an actual 1-sparse vector as output, let's say that it reports _positive_; otherwise, let's say that it reports _negative_. Remember that there are no false negatives and that a false positive occurs with probability \( O(1/n) \).

The basic idea behind the algorithm is to hash the universe \( [n] \) down to the range \( [2s] \), thereby splitting the input stream into \( 2s \) sub-streams, each consisting of items that hash to a particular target. This range size is large enough to single out any particular item in \( f \), causing the sub-stream containing that item to have a 1-sparse frequency vector. By repeating this idea some number of times, using independent hashes, we get the desired outcome. The precise logic is given in Algorithm 15 below.

Clearly, the space usage of this algorithm is dominated by the \( 2st \) copies of \( \mathcal{D} \). Plugging in the value of \( t \) and our previous space bound on \( \mathcal{D} \), the overall space usage is

\( O\left( s(\log s + \log \delta^{-1})(\log n + \log M) \right). \)
