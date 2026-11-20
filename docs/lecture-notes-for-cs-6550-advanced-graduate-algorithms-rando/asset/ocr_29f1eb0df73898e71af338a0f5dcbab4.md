# We used independence for the following:

$Pr(N_{G'}(v)|S \neq \emptyset) = 1 - Pr(N_{G'}(v)|S=\emptyset)$
\(\uparrow = 1 - \prod_{w \in N_G(v)} Pr(w \notin S)\)

We need a lower bound on this

We'll prove:

Lemma: For $X_i \in \{0, 1\}$ where $p_i = Pr(X_i = 1) \& X_i$'s are pairwise independent.

$Pr(\sum_{i=1}^l X_i > 0) \ge \frac{1}{2} \min\{\frac{1}{2}, \sum_{i=1}^l p_i\}$

Letting: $X_i = 1$ if $w_i \in S$ ... $0$ o/w we have :

$Pr(N_{G'}(v)|S \neq \emptyset) \ge \frac{1}{2} \min\{\frac{1}{2}, \sum_{i=1}^l \frac{d_{G'}(v)}{2 d_G(w_i)}\}$
\(\ge \frac{1}{2} \min\{\frac{1}{2}, \sum_{i=1}^l \frac{k(v)}{2 d_{G'}(v)}\} \ge \frac{1}{12}\)