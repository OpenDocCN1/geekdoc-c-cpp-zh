Given a graph G=(V,E) of maximum degree Δ & integer k>0 generate a random k-coloring of G.

Goal: Poly-time algorithm when k > Δ.

Markov Chain: Glauber Dynamics = single-vertex update

let $\Omega$ = collection of proper vertex k-colorings of G, Set $X_0$ = some proper vertex k-coloring. From $X_t \in \Omega$,

+   1. Choose a vertex v uniformly at random (var) from V & a color c var from {1...k}

+   2. For all $w \neq v$ set $X_{t+1}(w) = X_t(w)$.

+   3. If no neighbors of v have color c then $X_{t+1}(v) = c$ else $X_{t+1}(v) = X_t(v)$.

Claim: (When $k \ge \Delta + 2$ the MC is ergodic.

Since P is symmetric Then $\pi = \text{uniform}(\Omega)$ when $k \ge \Delta + 2$.