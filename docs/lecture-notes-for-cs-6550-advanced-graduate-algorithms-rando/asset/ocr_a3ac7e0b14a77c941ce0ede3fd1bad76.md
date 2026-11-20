# Instead of coupling forward, we couple backwards

For each time t, let \(\zeta_t \in_R [0, 1]\),
and let \(f_t(\cdot, \zeta_t)\) be the coupling at time t.

Thus, \(X_{t+1} = f(X_t)\).

For \(t_1 < t_2\),

let \(F_{t_1}^{t_2}(x) = f_{t_2-1}(\dots(f_{t_1+1}(f_{t_1}(x)))\dots)\)
\(= (f_{t_2-1} \circ f_{t_2-2} \circ \dots \circ f_{t_1})(x)\)

Note, for \(x, y \in \mathbb{Z}\),

\(\Pr(F_{t_1}^{t_2}(x) = y) = P^{t_2 - t_1}(x, y)\)