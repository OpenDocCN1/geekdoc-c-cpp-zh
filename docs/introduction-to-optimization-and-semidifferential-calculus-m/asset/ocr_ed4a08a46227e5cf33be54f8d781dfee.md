# 7.4 Some Elements of Two-Person Zero-Sum Games

The introduction of the Lagrange multipliers and the Lagrangian in Theorem 7.5 of section 7.3 for the LP problem provides an alternate approach to the optimization problem in the presence of affine constraints.

Associate with the function \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \), \(\text{dom } f \neq \varnothing\), and the set \( U \) defined in (7.21), the *Lagrangian*

```
\((x, \lambda, \mu) \mapsto L(x, \lambda, \mu) : \mathbb{R}^n \times \mathbb{R}^m \times \mathbb{R}^k \to \mathbb{R} \cup \{+\infty\}\)
\(L(x, \lambda, \mu) \stackrel{\text{def}}{=} f(x) + \sum_{i=1}^m \lambda_i [a_i \cdot x - \alpha_i] + \sum_{j=1}^k \mu_j [b_j \cdot x - \beta_j],\) (7.62)
```

where \(\lambda = (\lambda_1, \dots, \lambda_m)\) and \(\mu = (\mu_1, \dots, \mu_k)\). The set \( U \) of affine constraints is closed and convex (possibly empty). It is readily seen that the primal problem can be written in the form

```
\(\inf f(U) = \inf_{x \in U} \sup_{(\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k} L(x, \lambda, \mu),\) (7.63)
```

since any \( x \notin U \) will make the sup equal to \( +\infty \). If \( U \cap \text{dom } f = \varnothing \), then the sup is always \( +\infty \) and \(\inf f(U) = +\infty\) in good agreement with our convention of Definition 3.1(ii) in Chapter 2; if \( U \cap \text{dom } f \neq \varnothing \), then \(\inf f(U) < +\infty\).

We can look at this problem as a two-player zero-sum game. The *first player* wants to minimize the *utility function* \( L(x, \lambda, \mu) \) using strategies \( x \in U \) and the second player wants to minimize the *utility function* \( -L(x, \lambda, \mu) \) using strategies \( (\lambda, \mu) \in \mathbb{R}_+^m \times \mathbb{R}^k \). This explains this terminology.

Such games have been studied by Émile Borel.\(^{12}\) The modern epoch of game theory began with the statement and proof of the minimax theorem for zero-sum games in 1928 by John von Neumann\(^{13}\) followed by the influential book of J. VON NEUMANN and O. MORGENSTERN [1] in 1944. In game theory the *extrema* are replaced by several notions of equilibrium. The one that came up in Theorem 7.5(i)(b) for LP is the one of J. F. NASH [1]\(^{14}\) introduced in 1951. The equivalence of LP and two-person zero-sum games was shown in 1951 by G. B. DANTZIG [2].\(^{15}\)

The following standard notations are associated with such a game.

# Definition 7.2.

Associate with a function \( G : X \times Y \to \mathbb{R} \) the following notation:

```
\(v^+ \stackrel{\text{def}}{=} \inf_{x \in X} \sup_{y \in Y} G(x, y), \quad X_0 \stackrel{\text{def}}{=} \left\{ x \in X : \sup_{y \in Y} G(x, y) = v^+ \right\},\) (7.64)
\(v^- \stackrel{\text{def}}{=} \sup_{y \in Y} \inf_{x \in X} G(x, y), \quad Y_0 \stackrel{\text{def}}{=} \left\{ y \in Y : \inf_{x \in X} G(x, y) = v^- \right\}.\) (7.65)
```