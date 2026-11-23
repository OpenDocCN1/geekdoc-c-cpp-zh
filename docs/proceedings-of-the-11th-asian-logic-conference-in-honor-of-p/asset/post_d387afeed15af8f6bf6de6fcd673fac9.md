
⟨7, j⟩: The strategy is infinitely often at Step 7 in the jth loop, either because it waits at this step forever, or because it is infinitely often rolled back to this step. Further, none of outcomes 2, ⟨3, j'⟩ or ⟨5, j'⟩ with j' ≤ j, or ⟨7, j'⟩ with j' < j apply. Then if F_i(x) converges, it does so to a value not contained in S. Thus F_i(x) does not enumerate S. The strategy spends only finitely many stages at every step in every loop. Since F_i(x) ≥ n_j for all j, and n_j < m_j < n_{j+1}, F_i(x) diverges.

## The Tree

We order the outcomes of a strategy by:

∞ > ... > (7, 1) > (5, 1) > (3, 1) > (7, 0) > (5, 0) > (3, 0) > 2

As usual for infinite injury arguments, the true outcome of a strategy is the limit infimum of the outcomes.

We arrange the strategies on a tree in the usual fashion. When a strategy τ is rolled back, we also roll back the work done by any strategies ρ directly below τ.

If strategy ρ is below some finite outcome of strategy τ, the strategy ρ chooses a large n_0 and works with values larger than those used by τ. It is possible that ρ will be injured by a later merge step of τ. However, if we return to ρ, it will mean we have rolled back τ to before the merger, thus healing the injury to ρ.

If strategy ρ is below the infinite outcome of strategy τ, the strategy ρ waits for the restraint of τ to move to a sufficiently late interval that there is sufficient room for ρ to work with values beneath the restraint. It chooses its n_0 smaller than the restraint of τ, but larger than the current size of its blocks which existed when ρ was initialized. When ρ wishes to perform a merger, it waits until τ reaches a Step 6. It then performs the merger as described, including merging larger blocks that τ previously used. If at some later point τ is rolled back, the strategy ρ is rolled back with it.

If ρ is below the infinite outcome of τ, it is possible that τ will violate the restraint of ρ (if τ's n_j is ρ's m_k). In this case, ρ waits until τ performs a merger, and then reassigns m_k to the value of this new block (so ρ's m_k is τ's m_j). Barring roll back, τ will never again violate this restraint.

In this fashion, strategies respect the restraints imposed by strategies directly above them in the tree. Strategies pay no attention to restraints of any other strategies.

Verification: Define the True Path inductively using the limit infimum of the temporary outcomes.

### Claim 5.3.1.
If \(\tau\) is along the True Path, and \(\tau\) is active at stage \(t\) and has a restraint at stage \(t\), then that restraint is not currently violated by some \(\rho\) directly below \(\tau\).

Proof. If \(\rho\) is below some finite outcome of \(\tau\), it creates blocks of size larger than that of restraint of \(\tau\). If \(\rho\) is below the infinite outcome of \(\tau\), it respects the restraint of \(\tau\) as discussed above.

### Claim 5.3.2.
If \(\tau\) is along the True Path, and \(\tau\) is active at stage \(t\) and has a restraint at stage \(t\), then that restraint is not currently violated by some \(\rho\) off the True Path.

Proof. Note that the restraint is not violated at the stage it is originally imposed.

Assume \(\rho\) is not directly below \(\tau\), as that case is handled above.

If the True Path follows a finite outcome at the first place it and \(\rho\) differ, and \(\rho\) is to the left of the True Path, then any activity by \(\rho\) between the stage at which the restraint is imposed and the current stage has been rolled back.

If the True Path follows a finite outcome at the first place it and \(\rho\) differ, and \(\rho\) is to the right of the True Path, then \(\rho\) cannot act between the stage at which the restraint is imposed and the current stage (as in order for it to act, \(\tau\) would have to be rolled back, removing the restraint).

If the True Path follows an infinite outcome at the first place it and \(\rho\) differ, then let \(\sigma\) be the meet of \(\tau\) and \(\rho\). Then \(\rho\) created blocks above the restraint of \(\sigma\), while \(\tau\) imposes its restraint beneath that of \(\sigma\).

### Claim 5.3.3.
If \(\tau\) is along the True Path, and \(\tau\) imposes a restraint, there will come a stage \(t\) when either \(\tau\) will be rolled back to before it imposed this restraint, \(\tau\) will release this restraint and this release will never be rolled back, or the restraint will never be violated after stage \(t\).

Proof. Suppose that the restraint is neither rolled back nor resolved by \(\tau\). Then \(\tau\) will wait until the \(\sigma\) above it stops violating the restraint. The strategy \(\sigma\) can only violate the restraint of \(\tau\) if \(\tau\) extends the infinite outcome of \(\sigma\), and if \(\sigma\) has infinite final outcome, it can only be rolled back to any given step finitely many times. Thus, eventually, \(\sigma\) will never again violate the restraint of \(\tau\). Since no other strategies are capable of violating the restraint of \(\tau\), the restraint is never again violated.

### Claim 5.3.4.
For any block created in \(\mathcal{L}\), the limit infimum of its size is finite.

Proof. Let $B$ be some block created by some strategy $\tau$. Suppose $\rho$ is some other strategy. Let $\sigma$ be $\rho$ meet $\tau$. In order for $\rho$ to affect $B$, either $\rho$ is $\sigma$ or $\rho$ is below the infinite outcome of $\sigma$, and either $\tau$ is $\sigma$ or $\tau$ is below the infinite outcome of $\sigma$. But by our construction of how strategies below an infinite outcome behave, $\rho$ must have been initialized before $B$ was created.

Thus there were only finitely many $\rho$ that can affect $B$. Further, barring roll back, each strategy will only affect a given block finitely many times. Thus either one of these strategies is infinitely often rolled back, in which case $B$ is constantly returned to a given finite size, or the size of $B$ stabilizes.

### Claim 5.3.5.
There are blocks of arbitrarily large size in $\mathcal{L}$.

Proof. Let $\tau$ be a strategy along the True Path being initialized at stage $t$ such that this initialization will never be rolled back. During initialization, $\tau$ creates a large block. Since $\tau$ will never have its initialization rolled back, this block will never be destroyed. It may be grown into a larger block, but by the above, some large block will result. Thus $\mathcal{L}$ has arbitrarily large blocks.

### Claim 5.3.6.
Each strategy along the True Path meets its requirement.

Proof. Immediate from construction.

This completes the proof.

## 6. Limitwise Monotonic Spectra

As seemingly all of the effective algebra results with limitwise monotonic relativize, there is a connection between the degree spectra of a structure

$\text{DegSpec}(S) := \{a : S \text{ is a-computable}\}$

and the limitwise monotonic spectra of a set.

### Definition 6.1.
If $S \subseteq \omega$ is any nonempty set, define the limitwise monotonic spectrum of $S$ (denoted $\text{LMSpec}(S)$) to be the set

$\text{LMSpec}(S) := \{a : S \text{ is a-limitwise monotonic}\}.$

In this language, we can reinterpret some of the material in the preceding sections. Since every $\Sigma^0_2$ degree has a limitwise monotonic set, we have the following.

### **Proposition 6.2** (Folklore).
If $\mathbf{a}$ is $\Sigma^0_2$, then there is an $S \in \mathbf{a}$ with $0 \in LMSpec(S)$.

### **Theorem 6.3** (Khoussainov, Nies, and Shore [23]).
There exists a $\Delta^0_2$ set $S$, indeed a d.c.e. set $S$, with $0 \notin LMSpec(S)$.

### **Corollary 6.4** (Hirschfeldt, R. Miller, and Podzorov [15]).
There exists a low $\Delta^0_2$ set $S$ with $0 \notin LMSpec(S)$.

We also demonstrate some new results.

### **Proposition 6.5**.
There is a set $S$ and a minimal pair of degrees $\mathbf{a}$ and $\mathbf{b}$ with $\mathbf{a}, \mathbf{b} \in LMSpec(S)$ and $0 \notin LMSpec(S)$.

Proof. It suffices to fix a minimal pair of high degrees $\mathbf{a}$ and $\mathbf{b}$. Then $\mathbf{a}, \mathbf{b} \in LMSpec(\emptyset'' \oplus \omega)$ by Theorem 2.1 (relativized) as $\emptyset'' \in \Sigma^0_2$ and $\Sigma^0_2(\mathbf{a}) = \Sigma^0_3 = \Sigma^0_2(\mathbf{b})$. On the other hand, it must be the case that $0 \notin LMSpec(\emptyset'' \oplus \omega)$ as $\emptyset'' \oplus \omega \notin \Sigma^0_2$.

### **Proposition 6.6** (Zubkov).
There are sets $S$ and $T$ with $0 \in LMSpec(S), LMSpec(T)$ and $0 \notin LMSpec(S \cap T)$.

Proof. By Theorem 2.2, fix a set $S$ that is $\Sigma^0_2$ but not limitwise monotonic. Then $S \oplus \omega \oplus \emptyset$ and $S \oplus \emptyset \oplus \omega$ are limitwise monotonic but their intersection is not.

### **Proposition 6.7**.
The containment $LMSpec(T) \subseteq LMSpec(S)$ does not follow from $S \le_T T$.

Proof. By Theorem 2.2, there is a $\Delta^0_2$ set that is not a $\mathbf{0}$-limitwise monotonic set, yet $\emptyset'$ is a $\mathbf{0}$-limitwise monotonic set.

### **Theorem 6.8**.
If $\mathbf{a}$ and $\mathbf{b}$ satisfy $\mathbf{a} < \mathbf{b}$, then there is a set $S$ with $\mathbf{b} \in LMSpec(S)$ and $\mathbf{a} \notin LMSpec(S)$.

Proof. We start by noting that we may restrict attention to the case when $\mathbf{b} \in \Delta^0_2(\mathbf{a})$. For if $\mathbf{b} \notin \Delta^0_2(\mathbf{a})$, then (with $B \in \mathbf{b}$) either the set $B$ or $\overline{B}$ suffices. The reason is both are clearly $\mathbf{b}$-limitwise monotonic. If both are $\mathbf{a}$-limitwise monotonic, then both are $\Sigma^0_2(\mathbf{a})$ by Theorem 2.1 (relativized). Being complements of each other, this implies both are $\Delta^0_2(\mathbf{a})$, contrary to the hypothesis.

Fix a total $B$-computable function $g$ not dominated by any total $A$-computable function. We build $F$, a $B$-computable limitwise monotonic
