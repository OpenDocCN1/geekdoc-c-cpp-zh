next location with the highest current search effectiveness. The local-optimal (greedy) strategy yields a global optimal. Being attractive due to its simplicity and computational efficiency, such local-search strategy guarantees finding an optimal search sequence with a pre-specified confidence level of target identification [52].

The case of N UAVs assumed to move either by first order or second order dynamics is presented. An appropriate metric is needed to quantify how well the trajectories are sampling a given probability distribution \(\mu\). It is assumed that \(\mu\) is zero outside a rectangular domain \(U \in \mathbb{R}^n\) and that the UAV trajectories are confined to the domain U. For a dynamical system to be ergodic, the fraction of the time spent by a trajectory must be equal to the measure of the set. Let \(B(X, R) = \{R : \|Y - X\| \le R\}\) be a spherical set and \(\chi(X, R)\) be the indicator function corresponding to the set \(B(X, R)\). Given trajectory \(X_j : [0, t] \longrightarrow \mathbb{R}^n\), \(j = 1..N\) the fraction of the time spent by the UAVs in the set \(B(X, R)\) is given as:

```
\(d^t(X, R) = \frac{1}{Nt} \sum_{j=1}^N \int_0^t \chi(X, R)(X_j)(\tau) d\tau\) (5.9)
```

The measure of the set \(B(X, R)\) is given as

```
\(\bar{\mu}(X, R) = \int_U \mu(Y)\chi(X, R)(Y) dY\) (5.10)
```

For ergodic dynamics, the following relation must be verified:

```
\(\lim_{t \to \infty} d^t(X, R) = \bar{\mu}(X, R)\) (5.11)
```

Since the equation above must be true for almost all points X and all radii R, this motivates defining the metric:

```
\(E^2(t) = \int_0^R \int_U (d^t(X, R) - \bar{\mu}(X, R))^2 dX dR\) (5.12)
```

\(E^2(t)\) is a metric that quantifies how far the fraction of the time spent by the UAVs in the spherical sets is from being equal to the measure of the spherical sets. Let the distribution \(C^t\) be defined as

```
\(C^t(X) = \frac{1}{Nt} \sum_{j=1}^N \int_0^t \delta(X - X_j(\tau)) d\tau\) (5.13)
```

Let \(\phi(t)\) be the distance between \(C^t\) and \(\mu\) as given by the Sobolev space norm of negative index \(H^{-1}\) for \(s = \frac{n+1}{2}\), i.e.,

```
\(\phi^2(t) = \|C^t - \mu\|_{H^{-s}}^2 = \sum_K \Lambda_k |s_k(t)|^2\) (5.14)
```