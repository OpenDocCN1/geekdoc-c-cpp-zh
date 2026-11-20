# To bound conductance look at the following generalization:

let \(\mathfrak{I} = \min_{f: K \to \mathbb{R}: f \text{ is not constant}} \frac{\mathcal{E}_u(ff)}{\text{Var}_u f}\)

when \(f = 1(S) = \begin{cases} 1 & \text{if } x \in S \\ 0 & \text{if } x \notin S \end{cases}\) for \(S \subset K\)

Then \(\frac{\mathcal{E}_u(ff)}{\text{Var}_u f} = \Phi(S)\)

for Discrete-time MC on \((\Omega, \mathcal{Z}, P, \pi)\):

\(\text{Var}_\pi f = E_\pi f^2 - (E_\pi f)^2\)
\(= \sum_{x \in \mathcal{Z}} \pi(x) f(x)^2 - \left( \sum_{x \in \mathcal{Z}} \pi(x) f(x) \right)^2\)
\(= \sum_{x \in \mathcal{Z}} \pi(x) f(x)^2 \sum_{y \in \mathcal{Z}} \pi(y) - \sum_x \pi(x) f(x) \sum_y \pi(y) f(y)\)
\(= \sum_{x, y \in \mathcal{Z}} \pi(x) \pi(y) \left( f(x)^2 - f(x) f(y) \right)\)
\(= \frac{1}{2} \sum_{x, y \in \mathcal{Z}} \pi(x) \pi(y) \left( f(x) - f(y) \right)^2\)