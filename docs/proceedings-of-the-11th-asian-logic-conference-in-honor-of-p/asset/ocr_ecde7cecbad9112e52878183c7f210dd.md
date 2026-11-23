some do not. Now let $t : \{1, 2, \dots, c\} \to \{1, 2, \dots, c\}$ code a finite function satisfying the following conditions:

+   - if there is $x \in \Sigma^n$ and $A$ is in state $b$ after processing the first $n$ symbols of $conv(i, x)$ then $B_{t(i)}$ recognises $L_i[x]$;

+   - if there is $y \in \Sigma^*$ with $|y| < n$ such that $A$ is in state $b$ after processing the first $n$ symbols of $conv(i, y)$ then $B_{t(i)}$ accepts the empty string iff $y \in L_i$.

Note that if there are $x, y \in \Sigma^*$ with $|x| = n \wedge |y| < n$ and $A$ being in the same state after processing the first $n$ symbols of $conv(i, x)$ and $conv(i, y)$, respectively, then $x \in L_i$ iff $y \in L_i$ iff the empty string is in $L_i[x]$. So above conditions do not contradict each other and the mapping $t$ exists.

Using $n$ and $t$, one can code $L_4$ by an index $j$ which is the convolution of $t$ and the first $n$ symbols of $i$. Note that there is an automatic function $f$ with $f(i) = j$ as above; the reason is that $n$ and $t$ can be defined from $i$ and the indexing of $\mathcal{L}$ using first-order formulas. Let $J = \{f(i) : i \in I\}$ and $H_{f(i)} = L_i$; the set $J$ is regular and the family $\{H_j : j \in J\}$ is automatic.

Now let $i \in I$ and $j = f(i)$. It follows, using the pumping lemma, that every word in $L_i$ of length $d_{run}(L_i)$ is of the form $uvw$ such that $L_i[uv^{|i|}w] = L_i[uvw]$. Hence $L_i[uvw]$ is recognised by one of the automata $B_q$ and so $|j| \le d_{run}(L_i)$. Thus it holds, for all $R \in \mathcal{L}$, that $d_{run}(R) \ge d_{\mathcal{H}}(R)$. As $d_{\mathcal{C}}(R)$ and $d_{\mathcal{H}}(R)$ differ by at most a constant (Proposition 2.2), it follows that $d_{\mathcal{C}}(R) \le d_{run}(R) + c''$, for some constant $c''$.

It follows from above analysis that $d_{run}(R)$ differs from $d_{\mathcal{C}}(R)$ only by a constant independent of $R$.

**Corollary 3.6:** For every automatic family $\mathcal{L}$ there is a constant $c$ such that $d_{\mathcal{C}}(R) \le d_{ufa}(R) + c$ for all $R \in \mathcal{L}$.

The following result shows that — when restricted to an automatic family — the size of Boolean operations and images among the members of the family do not have a much larger size than the corresponding components. This situation is similar to the situation with respect to Kolmogorov complexity.

**Theorem 3.7:** For every automatic family $\mathcal{L}$ over domain $D$ and every automatic function $f$ over domain $D$, there is a constant $c$ such that, for all $L, H \in \mathcal{L}$, it holds that

+   - $d_{run}(L \cup H) \le \max\{d_{run}(L), d_{run}(H)\} + c$,

+   - $d_{run}(L \cap H) \le \max\{d_{run}(L), d_{run}(H)\} + c$,