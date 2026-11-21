To complete the argument, it remains to justify the following lemma.

LEMMA A.1.4.– We have $\lim_{k \to \infty} A^k = 0$ if and only if $\rho(A) < 1$.

PROOF.– We deduce from $\rho(A^k) = \rho(A)^k \le \|A^k\|$ that, if $\rho(A) > 1$, then $(\|A^k\|)_{k \in \mathbb{N}}$ cannot tend to 0. In order to establish the reciprocal, we use Jordan decomposition, as in the proof of lemma 3.2.

We finish this section by establishing a monotomy property of the spectral radius.

LEMMA A.1.5.– Let $A$ and $B$ be two real matrices, such that $0 \le A_{ij} \le B_{ij}$ for all indices $i, j$. Thus, we have $\rho(A) \le \rho(B)$. 

An immediate recurrence shows that, for all indices $i, j$ and all integers $k$, we again have $0 \le [A^k]_{ij} \le [B^k]_{ij}$ and $\|A^k\|_\infty \le \|B^k\|_\infty$. As the function $t \mapsto t^{1/k}$ is monotonically increasing, we deduce from this that

$\rho(A) = \lim_{k \to \infty} \|A^k\|_\infty^{1/k} \le \lim_{k \to \infty} \|B^k\|_\infty = \rho(B)$. 

# A1.3. Conjugate gradient

One way or another, the solution of linear systems lies at the heart of computation algorithms used to find the approximate solution of complex problems. It is thus important to have a thorough knowledge of the basis of methods which can find the solution of

$Ax = b \in \mathbb{R}^N$.

We direct the reader to Chapters 4 and 7 of [LAS 04] for a very detailed presentation of these methods, both direct and iterative. Here, we assume that:

the matrix $A$ is symmetric positive definite

and we present only the conjugate gradient algorithm which works in the following manner.

We arbitrarily choose a vector $x^{(0)}$ and we set $e^{(0)} = y^{(0)} = b - Ax^{(0)}$ (which is, in general, non-null!). Then, using $x^{(k)}$, $y^{(k)} \neq 0$, $e^{(k)} \neq 0$:

+   - we set,

$\beta^{(k)} = \frac{e^{(k)} \cdot y^{(k)}}{Ay^{(k)} \cdot y^{(k)}}, \quad x^{(k+1)} = x^{(k)} + \beta^{(k)} y^{(k)}, \quad e^{(k+1)} = b - Ax^{(k+1)}, \quad [\text{A1.1}]$