
## Random walk on hypercube

\(\Omega = \{0,1\}^n\)

- From \(X_t \in \Omega\),
  1. Choose \(i \in \{1, ..., n\}\) \& \(b \in \{0, 1\}\)
  2. for all \(j \neq i\), \(X_{t+1}(j) = X_t(j)\)
  3. Set \(X_{t+1}(i) = b\).

For \(I, F \in \Omega\), canonical path \(\gamma_{IF}\) :

- for \(i = 1 \to n\) :
  - change \(I(i) \to F(i)\)

Consider transition \(T = X \to X'\) which flips \(i^{th}\) bit.

Set \(E = (F(i), ..., F(i), I(i+1), ..., I(n))\)
Set \(E = (I(i), ..., I(i), F(i+1), ..., F(n))\)

Claim: \(E: cp(T) \to \Omega\) \& E is injective (invert)

where \(cp(T) = \{(I,F): \gamma_{IF} \ni T\}\).

## Proof of claim:

Note, transition T agrees with F on 1st i-1 bits, and it with I on last bits i+1... n.

Thus, from E \& T can infer F on all bits \& I on all bits.

(Can use X \(\to\) X' transition to get I(i) \& F(i))

Therefore, E is injective \& clearly E \(\in\) R.

Thus, \(|cp(T)| \le |\Omega|\), and so \(\rho = O(i)\).

and this implies \(\rho \ge \dots \Omega(1/n)\).

Finally, \(T_{\text{mix}} = O(m^2 n) = O(n^3)\) Since \(T_{\min} = 2^n\) (... in this problem)

Note, using coupling we got an \(O(n \log n)\) bound on the mixing time.

## Today: Given a graph $G=(V,E)$, Sample uniformly at random from $\mathcal{M}(G)$ where $\mathcal{M}(G)$ = all matchings of $G$.

## MC on matchings:

From $X_t \in \Omega$,

- 1. Choose $e=(v,w) \in_R E$.
- 2. If $e \in X_t, X' = X_t \setminus e$.
- 3. If $v$ \& $w$ are unmatched in $X_t$, then $X' = X_t \cup e$.
- 4. If $v$ is unmatched \& $w$ is matched, say $(w,z) \in X_t$, then $X' = X_t \cup e \setminus (w,z)$.
- 5. Set $X_{t+1} = X'$ w/ prob. $1/2$ \& $X_{t+1} = X_t$ otherwise.

Ergodic & Symmetric: stationary is $\pi = \text{Uniform}(\mathcal{M}(G))$.

Note, step 4 is not necessary. (can achieve by 2+3).

What if each $M \in \mathcal{M}(G)$ has a weight $w(M) > 0$ and we want $\pi(M) = \frac{w(M)}{Z}$ where $Z = \sum_M w(M)$

Change (5) to:

Set $X_{t+1} = X'$ with prob $\min\{1, \frac{w(X')}{w(X_t)}\}$

This is the Metropolis filter & can easily check that $\pi(m)P(m, m') = \pi(m')P(m', m)$ for this

For example, if edges have weights $\chi(e) > 0$ and we can assign $w(m) = \chi(m) = \Pi_{e \in m} \chi(e)$.

## How to prove rapid mixing, i.e., $T_{\text{mix}} = \text{Poly}(n)$?

## Canonical paths:

For every pair $I, F \in \Omega$, define a path $\gamma_{IF}$ in the graph of the MC $(\Omega, P)$.

For transition $T = M \to M'$, let

congestion $\rho(T) = \frac{|cp(T)|}{|\Omega|}$

where $cp(T) = \{(I,F): T \in \gamma_{IF}\} = \text{set of canonical paths through } T$.

Then, let $\rho = \max_T \rho(T)$.

Since $\Phi(M, M') = \Theta(\frac{1}{m})$ where $m = |E|$

Then conductance $\Phi = \Omega(\frac{1}{n\rho})$

& $T_{\text{mix}} = O(m^2 \rho^2 \log(\frac{1}{\Phi_{\min}}))$

## What are the canonical paths $\gamma_{IF}$?

First, order the vertices $V=\{v_1, ..., v_n\}$.

For $I, F \in \mathcal{J}$, look at $I \oplus F$.

Each component in $I \oplus F$ is an alternating cycle, an alternating path, or an augmenting path.

Can "unwind" each such component by segments of transitions:

Possibly remove an edge of $I$, and then a sequence of slides (step 4), and finally an add (possibly).

So order the components by lowest-index vertex in each and then unwind in order.

Fix \(T = M \to M'\).

How many pairs \((I,F)\) have \(T \in \gamma_{IF}\)?

Define a mapping \(\mathcal{N}: cp(T) \to D \times E\) which is injective (can invert uniquely), and hence \(|cp(T)| \le |D| \cdot m\) & \(\rho = O(m)\).

Suppose \(M' = M \cup \{e\} \setminus \{e'\}\) & thus let \(\hat{M} = \dots = M \cup e = M \cup e'\).

Let \(N = (I \cap F) \cup (I \oplus F \setminus \hat{M})\) common edges difference of \(T\) on \(I \oplus F\).

From \(N\) plus \(T = M \to M'\) (& possibly the 1st edge removed on the current cycle) we can uniquely determine \(I\) & \(F\).

Let \(P\) = set of perfect matchings

Can we sample from \(u = \text{Uniform}(P)\)?

Appropriate Markov chain?

Need to be connected over \(P\).

Not sure how to do it.

Let \(N\) = near-perfect matchings

have 2 holes = unmatched vertices

Let \(Z = P \cup N\).

Can we design a chain that's ergodic over \(Z\).

Yes, same chain as before, restricted to \(Z\) (instead of \(\mathcal{M}(G)\)).

## Can we prove rapid mixing?

## Are the canonical paths valid?

For \(I \in P, F \in P\), the path \(\gamma_{IF}\) stays in \(Z\) since \(\le 2\) holes at any time.

For \(I \in N, F \in P\), can unwind the augmenting path first and then the alternating cycles, and this path stays in \(Z\).

Similarly, for \(I \in P, F \in N\).

## What about \(I \in N\) & \(F \in N\)?

Choose a random \(P \in P\), and go \(I \to P\) then \(P \to F\).

## How much does this increase the congestion?

For \(A \in N, B \in P\), the expected increase is

\[
\frac{|N|}{|P|} < \text{choice of the other endpoint} < \text{choice of } B.
\]

So we need \(\alpha = \frac{|N|}{|P|} \le \text{Poly}(n)\).

Hence, if \(\alpha = \frac{|N|}{|P|} \le \text{Poly}(n)\) then the mixing time is \(\text{Poly}(n)\).

Best stationary distribution is \(\mu = \text{Uniform}(N \cup P)\) and we are interested in \(P\). With prob. \(\frac{1}{\alpha}\), take a sample from \(\mu\); if it is in \(P\) it is \(\text{Uniform}(P)\).

Suppose \(\deg(v) > \frac{n}{5}\) for \(v\). Then \(\alpha = O(n^2)\) & so we can generate a random perfect matching in \(\text{poly}(n)\) time for dense graphs.

## General bipartite graphs?

Corresponds to permanent of 0-1 matrix \(A\):

\[
\operatorname{Per}(A) = \sum_{\sigma \in S_n} \prod_{i=1}^n A_{i\sigma(i)}
\]

Permutations of \(\{1,\dots,n\}\)

Give each matching \(M \in Z = P \cup N\) a weight based on its hole pattern.

Let \(V = L \cup R\), \(|L| = |R| = n\).

For \(y \in L, z \in R\) let \(w(y,z) = \frac{|P|}{|N(y,z)|}\)

Where \(N(y,z) = \#\) of near-perfect matchings with \(y\) \& \(z\) as the unmatched.

For \(M \in N(y,z)\), let \(w(m) = w(y,z) = 1/|N(y,z)|\). For \(M \in P\), let \(w(m) = 1\).

Note, \(w(N(y,z)) = \sum_{M \in N(y,z)} w(y,z) = 1\) \& \(w(P) = |P|\)

Hence, if the stationary distribution is proportional to \(w(\cdot)\) then \(\pi(P) = |P|/n\).

Turns out that with these weights then \(T_{\text{mix}} = \text{poly}(n)\).

(Why? Need \(w(I)w(P) \le w(T)w(P)\)

Consider \(M \in P\). Then, \(T = M \to M'\) where \(M \in N(y,z)\) \& \(N \in N(a,b)\) where \((a,z) \in E, (b,y) \in E\),

Hence, one can show \(w(y,z)w(a,b) \le 1\) when

## But how to get these weights?

Suppose we have weights \(\hat{w}\) where :

\[
\frac{w(y,z)}{2} \le \hat{w}(y,z) \le 2w(y,z)
\]

Run MC wrt \(\hat{w}\) to get \(\hat{\pi}\).

Note, \(\hat{\pi}(N(y,z)) = |N(y,z)| \hat{w}(y,z)\) \& \(\hat{\pi}(P) = |P|\)

Thus,

\[
\frac{\hat{\pi}(N(y,z))}{\hat{\pi}(P)} = \frac{|N(y,z)|}{|P|} \hat{w}(y,z) = \hat{w}(y,z) \frac{\hat{w}(y,z)}{w(y,z)}
\]

Therefore,

\[
w(y,z) = \hat{w}(y,z) \frac{\hat{\pi}(P)}{\hat{\pi}(N(y,z))}
\]

So rough weights \(\hat{w}\) can be boosted to close-approx. weights \(w\).

Since can use samples from \(\hat{\pi}\) to estimate this ratio.

For input graph \(G=(L \cup R, E)\)

assign activities \(\chi(y,z)=\begin{cases} 1 & \text{if } (y,z) \in E \\ \chi_i & \text{o/w} \end{cases}\)

Start with \(\chi_0=1\) so that it's \(K_{n,n}\)

Slowly go from \(\chi_0=1 > \chi_1 > \dots > \chi_N \approx \tau \approx 0\)

so that the final graph \(\chi_N \approx G\)

Set \(\chi_i = \chi_{i-1} e^{-1/2n}\)

so that for matching \(M\), \(\chi_i(M) \ge \frac{\chi_{i-1}(M)}{2}\)

Then \(N=O(n^2 \log n)\)

- which is a 2-approx of \(w\):
- we can use samples
- from \(\pi_{\chi_i, w_{i-1}}\) to get a good approx of \(w_i\).

Convex body \(K \subseteq \mathbb{R}^n\) in \(n\)-dimensions.
Given \(K\) by an oracle (membership):
For \(x \in \mathbb{R}^n\), the oracle states whether \(x \in K\) or \(x \notin K\).
Let \(B_n = B_n(0,1)\) denote the unit ball at the origin in \(n\)-dimensions.
Assume \(B_n \subseteq K \subseteq D B_n\) for a given \(D > 1\),
so \(D\) is the "Diameter."
Measure running time by # of oracle calls &
assume infinite precision since working with real numbers.

Sampling Problem: Generate a point \(x\) u.a.r. from \(K\).
Counting problem: Compute \(\operatorname{vol}(K)\).

This \(\uparrow\) is #P-hard [Dyer-Frieze '88],
hence can't hope to compute exactly in poly-time
so aim for an FPRAS.

First FPRAS presented by [Dyer, Frieze, Kannan '91].
Latest is [Lovász, Vempala '03] which gives an \(O^*(n^4)\) time
(i.e., oracle calls) for volume estimation.
