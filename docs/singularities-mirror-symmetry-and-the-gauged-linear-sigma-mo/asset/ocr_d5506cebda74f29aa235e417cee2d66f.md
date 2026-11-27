# 2.2. Stable maps as a space of sections.

In this section we realize $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$ as (an open subset of) a space of sections and use the results of Section 2.1 to construct the virtual fundamental class. We conclude by showing that this construction agrees with the definition of Behrend and Fantechi in terms of the intrinsic normal cone [1, 3].

Recall that the moduli space $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$ is the stack representing families of genus $g$ curves with $n$ marked points, together with a degree $d$ map from the curve to $\mathcal{C}$. More precisely, a family of (genus $g$, $n$-marked, degree $d$) stable maps over $S$ is given by a diagram:

![](bbox=[0.35, 0.26, 0.65, 0.32])

where:

+   (1) $\pi$ is a flat family of prestable curves of genus $g$. Included in this is the condition that the sections $\{\sigma_i\}_{1 \le i \le n}$ are disjoint from each other and from the nodes of $C_s$;
+   (2) $f$ restricts on each fiber to a degree $d$ map $f_s: C_s \to \mathbb{P}^r$;
+   (3) the line bundle $\omega_{\pi, \log} \otimes f^*(\mathcal{O}_{\mathbb{P}^r}(3))$ is ample, where $\omega_{\pi, \log}$ is defined as $\omega_{\pi, \log} := \omega_\pi \otimes \mathcal{O}_\mathcal{C}\left(\sum_{i=1}^n \sigma_i(S)\right)$.

There is a natural notion of equivalence of such families. See [19] for a construction of $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$, and a proof that the coarse moduli space is projective. We argue below that $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$ can be realized as (a substack of) a space of sections, this time over a smooth Artin stack.

DEFINITION 2.8. Define the contravariant functor $\sec_{\mathcal{L}^{\otimes r+1}}^o : \text{Schemes} \to \text{Set}$ which sends a scheme $S$ to the set of equivalence classes of families over $S$ of the form:

![](bbox=[0.35, 0.62, 0.65, 0.7])

where:

+   (1) $\pi$ is a flat family of prestable curves of genus $g$. The sections $\{\sigma_i\}_{1 \le i \le n}$ are disjoint from each other and from the nodes of $C_s$;
+   (2) $\mathcal{L}$ is a line bundle on $\mathcal{C}$, of degree $d$ on each fiber $C_s$;
+   (3) The section $s \in \Gamma(\mathcal{C}, \mathcal{L}^{\otimes r+1})$ is nowhere vanishing;
+   (4) The line bundle $\omega_{\pi, \log} \otimes \mathcal{L}^{\otimes 3}$ is ample.

A morphism between two such families $(\mathcal{C}, \mathcal{L}, s)$ and $(\mathcal{C}', \mathcal{L}', s')$ over $S$ is given by a morphism of pre-stable curves $\phi: \mathcal{C} \to \mathcal{C}'$ together with an isomorphism $\mathcal{L} \to \phi^*(\mathcal{L}')$ which identifies $s$ with $\phi^*(s')$.

LEMMA 2.9. $\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)$ represents the functor $\sec_{\mathcal{L}^{\otimes r+1}}^o$.